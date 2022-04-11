前言
写这篇文章主要是为了记录阅读《spring5核心原理与30个类手写实战》的笔记，因为内容比较多，容易忘记，同时也是为了方便分享。
spring5简介
spring是什么
Spring框架是一个开放源代码的J2EE应用程序框架，由Rod Johnson发起，是针对bean的生命周期进行管理的轻量级容器（lightweight container）。 Spring解决了开发者在J2EE开发中遇到的许多常见的问题，提供了功能强大IOC、AOP及Web MVC等功能。Spring可以单独应用于构筑应用程序，也可以和Struts、Webwork、Tapestry等众多Web框架组合使用，并且可以与 Swing等桌面应用程序AP组合。因此， Spring不仅仅能应用于J2EE应用程序之中，也可以应用于桌面应用程序以及小应用程序之中。
在spring出现之前，企业应用很多采用了笨重的ejb进行开发，不仅开发效率低，而且运行性能也低，测试也不好测。spring主要提供ioc和aop管理，解决了大多数应用的开发需要，其他特殊的应用开发可以通过插件式引入以支持。发展至今，spring已经又一个单纯的开发框架衍生出一个生态圈。
Spring的特点
方便解耦，简化开发（IOC）
　　Spring内部提供IOC容器，可以将对象间的依赖关系交由Spring进行控制，避免类与类之间的过度依赖而产生程序耦合。用户不必再编写单例模式类、属性文件解析等底层的代码需求，Spring IOC可以让我们可以更专注与上层业务逻辑代码
AOP 编程的支持
　　通过 Spring 的 AOP 功能，方便进行面向切面的编程，许多不容易用传统 OOP 实现的功能可以通过 AOP 轻松应付，比如日志、权限控制等切面，可以和业务逻辑形成正交
full-stack
各组件之间可以无缝衔接，又可以分开使用，应用程序根据需要选择必要的组件即可
声明式事务的支持
　　可以将我们从单调烦闷的事务管理代码中解脱出来，通过声明式方式灵活的进行事务的管理，提高开发效率和质量
方便程序的测试
　　如果使用传统的java测试方法测试spring应用，那么既费时又难以测试。spring测试框架可以用非容器依赖的编程方式进行几乎所有的测试工作，测试不再是昂贵、费时的操作，而是随手可做的事情。
另外spring-test本身提供了诸多的测试组件，比如mock、mvc等，在单元测试和集成测试上都能够开箱即用。
方便集成各种优秀框架
　　Spring 可以降低各种框架的使用难度，提供了对各种优秀框架（Struts、Hibernate、Hessian、Quartz等）的直接支持。
背后的原理还是基于IOC，通过插件式的引入，在获取原生框架对象时，其实获取到的是spring生成的代理对象。
降低 JavaEE API 的使用难度
　　Spring 对 JavaEE API（如 JDBC、JavaMail、远程调用等）进行了薄薄的封装层，使这些 API 的使用难度大为降低。
Java 源码是经典学习范例
　　Spring 的源代码设计精妙、结构清晰、匠心独用，处处体现着大师对设计原则、设计模式灵活运用以及对 Java 技术的高深造诣。它的源代码无意是 Java 技术的最佳实践的范例。
模块介绍
源码结构

逻辑划分

模块间的关系如下图所示

core Container
这是spring的核心模块，由 spring-beans、spring-core、spring-context 和 spring-expression（Spring Expression Language, SpEL） 4 个模块组成。
spring-beans 和 spring-core 模块是 Spring 框架的核心模块，包含了控制反转（Inversion of
Control, IOC）和依赖注入（Dependency Injection, DI）。BeanFactory 接口是 Spring 框架中
的核心接口，它是工厂模式的具体实现。BeanFactory 使用控制反转对应用程序的配置和依赖性规范与实际的应用程序代码进行了分离。但 BeanFactory 容器实例化后并不会自动实例化 Bean，只有当 Bean被使用时 BeanFactory 容器才会对该 Bean 进行实例化与依赖关系的装配。
spring-expression 模块是统一表达式语言（EL）的扩展模块，可以查询、管理、导航运行中的对象，同时也方便的可以调用对象方法、操作数组、集合等。它的语法类似于传统 EL，但提供了额外的功能，最出色的要数函数调用和简单字符串的模板函数。这种语言的特性是基于 Spring 产品的需求而设计，他可以非常方便地同 Spring IOC 进行交互，说白了就是一种领域特定语言或者语法糖。spring-expression本身可以完全作为一个独立模块使用，使用方式有xml中、注解中、javaAPI中。
spring-context 模块构架于核心模块之上，他扩展了 BeanFactory，为她添加了 Bean 生命周期控制、框架事件体系以及资源加载透明化等功能，因为aop对象也是bean对象，所以也归spring-context管。此外该模块还提供了许多企业级支持，如邮件访问、远程访问、任务调度等，ApplicationContext 是该模块的核心接口，她是 BeanFactory 的超类，与BeanFactory 不同，ApplicationContext 容器实例化后会自动对所有的单实例 Bean 进行实例化与
依赖关系的装配，使之处于待用状态。
spring-context-support
spring-context-indexer
AOP
spring-aop 是 Spring 的另一个核心模块，是 AOP 主要的实现模块。作为继 OOP 后，对程序员影响最大的编程思想之一，AOP 极大地开拓了人们对于编程的思路。在 Spring 中，他是以 JVM 的动态代理技术为基础，然后设计出了一系列的 AOP 横切实现，比如前置通知、返回通知、异常通知等，同时，Pointcut 接口来匹配切入点，可以使用现有的切入点来设计横切面，也可以扩展相关方法根据需求进行切入。我们平常说的aop指的是这个模块。
数据访问及集成
由spring-jdbc、spring-tx、spring-orm、spring-jms 和 spring-oxm 5 个模块组成。
spring-jdbc 模块是 Spring 提供的 JDBC 抽象框架的主要实现模块，用于简化 Spring JDBC。主要是提供 JDBC 模板方式、关系数据库对象化方式、SimpleJdbc 方式、事务管理来简化 JDBC 编程，主要实现类是 JdbcTemplate、SimpleJdbcTemplate 以及 NamedParameterJdbcTemplate。
spring-tx 模块是 Spring JDBC 事务控制实现模块。使用 Spring 框架，它对事务做了很好的封装，通过它的 AOP 配置，可以灵活的配置在任何一层；但是在很多的需求和应用，直接使用 JDBC 事务控制还是有其优势的。其实，事务是以业务逻辑为基础的；一个完整的业务应该对应业务层里的一个方法；如果业务操作失败，则整个事务回滚；所以，事务控制是绝对应该放在业务层的；但是，持久层的设计则应该遵循一个很重要的原则：保证操作的原子性，即持久层里的每个方法都应该是不可以分割的。所以，在使用 Spring JDBC 事务控制时，应该注意其特殊性。
spring-orm 模块是 ORM 框架支持模块，主要集成 Hibernate, Java Persistence API (JPA) 和Java Data Objects (JDO) 用于资源管理、数据访问对象(DAO)的实现和事务策略。
spring-jms 模块（Java Messaging Service）能够发送和接受信息，自 Spring Framework 4.1以后，他还提供了对 spring-messaging 模块的支撑。
spring-oxm 模块主要提供一个抽象层以支撑 OXM（OXM 是 Object-to-XML-Mapping 的缩写，它是一个 O/M-mapper，将 java 对象映射成 XML 数据，或者将 XML 数据映射成 java 对象），例如：JAXB,Castor, XMLBeans, JiBX 和 XStream 等，这是非常常用的模块。
Web
由 spring-web、spring-webmvc、spring-websocket 和 spring-webflux4个模块组成.
 spring-web 模块为 Spring 提供了最基础 Web 支持，主要建立于核心容器之上，通过 Servlet 或者 Listeners 来初始化 IOC 容器，也包含一些与 Web标准相关的支持。这层的实现其实是比较底层的，主要涉及web服务相关标准，重点是http协议的实现，如果想单独自己写web应用，其实只用spring-web也是可以的，只不过比较麻烦。
spring-webmvc 模 块 众 所 周 知 是 一 个 的 Web-Servlet 模 块 ， 实 现 了 Spring MVC
（model-view-Controller）的 Web 应用，Controller、ViewAndModel、intercept、handler、模板解析等都是在这层定义，其依赖于spring-web的实现。
spring-websocket 模块主要是与 Web 前端的全双工通讯的协议。（资料缺乏，这是个人理解）
spring-webflux spring5引入的一个新的非堵塞函数式 Reactive Web 框架，WebFlux 以 Reactor 库为基础, 基于异步和事件驱动，可以让在有限的硬件资源里面，提升系统的吞吐量和伸缩性,但 WebFlux 并不能使接口的请求响应时间缩短，仅仅能够提升吞吐量和伸缩性。webflux是响应式编程的典范，可以在诸如Netty，Undertow和Servlet 3.1+容器的服务器上运行。

报文发送
spring-messaging 模块。
  spring-messaging 是从 Spring4 开始新加入的一个模块，主要职责是为 Spring 框架集成一些基
础的报文传送应用，提供了pipe和filter组件对消息进行处理。暂时没有深入研究。
spring-aspects 
自 AspectJ 框架，主要是为 Spring AOP 提供多种 AOP 实现方法。aspectj提供了非常完善的AOP能力，可以编译时织入、编译后织入、加载时织入，几乎能在java class的任何时刻使用织入功能。
spring-instrument
是基于 JAVA SE 中的”java.lang.instrument”进行设计的，主要作用是在 JVM 启用时，生成一个代理类，程序员通过代理类在运行时修改类的字节，从而改变一个类的功能。
Test
  spring-test主要提供集成测试功能，即在不需要发布（程序）到你的应用服务器或者连接到其他企业设施的情况下能够执行一些集成测试或者其他测试对于任何企业都是非常重要的。
mini型spring5解读
简介
本书的小型spring代码只演示spring的核心逻辑，对spring本身很多都进行了简化，比如只有注解管理没有xml配置管理、没有缓存机制、动态代理只支持jdk原生等等，不过麻雀虽小五脏俱全。
环境准备
源码下载
https://github.com/gupaoedu-tom/spring5-samples
maven安装
如果有idea，那么使用idea自带的maven也行
编译代码
进入spring5samples\gupaoedu-vip-spring-2.0目录，执行mvn clean compile命令

idea导入项目
File-Open打开项目选择框，找到gupaoedu-vip-spring-2.0目录，并确定。

项目结构
maven配置
作者的maven配置内容其实不少，不过有不少其实可以按默认配置就行，比如
<build><resources></build>定义
另外就是插件的引入，目前我们compile、resource、war等插件都是可以不用的，我们只需要jetty插件就可以调试整个mvc功能了。
源码结构

IOC实现
总体步骤
在配置文件中配置bean
加载配置文件，扫描bean定义
注册并缓存bean定义
实例化bean对象
自动注入成员
配置文件
在官方spring中，spring一般都有一个总体的配置文件，可能长这样
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd">
    <bean id="userDao" class="com.springTestTwo.Impl.UserDaoImpl"></bean>
</beans>
在其中定义各种bean以及其他配置项，本书为了简化，和spring相关的配置都放在了application.properties文件中

注解定义
包括@Autowired、@Controller、@Service、@Requestmapping、@RequestParam几个spring核心的几个注解。

Bean配置管理

配置定义

这里解释一下为什么要有别名，这其实也是沿用正式版spring的做法，spring中bean可以配置别名，并通过别名引用，且别名要求全局唯一。
配置管理
涉及的类是GPBeanDefinitionReader，该类由两个功能
扫描指定包下的所有类定义
通过解析application.properties文件，找到bean定义的扫描位置，官方的spring可以有很多种扫描方式，支持包扫描、单个扫描、正则表达式扫描等等，本书简化成只支持包扫描。扫描完成之后缓存到一个数组内。
注意的是，因为java编译后抽象类、接口、父类也都编译成class文件，所以这里扫描一并都扫出来了。
提供对外API
通过将类定义封装为GPBeanDefinition对象，返回给调用者，本书的使用者是applicationContext对象。
这里要注意对于接口、抽象类、继承关系的处理，bean也没有继承任何类，本书要处理的仅仅是接口类型。这里解释一下为什么这么复杂，因为一个类的成员声明时，可以用父类、抽象类、接口进行声明，spring要负责处理复杂的继承关系，并要能保证不发生歧义，如果要处理完所有这些情况，恐怕是要编写很多代码，作者这里进行了简化。如果要验证是否是这样，在bean定义的包下定义继承关系就能验证。
最后，loadBeanDefinitions返回的bean定义列表可能是这个样子的

多个扫描路径如何做
本书的接口定义虽然是支持多个配置文件，但是其实实现只支持一个，是可以改造的。
GPApplicationContext-IOC管理
GPApplicationContext基于GPBeanDefinitionReader，是ioc的核心，在构建一个GPApplicationContext对象时，主要完成两件事。

注册
这里的注册简单实现，仅仅是把类定义放入一个hashmap中而已，key是别名，value是GPBeanDefinition。
初始化bean对象并自动注入
在这一步，会初始化那些非延迟加载的类，本书所有类都是非延时加载的，延时加载并没有实现。对于没一个bean定义，最终转到了getBean方法，这也是GPApplicationContext对外提供的获取bean对象的api，下面重点看一下getBean的逻辑。


有几个重点：
官方的spring不会全部一次性加载
本书的实例都是非延时实例化的，spring当然不会这么干，如果类太多那不就成灾难了，本书也没有实现延迟加载功能。
只有@Service、@Controller注解的类才会进行成员自动注入，其他bean不管
ioc容器的缓存逻辑
接口、别名、全名其实都对应一个对象。

@AutoWire注解的属性可能是用接口声明的
如本书mvc的例子

从注册的结果知道，接口类型的类型全名是实现此接口的类，在自动注入时用接口全名去找，因为ioc缓存如前图所示，所以也能找到对象并注入。
注入的问题
这里有个问题，就是比如A类包含B类型属性时，当A先执行实例化时，属性b尝试去容器中找不到，所以注入是失败的。另外一个就是循环依赖问题，官方的spring引入三级缓存处理，本书的例子没有循环依赖。
我们重点看第一种情况的结果

我们看到，modifyService没有被注入成功。
其实在不考虑性能的前提下，有很多解决方案
（1）就是全部先实例化非懒加载的类，然后再逐一对各个实例的属性进行注入
如果bean全部先实例化，此时所有@Autowired都为null，接下来就是再遍历一遍，一个个注入，因为此时ioc缓存已经有所有对象，是不存在找不到注入bean对象情况的。
（2）注入过程中，在查找属性b是当不存在的情况下要先去初始化B实例
	try {
                  getBean(autowiredBeanName);
        }
        catch (Exception e){
                   System.out.println("");
                    continue;
         }
	本书对于这个问题，刚好凑巧，注意是歪打正着，不会去解决这个初始化注入失败问题。原因是虽然初始化时可能存在注解为@Autowire的属性为null，但是在mvc的初始化过程中又调用getBean方法去获取controller，这个时候又进行了一次注入，而这次注入能保证缓存中所有容器需要的实例都建立好了，所以能找到。但是问题是多了很多不必要的步骤，比如又重新实例化了包装对象，正常情况是当对象存在ioc中时，就直接返回了，而不是又去注入一次。
MVC
mvc是基于已经实现的ioc容器的。一个完整的mvc流程如下
web容器启动时，负责提供后台初始化入口
初始化applicationContext
初始化mvc的9大组件
请求到达时，分发器查找到handler，并交给handler处理请求
handler转发请求到业务逻辑处理
业务逻辑返回处理结果
根据结果查找视图解析器，并交给视图解析器处理
视图解析器根据模板渲染结果
返回结果给请求方

类图

Dispatcherservlet的初始化入口
j2ee的servlet标准规范能够让web容器初始化过程中调用到HttpServlet对象的init方法
public void init(ServletConfig config) throws ServletException
其中ServletConfig包含了最基础的配置（web.xml的内容），spring的其他配置就是基于此读取自己的配置文件路径等进行配置的。
初始化applicationContext
实例化applicationContext组件以初始化ioc容器，后续的bean也是通过applicationContext实例的getBean方法获取。
初始化9大组件
springmvc处理请求时涉及到9大组件，各自的功能如下
MultipartResolver
MultipartResolver是一个大家很熟悉的组件，用于处理上传请求，通过将普通的请求包装成MultipartHttpServletRequest来实现。MultipartHttpServletRequest可以通过getFile()方法直接获得文件。如果上传多个文件，还可以调用getFileMap()方法得到 Map< FileName, File> 这样的结构。MultipartResolver的作用就是封装普通的请求，使其拥有文件上传的功能。
LocaleResolver国际化组件
ViewResolver组件的resolveViewName()方法需要两个参数，一个是视图名，另一个就是Locale。参数Locale是从哪来的呢？这就是LocaleResolver组件要做的事。LocaleResolver用于从请求中解析出 Locale，比如在中国Locale当然就是zh-CN，用来表示一个区域。这个组件也是i18n的基础。
ThemeResolver
从名字便可看出，ThemeResolver组件是用来解析主题的。主题就是样式、图片及它们所形成的显示效果的集合。Spring MVC中一套主题对应一个properties文件，里面存放着与当前主题相关的所有资源，如图片、CSS样式等。创建主题非常简单，只需准备好资源，然后新建一个“主题名.properties”并将资源设置进去，放在classpath下，之后便可以在页面中使用了。Spring MVC中与主题有关的类有ThemeResolver、ThemeSource和Theme。ThemeResolver负责从请求中解析出主题名，ThemeSource则根据主题名找到具体的主题，其抽象也就是Theme，可以通过Theme来获取主题和具体的资源。
HandlerMapping
HandlerMapping是用来查找Handler的，也就是处理器，具体的表现形式可以是类，也可以是方法。比如，标注了@RequestMapping的每个方法都可以看成一个Handler。Handler负责实际的请求处理，在请求到达后，HandlerMapping的作用便是找到请求相应的处理器Handler和Interceptor。
HandlerAdapter
从名字上看，HandlerAdapter是一个适配器。因为Spring MVC中Handler可以是任意形式的，只要能够处理请求便可。但是把请求交给Servlet的时候，由于Servlet的方法结构都是doService(HttpServletRequest req, HttpServletResponse resp)形式的，要让固定的Servlet处理方法调用Handler来进行处理，这一步工作便是HandlerAdapter要做的事。
HandlerExceptionResolver
从组件的名字上看，HandlerExceptionResolver是用来处理Handler产生的异常情况的组件。具体来说，此组件的作用是根据异常设置ModelAndView，之后交给渲染方法进行渲染，渲染方法会将ModelAndView渲染成页面。不过要注意，HandlerExceptionResolver只用于解析对请求做处理阶段产生的异常，渲染阶段的异常不归它管，这也是Spring MVC 组件设计的一大原则—分工明确、互不干涉。
RequestToViewNameTranslator
RequestToViewNameTranslator组件的作用是从请求中获取ViewName。因为ViewResolver根据ViewName查找View，但有的Handler处理完成之后，没有设置View，也没有设置ViewName，便要通过这个组件来从请求中查找ViewName。
ViewResolver
ViewResolver即视图解析器，相信大家对这个组件应该很熟悉了。通常在Spring MVC的配置文件中，都会配上一个实现类来进行视图解析。这个组件的主要作用是将String类型的视图名和Locale解析为View类型的视图，只有一个resolveViewName()方法。从方法的定义可以看出，Controller层返回的String类型的视图名viewName最终会在这里被解析成为View。View是用来渲染页面的，也就是说，它会将程序返回的参数和数据填入模板中，生成HTML文件。ViewResolver在这个过程中主要做两件大事：ViewResolver会找到渲染所用的模板（第一件大事）和所用的技术（第二件大事，其实也就是找到视图的类型，如JSP）并填入参数。默认情况下，Spring MVC会为我们自动配置一个InternalResourceViewResolver，是针对JSP类型视图的。
FlashMapManager
说到FlashMapManager组件，得先说一下FlashMap。 FlashMap用于重定向时的参数传递，比如在处理用户订单时，为了避免重复提交，可以处理完post请求后重定向到一个get请求，这个get请求可以用来显示订单详情之类的信息。这样做虽然可以规避用户重新提交订单的问题，但是在这个页面上要显示订单的信息，这些数据从哪里获取呢？因为重定向是没有传递参数这一功能的，如果不想把参数写进URL（其实也不推荐这么做，除了URL有长度限制，把参数都直接暴露也不安全），那么就可以通过FlashMap来传递。只需要在重定向之前将要传递的数据写入请求（可以通过ServletRequestAttributes.getRequest()方法获得）的属性OUTPUT_FLASH_MAP_ATTRIBUTE中，这样在重定向之后的Handler中Spring就会自动将其设置到Model中，在显示订单信息的页面上就可以直接从Model中获得数据。 FlashMapManager就是用来管理FlashMap的。
本书只涉及到HandlerMapping、HandlerAdapter、RequestToViewNameTranslator三个组件的实现。本书的实现方式很简单，这几个初始化的组件都放在Dispatcherservlet对象内作为成员。
handlermapping初始化
for IOC维护的所有类{
    （1）当类有Controller注解是才处理
    （2）从容器中调用getBean方法获取实例，这一步如果获取的是懒加载的类，那么此时会实例化一个对象，并注入属性值
     （3）for遍历该对象的所有带有GPRequestMapping注解的方法{
	         构造一个GPHandlerMapping(url,该方法所属对象，方法Method)  
             	 放入handler队列	 
	     } 
}
结果就是Dispatcherservlet的handlerMapping队列可能长这样（每个队列元素是一个HandlerMapping对象）


初始化参数转换器adapter
for遍历所有的handler对象{
	构造一个GPHandlerAdapter实例（本书所有的都用这一个适配器实现，不过是多个对象，可以
        改造成一个单例）
        放入adapter hash表
}
结果就是Dispatcherservlet的adapter hash表可能长这样

初始化视图转换器
找到模板的根路径
for根路径下每个html文件{
建立一个GPViewResolver对象（本书这里也可以只用一个resolver即可，只不过为了与spring
的多套模板对应，为每个html文件建立了一个resolver对象）
存入视图解析器队列
}
web容器被请求后回调的入口
根据j2ee的servlet标准，请求入口是Dispatcherservlet的doGet和doPost方法
protected void doGet(HttpServletRequest req, HttpServletResponse resp) 
protected void doPost(HttpServletRequest req, HttpServletResponse resp)
委派模式实现请求委派
servlet本身不处理请求，只负责委派到各个handler去处理即可。
获取handler
根据请求参数httprequest对象，获取请求的url，到handler队列中用正则匹配到需要的handler对象。
获取handler对应的adapter
本书虽然都是用同一个adapter类，但是每个handler都有一个自己的adapter实例，此处获取adapter就是到adapter hash表中查找，key是handler对象hashcode。
调用adapter的handle处理方法
adapter的作用就是作为httpRequest和Handler的中间层，这一步就是把httpRequest请求中的参数转换为Handler需要的参数。
主要核心逻辑如下：
for遍历handler的方法形参{
只有当有GPRequestParam注解，以及HttpServletRequest、HttpServletResponse两种类型参数时，才将此参数相关信息压入hash表，key是参数名，value是此参数在方法声明中的位置。
所以这里有个问题，当没有注解时，adapter无法进行参数转换和绑定。
}
for遍历请求request中的参数{
以名称为key查询其在要调用handler方法中的下标，转换后填入调用参数数组。
}
可能用一张示意图更直观，以下面的handler声明为例

第一步就是确定形参的下标，得到结果如下

第二步建立实参数组

第三步是从httpRequest对象中找到实参，按照名称为key找到其所在形参的下标，并填入值（注意，需要根据形参的类型，强制转换实参），结果如下

最后一步就是通过反射调用Handler的真正入口方法，并传递实参数组，得到ModelAndView对象结果。
视图解析器匹配并创建view对象
这一步负责根据业务逻辑返回的modelAndView对象创建一个View渲染对象。

如果handler返回null或者解析器为空则不处理
通过ModelAndView的名称，找到对应的html模板文件，创建一个view渲染对象，并将模板文件名称作为构造参数。
view对象渲染结果
读取html文件，然后进行占位符替换。这里大家可能对spring-expression这个组件没什么印象了，这里要提一下，spring的模板占位符替换其实就是用spring-expression做的。
例子
作者在github上面忘了传部分代码，要演示模板渲染功能，必须实现一个pageAction的Controller，这里附上代码
@GPController
@GPRequestMapping("/")
public class PageAction {
    @GPAutowired
    IQueryService queryService;

    @GPRequestMapping("/first.html")
    public GPModelAndView query(@GPRequestParam("teacher") String teacher) {
        String result = queryService.query(teacher);
        Map<String, Object> model = new HashMap<String, Object>();
        model.put("teacher", teacher);
        model.put("data", result);
        model.put("token", "123456");
        return new GPModelAndView("first.html", model);
    }
}

AOP
本书的例子只支持配置一个aop规则，spring本书是支持多个的。
AOP的一些术语
转自博客https://blog.csdn.net/qq_41910879/article/details/119710253。

Aspect（切面）
在实际应用中，切面通常是指封装的用于横向插入系统功能（如事务、日志等）的类，如下图中的Aspect。该类要被Spring容器识别为切面，需要在配置文件中通过<bean>元素指定。
Joinpoint（连接点）
在程序执行过程中的某个阶段点，它实际上是对象的一个操作，例如方法的调用或异常的抛出。在Spring AOP中，连接点就是指方法的调用。
Pointcut（切入点）
是指切面与程序流程的交叉点，即那些需要处理的连接点。通常在程序中，切入点指的是类或者方法名，如某个通知要应用到所有以add开头的方法中，那么所有满足这一规则的方法都是切入点。
Advice（通知/增强处理）
AOP框架在特定的切入点执行的增强处理，即在定义好的切入点处所要执行的程序代码。可以将其理解为切面类中的方法，它是切面的具体实现。
Target Object（目标对象）
是指所有被通知的对象，也称为被增强对象。如果AOP框架采用的是动态的AOP实现，那么该对象就是一个被代理对象。
Proxy（代理）
将通知应用到目标对象之后，被动态创建的对象。
Weaving（织入）
将切面代码插入到目标对象上，从而生成代理对象的过程。
配置

目的对所有bean，根据配置的切入点规则如果匹配了的话，就使用切面类的各种切面从连接点切入。本书的例子因为毕竟简单，匹配规则配置成了针对所有bean的方法，当然是可以配置成针对特定bean方法的。
类图




创建动态代理对象过程

创建被代理对象
这步就是没有AOP之前通过反射创建的bean对象。
读取AOP配置
本书的实现只支持配置一个AOP，配置读取存入GPAopConfig对象。

这里的代码是可以优化的， 因为只有一个，建立一个单例就行了，而不是每次调用getBean都建立一个对象。
构造GPAdvisedSupport对象
将GPAopConfig配置内容作为构造参数创建GPAdvisedSupport对象。
public class GPAdvisedSupport {
    private Class<?> targetClass; //被代理对象类型
    private Object target; //被代理对象，也就是当前getBean试图获取的对象
    private GPAopConfig config; //aop配置，作为构造参数传递进来
    private Pattern pointCutClassPattern; 
    private transient Map<Method, List<Object>> methodCache; //
}
一个bean对应一个GPAdvisedSupport对象。
GPAdvisedSupport对象解析AOP
记录切入点的正则表达式
利用配置的AOP切入类，反射找到切面类的所有方法，并放入列表
for 遍历被代理类所有方法{
判断方法签名是否符合aop的正则模式就继续，否则结束
根据配置的AOP类的before、after等方法，把每一个方法包装成一个MethodIterceptor对象（构造  参数是切面类的拦截方法Method以及切面类对象实例，注意因为后面要用反射的方式调此方法，因此还需要传递一个实例，本书在这里为每个MethodIterceptor对象创建了一个AOP切入对象，而不是用一个单实例），并放入拦截器队列
当前迭代方法的签名Method作为key，MethodIterceptor对象队列为value放入GPAdvisedSupport对象的hash缓存表，也就是每个切面类的方法都对应一个拦截器队列。
       }
到这一步，相关的配置都存储在了GPAdvisedSupport对象中了。文字可能不够，绘图一目了然

这一步的结果中，每个拦截器对象内部的切面类对象是new出来的不同实例，这是可以优化成一个单例的。
根据GPAdvisedSupport配置建立动态代理对象
本书这里写的不是很好，因为这一步应该在开始就做了，上一步中如果完全匹配不上的话其实还是跑了很多逻辑，浪费了太多性能。
创建代理对象的参数是上一步建立的GPAdvisedSupport实例。动态代理创建可以有很多方式，以jdk的为例：

这里不得不提一下动态代理的概念，动态相对的是静态代理，虽然都是代理模式，但是静态代理是编译时就已经确定了关系，改变不了。动态代理则是运行时动态生成代码，编译之后加载到JVM内存当中。
使用jdk创建动态代理时，必须传递classLoader、被代理对象的所有父类及接口、一个InvocationHandler对象，这个InvocationHandler对象主要提供了回调钩子，声明为
public Object invoke(Object proxy, Method method, Object[] args) throws Throwable
当代理对象被调用某方法时，这个GPJdkDynamicAopProxy对象（继承了InvocationHandler）钩子方法会被回调，在回调方法内，我们可以定制任何事情。老规矩，一张图胜过千言万语：

代理调用过程
在代理对象被调用某方法时，最后自动回调GPJdkDynamicAopProxy对象的钩子方法invoke，接着就是自定义的行为。
获取代理对象当前被调用方法的所有拦截器
因为上一小节中已经把被代理对象每个方法及其拦截器都记录到了GPAdvisedSupport对象内，所以这里借助GPAdvisedSupport对象来获取，不过这里有个地方要注意，传过来的Method对象可能不是被代理类的，而是代理类实现的接口的，所以本书代码做了一定的适配。
建立拦截器调用链路管理器
接着建立GPMethodInvocation对象，用于管理调用链路
public class GPMethodInvocation implements GPJoinPoint {
    private Object proxy; //代理对象
    private Method method;//代理对象被调用的方法
    private Object target;//被代理对象
    private Class<?> targetClass;//被代理对象类型
    private Object [] arguments;//被调用方法的实参
    private List<Object> interceptorsAndDynamicMethodMatchers;//拦截器列表
    private Map<String, Object> userAttributes;
}
GPMethodInvocation对象执行
找到第一个拦截器（一般是before），执行调用，本书为了整个链路顺利进行，每个拦截器内部持有GPMethodInvocation对象的引用，这是一种双向引用。
调用before拦截器的invoke方法，before拦截器的invoke方法先调用了自己的逻辑（其实主要是aop对象的切面before方法），然后调用了GPMethodInvocation对象的process进行链路下一个拦截器的调用。
下一个链路就是after，after的invoke方法先调用下一个链路的处理。
此时来到了异常拦截器，其invoke方法内做了异常保护，try内部的逻辑还是调用下一级链路。
此时拦截器内容已经为空，就调用了被代理对象的业务逻辑。
之后就是一路返回，到after拦截器那，继续往下调用切面对象的after方法逻辑。

这里提一点，因为服务中自动注入的Service是用其接口声明的，在反射调用时，用接口的Method、实例调用是能够调用成功的。

JDBC

ORM

数据库事务


spring5源码
源码托管
从spring3开始，spring就将源码托管到了github，官方不再提供下载链接。
环境准备
gradle
编译
导入idea
运行测试