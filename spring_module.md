# 基于Spring开发低侵入性模块

## 概述

通过定义相关的xsd、spring-handlers和spring-schemas，编写项目相关的NameSpaceHandler和BeanDefinitionParser，然后在Spring相关的文件中添加的xml配置，达到模块启动并且投入使用的效果。



## 关键文件作用

### spring-handlers

这个文件是为了告诉spring该如何来解析你自定义的配置文件，或者说这个文件定义了使用哪个NameSpaceHandler去解析自定义的配置文件。

```properties
http\://www.springframework.org/schema/context=org.springframework.context.config.ContextNamespaceHandler
```

### spring-schemas

关联自定义的xml对应的规范文件xsd。

```properties
http\://www.springframework.org/schema/context/spring-context-4.3.xsd=org/springframework/context/config/spring-context.xsd
```

### NameSpaceHandler

定义特定的tag对应的BeanDefinitionParser的解析器。

```java
public class ContextNamespaceHandler extends NamespaceHandlerSupport {
	@Override
	public void init() {
		registerBeanDefinitionParser("annotation-config", new AnnotationConfigBeanDefinitionParser());
		registerBeanDefinitionParser("component-scan", new ComponentScanBeanDefinitionParser());
        ..........
	}
}
```

### BeanDefinitionParser

真正解析xml的代码，可以在这里解析xml参数，生成特定的BeanDefinition并注册Bean。



## 例子：事件模块

##### 1、自定义spring-handlers和spring-schemas

```properties
http\://www.nw.com/listener=com.nw.schema.ListenerNamespaceHandler
```

```properties
http\://www.nw.com/listener/listener-1.0.xsd=config/listener.xsd
```

##### 2、自定义xsd以及在spring配置文件中定义对应的xml

```xml-dtd
<xsd:element name="dispatcher">
    <xsd:complexType>
        <xsd:attribute name="id" type="xsd:string" use="required"/>
        <xsd:attribute name="base-package" type="xsd:string" use="required"/>
        <xsd:attribute name="class" type="xsd:string"/>
    </xsd:complexType>
</xsd:element>
```

```xml
<listener:dispatcher id="listenerDispatcher" base-package="com.nw" class="com.nw.dispatcher.DefaultListenerEventDispatcher"/>
```

##### 3、编写NameSpaceHandler

```java
public class ListenerNamespaceHandler extends NamespaceHandlerSupport {
    @Override
    public void init() {
        registerBeanDefinitionParser("dispatcher", new ListenerDispatcherParser());
    }
}
```

##### 4、编写BeanDefinitionParser

```java
public class ListenerDispatcherParser implements BeanDefinitionParser {
    @Override
    public BeanDefinition parse(Element element, ParserContext parserContext) {
        // 获取xml中定义的Dispatcher实现类，省略校验
        String activeListenerEventDispatcher = element.getAttribute(ElementNameConstants.CLASS_ATTRIBUTE);
        // 构建DispatcherBeanDefinition
        Class<?> dispatcherClazz;
        try {
            dispatcherClazz = Class.forName(activeListenerEventDispatcher);
        } catch (ClassNotFoundException e) {
            throw new DispatcherInitException("not exist dispatcher " + activeListenerEventDispatcher, e);
        }

        // 扫描并获取所有的监听器实现，省略实现代码
        Collection<ListenerDefinition> listenerDefinitions = scanListenerDefinitions(element, parserContext);

        // 定义Dispatcher的构造方法及参数，注册BeanDefinition到IOC容器
        BeanDefinitionBuilder eventDispatcherBeanDefinitionBuilder =
                BeanDefinitionBuilder.rootBeanDefinition(dispatcherClazz);
      eventDispatcherBeanDefinitionBuilder.addConstructorArgValue(listenerDefinitions);
        BeanDefinition eventDispatcherBeanDefinition = eventDispatcherBeanDefinitionBuilder.getBeanDefinition();
        parserContext.getRegistry().registerBeanDefinition(id, eventDispatcherBeanDefinition);
        return eventDispatcherBeanDefinition;
    }
}
```

##### 5、编写Dispatcher的通用初始化

```java
public abstract class AbstractListenerEventDispatcher implements ListenerEventDispatcher, ApplicationContextAware {
    /** 监听器增加删除锁 */
    private final Object eventInvokerMonitor = new Object();
    /** 原始监听器信息 */
    private final List<ListenerDefinition> originDefinition;
    /** 事件对应的监听器处理信息 */
    private final MultiValueMap<Class<?>, ListenerInvoker> eventToInvokers;
    /** 是否初始化完毕*/
    private final AtomicBoolean init = new AtomicBoolean(false);

    private ApplicationContext springContext;

    public AbstractListenerEventDispatcher(Collection<ListenerDefinition> definitions) {
        // 构造函数只做数据存储
        originDefinition = new ArrayList<>(definitions);
        eventToInvokers = new LinkedMultiValueMap<>();
    }

    @PostConstruct
    private void initListenerInvoker() {
        // 对已有的监听器信息进行初始化，并启动Dispatcher
        synchronized (eventInvokerMonitor) {
            for (ListenerDefinition definition : originDefinition) {
                try {
                    Object receiverBean = springContext.getBean(definition.getReceiverClass());
                    Class<?> eventClass = definition.getEventClass();
                    ListenerInvoker invoker = ListenerInvokerEnhanceUtils.createInvoker(receiverBean, definition);
                    eventToInvokers.add(eventClass, invoker);
                } catch (Exception e) {
                    throw new DispatcherInitException(
                            "event [" + definition.getEventClass().getName() + "] init failed.", e);
                }
            }
            init.set(true);
        }
    }
}
```





## 优势

* 低耦合，对业务代码侵入性小，无须业务模块调用相关方法去初始化并启动对应的模块。如果要去掉该模块，直接去掉xml即可，不用改动过多代码。（当然要分情况，例如要去掉项目中的common-ramcache也不能简单的干掉xml，只是说利用这个特性可以干到这一点）
* 如果要复用代码，直接打jar包配xml就好，不用从老的项目复制出来，然后可能这要加点代码，那里加点代码。
* 用户操作简单，只需要配置xml。而且可以通过xml参数配置+默认实现，可以实现最小配置化下最大的自由度。例如上面的监听器例子，如果xml中不配置class，则使用默认的事件转发器。用户也可以自定义自己的事件转发器，例如可计数的事件转发器、多线程事件转发器等等五颜六色的事件转发器，且同时不需要考虑如何把默认的转发器切换成自定义转发器的学习成本。

## 劣势

* 基于spring，不能离开spring
* 不能灵活定义模块初始化时间以及初始化方式，受限于spring的初始化过程