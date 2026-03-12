# 标准化服务治理框架

## 1. 目的

这是一个服务与JVM体系的服务治理框架。他的核心目标如下：

1. **摆脱对特定服务体系的强依赖，确保技术供应链总体稳定**
    
   尽管类似于spring cloud、ktor等大量框架实现了SOA或者microservice架构。
   但是其中的服务治理能力均对特定开源框架存在强依赖，比如spring cloud强依赖与spring web/webflux + openfeign。
   本框架目标在于替代此类开源框架，并具备向各应用框架提供友好集成的方式

2. **契约驱动的服务定义**

   类似openfeign在spring cloud中的代理模式。应用开发可以不关注如何拼接报文，
   仅需要根据服务定义（类似openapi 3.x）、协议信息即可自动生成interface来导出服务或者引用服务。

3. **与协议解耦的服务实现**

   任意服务的提供和消费均不需要理解具体通信协议是如何实现的，通过简单的注解信息即可将服务的interface通过
   特定的协议服务器（比如HTTP Server/gRPC Server）等暴露访问点或者提供访问能力（如访问HTTP/gRPC或其他客户端）
   同时，原则上允许一个服务被多种协议暴露，必要的情况下一个服务也可以提供多个访问interface。
   特别需要注意服务的使用允许多个协议意味着任何服务可以存在多个独立的interface分别关联不同的协议，
   一个interface关联多个协议将会产生使用歧义，应不允许。

4. **可扩展的服务特征**

   采用Duty chain模式+大量Duty实现协议的扩展。包括协议本身也可以采取同样一个Duty基础来实现协议内扩展。
   比如，扩展方可以实现某一组Trace相关的Duty，并通过协议或者服务的配置实现在不修改协议实现的情况下增加
   Trace的特性；或者通过实现某种Context Duty来将服务提供侧的信息通过类似ThreadLocal等方式携带到服务访问侧，
   从而实现Trace id等的携带等特性。

5. **原生的配置框架**

   由于具备极大可扩展性，配置将会是这个体系的核心之一。本方案需要实现一个通用的配置框架，并可配置不同的配置源。
   必要情况下允许配置多个配置源并实现fallback。配置框架应面向具体使用侧无感，采取注解来实现自动配置注入，同时
   允许定义回调接口来捕捉相关配置变更的事件。但配置框架应保证配置变更的顺序性和最终一致性，允许通过合并配置变更内容，
   减少连续配置变更的生效周期。

6. **原生的注册表**

   本方案将运行框架内部的服务注册发现信息称之为注册表。注册表是本方案的核心之一。本方案需要提供一个可以配置不同
   注册表信息来源和修改目标的静态或动态注册中心的注册表方案。并允许同时接入多个注册数据来源和写入目标。需要注意
   注册表的信息来源和写入目标可能是不对成的，比如可以从注册中心A和注册中心B同时读取服务信息，但是服务注册只注册到B。
   注册表通过使用侧主动申请特定注册数据目录的信息分配一个目录对象，使用侧可以主动读取目录的数据，也可以挂在监听器
   来捕获注册表数据变化事件。注册表允许使用侧主动获取一个目录的写入代理，令使用侧可以主动管理注册信息。
   注册信息统一采取URI等效表述，并关联实际资源数据协议，读取注册信息的明细（即配个注册的实例或注册目录均可以携带额外信息）。

7. **注册与路由分离**

   本方案注册表主要做注册信息的管理，包括信息有效性的管理，可以允许扩展实现分层的注册表，比如底层是原始的注册信息的获取与同步
   上层可以增加基于注册明细数据的过滤，再上层可以增加基于活性监测的过滤等。而路由策略只根据最上层的目录服务获取有效
   或全量的注册信息进行筛选、加权和选路，同时允许向目录服务分发事件来干预目录服务的处理逻辑。

8. **组件生命周期管理**

    由于需要独立于常用服务框架，大量IoC框架不可用，比如spring bean/context等。需要独立管理上下文和组件生命周期。
    需要注意，由于配置可以动态变更，意味着duty chain等行为可能变更，原则上任何duty chain的变更采取重建对象替换方法，
    避免出现duty chain由于局部变更导致的行为可控情况。这对组件生命周期管理有一定的对象释放监测要求，否则可能造成对象泄露。

9. **常见框架的兼容脚手架**

    提供向spring boot和ktor的兼容支持。令用户可以即开即用（框架提供最基础的配置、路由、注册表实现）。

10. **全插件架构**

    可以看到通信、配置、注册等等均为可扩展体系，采取统一的全插件架构，使得可以快速的发现插件，并基于配置自动组装。

11. **注解驱动装配**

    用户侧代码主要通过注解驱动，需要提供一个注解读取框架，特别是允许元注解（即注解的注解）来简化用户代码侧注解的复杂度。

## 2. 核心用户体验

### 2.1 服务定义类

以Java为例：
```java
@Service("com.example.domainx.someservice")
@HttpService(path="/domainx/someservice")
@GRPCService
public interface SomeService {
    
    @Post
    Response<OperationAResponse> opA(OperationARequest request);

    @Get
    Response<OperationAResponse> opB(@Parameter("A") String paramA);

    @OnlyFor({@GRPCService})
    Response<OperationAResponse> opC(@Parameter("A") String paramA);

}
```

### 2.2 服务暴露体验

提供这个服务时，实现类可以如此处理：

```java
@Export
public class SomeServiceImpl implements SomeService {
    //... ignore methods implementations
}
```

如果不同协议暴露的服务处理逻辑存在些许差异则可以分开暴露，但涉及到只能在特定协议暴露的方法需要用户自行抛出异常（实际不会访问）

```java
@Export({@HttpService})
public class SomeServiceHttpImpl implements SomeService {
    //... ignore methods implementations
   
    //example for the "@OnlyFor({@GRPCService})"
    public Response<OperationAResponse> opC(@Parameter("A") String paramA) {
        throw UnsupportedOperationException();
    }
    
}

@Export({@GRPCService})
public class SomeServiceGRPCImpl implements SomeService {
   //... ignore methods implementations
}
```

如果大部分方法一致情况下也可以直接继承

```java
@Export({@HttpService})
public class SomeServiceHttpImpl implements SomeService {
    //... ignore methods implementations
}

@Export({@GRPCService})
public class SomeServiceGRPCImpl extends SomeServiceHttpImpl {
   //... ignore methods implementations
}
```

### 2.3 服务引用体验

允许直接修改原服务定义的形式引用服务，但一次只能按照一个协议引入，允许方法数量、签名不完全一致，
只要协议序列化可接受且服务提供方能够正确解析和处理即可：

```java
// we only want opA and calling via http
@Service("com.example.domainx.someservice")
@HttpService(path="/domainx/someservice")
@Import
public interface SomeServiceHttp {
    
    @Post
    Response<OperationAResponse> opA(OperationARequest request)
            throws BizErrorAException, BizAlternativeRouteException;

}

@Service("com.example.domainx.someservice")
@HttpService(path="/domainx/someservice")
@GRPCService
@Import({@GRPCService})
public interface SomeServiceGRPC {

    @Get
    Response<OperationAResponse> opB(Map<String, String> request);
    // mapping via method name
    Response<OperationAResponse> opC(RequestC request);

}

public class RequestC {
    @Parameter("A")
    private String a;
    //ignore getter/setter and so on.
}
```

也允许通过接口扩展来实现引用,允许重载方法来提供不同的访问签名，只需要协议的序列化能够接受且提供侧能够解析处理：

```java
@Import({@GRPCService})
public interface SomServiceGRPC extends SomeService {
   // ...
}

@Import({@HttpService})
public interface SomServiceGRPC extends SomeService {
   // add an overload for opA
   @Post
   Response<OperationAResponse> opA(InputStream is);
}
```

### 2.4 泛用方法和泛用服务

存在一些场景下一个服务提供的方法是动态确定的，或者局部动态确定的，此时可以指定泛化方法：

```java
@Service("com.example.domainx.someservice")
@HttpService
@GRPCService
public interface SomeGenericOperationService {
    
    @Post
    Response<OperationAResponse> genericOp(@MethodName String method, @RequstBody Request request);

    // if method name is `opB`, match this method. otherwise it matches the `genericOp`
    @Get
    Response<OperationAResponse> opB(@Parameter("A") String paramA);

}
```

在一些情况下连服务都是动态加载或者动态实现的，此时可以进一步泛化服务：
```java
//a generic service can't be a normal service anymore.
@GenericService(prefix="com.example.domainx.")
@HttpService(path="/{$service}")
@GRPCService
public interface SomeGenericService {
    
    @Post
    Response<OperationAResponse> genericOp(@ServiceName String service, @MethodName String method, @RequstBody Request request);

    // a generic service can have specific method, too.
    @Post
    Response<OperationAResponse> opB(@ServiceName String service, @Parameter("A") String paramA);

}
```

需要注意的是，这个例子中`@Parameter`或者`@RequestBody`都是协议层自行处理的，跨协议的公共注解不在此处描述，可能与后续需求不一致。

同时需要注意的是，无论是否使用，泛化方法总是必须包括`@MethodName`,同时，泛化服务的每个方法都必须包括`@ServiceName`

### 异常与替代响应

允许声明一个方法丢出一些列的异常或替代响应，从而令各种场景下的业务响应均具有精确定义。
```java
@Service("com.example.domainx.someservice")
@HttpService(path="/domainx/someservice")
@GRPCService
public interface SomeService {
    
    @Post
    Response<OperationAResponse> opA(OperationARequest request)
            throws Response<BizAlternativeResponse>, BizAException;

}
```

允许应用或者二次封装的应用开发框架实现一个通用替代响应处理或异常处理。也可以通过同样方式实现指定的更加具化的处理：
```java
//不暴露任何服务，但是作为暴露方案的通用处理在起作用
@Export
public class CommonResponseProcessor {
    @Handler(Response.class)
    public <T> Response<T> handleAlternativeResponse(Response<T> resp) {
        //其实可以直接范围，如果有额外处理也可以在这里加工
       return resp;
    }
    
    @Handler(Exception.class)
   public Response<ExceptionDetails> handleUnhandledException(Exception e) {
        //.....ignore implementation
    }
}

@Export
public class CommonBizAExceptionHandler { 
    //优先匹配准确的类型，再逐步向父类寻找
    @Handler(BizAException.class)
    public Response<ExceptionDetails> handleUnhandledException(BizAException e) {
       //.....ignore implementation
    }
    
}
```

允许定义局部处理器来覆盖全局的：
```java
@Export({@HttpService})
public class SomeServiceImpl implements SomeService {
    
    @Post
    public Response<OperationAResponse> opA(OperationARequest request)
            throws Response<BizAlternativeResponse>, BizAException {
        //ignore implementation
    }

    // 仅作用在这个类中方法的替代处理,不会访问前述通用处理。
   @Handler(Response.class)
   public <T> Response<T> handleAlternativeResponse(Response<T> resp) {
      //ignore implementation
   }

   // 覆盖了前述的全局的`BizAException`处理，但是如果不是这个exception或者其子类，
   // 则还是会回到全局的通用Exception处理
   @Handler(BizAException.class)
   public Response<ExceptionDetails> handleUnhandledException(BizAException e) {
      //.....ignore implementation
   }
}

@Export({@GRPCService})
public class SomeServiceAnotherImpl implements SomeService {

   @Post
   public Response<OperationAResponse> opA(OperationARequest request)
           throws Response<BizAlternativeResponse>, BizAException {
      //ignore implementation
   }

   // 这种情况下无论什么异常都会命中这里，而不关心全局的。
   @Handler(Exception.class)
   public Response<ExceptionDetails> handleUnhandledException(BizAException e) {
      //.....ignore implementation
   }
}
```

## 3. 配置体验

配置是一个基础能力，其体验如下：

### 3.1 托管对象的体验

由于IoC框架未定，假设存在某个IoC框架托管了当前类的对象，
IoC框架和本框架需要一个适配器来完成对象生命周期的通知，从而令配置可注入。用户体验来看如下：

```java
// ignore how to inject the bean into the application framework the user using.
@Configurable // declare that this class can be injected configurations
public class ConfigClass {
   // use namespace to isolate different config scopes. 
   // if this annotation is declared on class, it means 
   // all configs in this class is using the same namespace.
   // if there is a namespace on class and a namespace on local variable or methods,
   // the inner ones work.
   // default namespace is `default`
   @Namespace("ns-a")
   // scopes are also used to isolate configs. namespaces are used to isolate 
   // configs between different components. scopes are used to isolate configs
   // in a component. namespaces are static, scopes can be dynamic.
   // default scope is `default`
   @Scope(name = "s1")
   // specify the config's key. 
   @Config("a")
   private String a;
   
   // Support structure configuration
   @Config("b")
   private Struct b;

   // can be added on setter
   @Config("c")
   public void setC(String C) {
       // ignore implementation
   }
   
   // ignore other getters/setters
}

public class Struct {
    @Config("x")
    private String x;
} 
```

可配置的类也可以实现配置变更回调方法，来针对单次配置变更做出完整的原子的响应。

```java
@Configurable
public class ConfigClass {

   // 配置变更回调，签名格式除方法名外固定
   // 允许存在多个`@OnConfig`方法，且允许`@Namespace`是重复的，每个包含目标Namespace的方法都会被调用。
   // 若存在多个方法且目标namespace重叠，且调用顺序敏感，可以增加`@Order`来标注处理优先级，数字越小越优先
   @OnConfig({@Namespace("ns-1")})
   public boolean onConfigChange(Configuration config) {
      // ignore implementation

      // true means this instance will listen to future changes.
      // false means this instance will not listen to any other future changes.
      return true;
   }
   @OnConfig({@Namespace("ns-1"), @Namespace("ns-2")})
   // `@Order`没有指定时默认时1024
   @Order(1)
   public boolean onConfigChange2(Configuration config) {
      // ignore implementation

      return true;
   }
   // ignore other getters/setters
}
```

允许指定反序列化器：

```java
@Configurable
public class ConfigClass {
    @Config("x")
    @Deserializer(StructureDeserializer.class)
    private Structure x;
   // ignore other getters/setters
}
```
静态Scope可以有很多，但是动态Scope一个instance只能有一个，并且会被手动指定的静态scope覆盖；
动态Scope必须再类实例化后立刻明确目标scope，若scope需要变化，可以获取回调来处理：

```java

@Configurable
public class ConfigClass {
    // This method will be called once this instance is created.
    // Everytime a scope change callback is called, this method will be called.
    @DynamicScope
    public Scope getScope() {
        //ignore implementation
    }

    // if the scope will be changed, the user will need this notifier
    @ScopeChangeNotifier
    private ScopeChangeNotifier notifier;
    
    public void someBusiness(){
        // ignore other business logic
       
       // the scope changed
       // the change will be queued and executed async, before change makes
       // it will call `getScope()` first. if scope changes very fast, some
       // change will be ignored, but the last change must be executed.
       notifier.update();
       // ignore other business logic
    }
    
    // if the config under the namespace will changed when the scope changed
    // this method will be fired. But if the config under the namespace doesn't
    // change after the scope change(e.g. there is no config under namespace
    // `ns-1` and scope `s1`, and there is no config under namespace
    // `ns-1` and scope `s2`, too. this method won't be called after changing
    // the scope from `s1` to `s2`)
    @OnConfig({@Namespace("ns-1")})
    public boolean onConfigChange(Configuration config) {
      // ignore implementation

    }
}

```
