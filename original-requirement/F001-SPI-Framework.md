# 用于全插件架构的SPI框架

## 1. 目的

从总体目标来看，包括通信和通信扩展、配置、注册表等均为可扩展方案，
类似反序列化等也可以考虑采取扩展模式来解耦业务代码和具体技术实现。
因此，需要提供一个统一可扩展的方案。

## 2. 基本逻辑

所有的扩展应提供一个扩展点类，它可以是一个接口或者是一个基类。
所有实现这些接口和基类的类必须显示声明他是一个扩展点的实现才能被作为插件发现。
发现机制应采取类似Java SPI的方案，在META-INF中增加spi扩展点目录和对应扩展点的实现文件。
比如可以是在`META-INF/spi/`下使用扩展点类FQCN作为文件名，其内容的每一行都是一个扩展点实现的FQCN。
每个扩展方可以自行扩展并打包，只要在自己的包中包含上述内容即可。 
SPI发现机制应针对指定的扩展点类扫描所有classpath下的`META-INF/spi/<fcqn>`。
具体实现可以借鉴Java自带的SPI机制。

但是，需要注意本SPI体系不完全采取Java原生SPI方案。主要差一点如下：

1. 通过注解实现用途和命名，插件加载需要指定用途和名称，而非由各个实例去判断是否匹配。
2. 分为寻找插件和创建实例两个步骤，而非总是默认创建单例。创建实例总是新建实例，且需要接受上下文。
3. 支持一系列注解来实现指定插件创建的构造函数、上下文注入、初始化方法、析构函数。

## 3. 基本用户体验

### 3.1 扩展点声明

```java
// in the project which supports an extension point.
// this is the extension point declaration interface
package com.example.domainx;
public interface ExtensionPointA {
    //...
} 
```

```java
// in the project  which supports an extension point.
// this is how to use an extension in th project.
public class ExPointUsageExample {
    //...
    /* Extension Loader*/
    private static ExtensionLoader<ExtensionPointA> epALoader = ExtensionManager.getInstance(ExtensionPointA.class);
    //
    private String epASolutionName;

    private ExtensionBuilder<ExtensionPointA> builder;

    public void init() {
        // how to check the existence of the specified implementation.
        if (epALoader.exists("RoleName", epASolutionName)) {
            // how to get the builder of the specified implementation
            builder = epALoader.getBuilder("RoleName", epASolutionName);
        } else {
            throw new Exception("No such extension called " + epASolutionName);
        }
        //...
    }

    //...
    public ExtensionPointA getNewEPAInstance(Map<String, Object> context) {
        // how to create new instance with specified context
        return builder.prepareNewInstance()
                .context(context)
                .context("someParameter", "someValueOfParameter")
                .build();
    }
    
    public void disposeEPAInstance(ExtensionPointA instance) {
        // how to dispose an instance
        builder.disposeInstance(instance);
    }
    
    //...
}
```

```java
// in extension project
package com.example.com.example.domainx.epa.solutiona;
@Role("RoleName")
@Name("SolutionA")
public class SolutionA implements ExtensionPointA {
    // the constructor with `@SPIConstructor` will be called when creating by ExtensionBuilder
    @SPIConstructor
    // `@Parameter` will tell the builder that this parameter should be the corresponding value in the context
    // `@Context`will tell the build that this parameter should be the context itself.
    public SolutionA(@Parameter("x") String x, @Context Map<String, Object> context) {
        //...
    }
    
    // `@Initializer` will be called just after all parameters injected
    @Initializer
    public void init() {
        //...
    }
    
    // inject context["a"]
    @Parameter("a")
    private String a;
    
    // inject context["b"]
    @Parameter("b")
    public void setB(String b) {
        //...
    }
    
    // @Disposer will be called when the builder dispose this instance
    @Disposer
    public void dispose() {
        
    }
}
```

```text
# in file: META-INF/spi/com.example.domainx.ExtensionPointA
# the Loader will know SolutionA is an extension implementation of ExtensionPointA
com.example.com.example.domainx.epa.solutiona.SolutionA
```