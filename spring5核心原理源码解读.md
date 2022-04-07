# 环境准备



1、Dispatcherservlet对象
（1）servlet标准规范能够让web容器初始化过程中调用到HttpServlet对象的init方法
public void init(ServletConfig config) throws ServletException
其中ServletConfig包含了最基础的配置，spring的其他配置就是基于此读取自己的配置文件路径等进行配置的。

（2）容器还在前端有数据请求时，自动调用
doGet和doPost方法
protected void doGet(HttpServletRequest req, HttpServletResponse resp) 
protected void doPost(HttpServletRequest req, HttpServletResponse resp)
spring能够拿到HttpServletRequest、HttpServletResponse就可以拿到url、各种参数、写入结果。
 设计模式当中Dispatcherservlet是一种委派模式，通过找到各个url的handle处理器，转发给各个handle去处理。
（3）初始化
其中最重要的就是GPApplicationContext对象的初始化。
然后才是9大组件的初始化，这是mvc的组件，建立在ioc容器建立好的前提上，本书只初始化了hadler、adapter、视图转换器三种。
（a）handler初始化
for spring维护的所有类（当然可以是懒加载的）{
    （1）当类有Controller注解是才处理
    （2）从容器中调用getBean方法获取实例，这一步如果获取的是懒加载的类，那么此时会实例化一个对象，并注入属性值
	（3）for遍历该对象的所有带有GPRequestMapping注解的方法{
	         构造一个GPHandlerMapping(url,该方法所属对象，方法Method)  
             放入handler队列	 
	     }
	 
}

（b）初始化参数转换器adapter
for遍历所有的handler队列{
	构造一个GPHandlerAdapter实例（本书所有的都用这一个适配器实现）
    放入adapter队列
}

（c）初始化视图转换器
找到模板的根路径
for根路径下每个html文件{
建立一个GPViewResolver对象
存入视图解析器队列。
}


2、GPApplicationContext
public class GPApplicationContext extends GPDefaultListableBeanFactory implements GPBeanFactory {
    private String [] configLoactions;
    private GPBeanDefinitionReader reader;
    //这个是
    private Map<String,Object> factoryBeanObjectCache = new ConcurrentHashMap<String, Object>();
    //扫描的包下有多少个接口、抽象类、类就有多少个，key是
    private Map<String,GPBeanWrapper> factoryBeanInstanceCache = new ConcurrentHashMap<String, GPBeanWrapper>();
}
（1）初始化
spring中相当重要的一个类，负责配置的读取以及容器的维护，并对外提供getBean等方法获取容器内的Bean，其初始化就是在Dispatcherservlet的初始化过程中进行的。
（2）构造方法可以接受多个配置文件
构造时，进行如下的步骤：
（a）类扫描器扫描得到各个类如何加载的元数据信息
真正的spring也是需要知道要维护哪些类的，不可能维护整个虚拟机的所有类到容器中。
借助于GPBeanDefinitionReader
public GPBeanDefinitionReader(String... locations)
接收多个配置文件，这个配置文件是GPApplicationContext的构造参数中的参数。
从配置文件中获取到去哪里扫描类，当然spring真正实现还提供了注解用于指定去哪里扫描，扫描得到的结果放入列表中。
这些类的元数据信息被包装进GPBeanDefinition
public class GPBeanDefinition {
    private String beanClassName;//实例化时用哪个类去做，是全称
    private boolean lazyInit = false;
    private String factoryBeanName;  //是简称，本书的版本是有点问题的，因为不同包下的同类名具有相同的简称，会有冲突，直接在后续的注册时就抛出异常了
    private boolean isSingleton = true;
}
注意一个包下面不仅仅有类，还有接口，本书的作者就只简单地把接口也用实现其的类来代替了。得到的结果如下
GPBeanDefinition(a,xxx.A)
GPBeanDefinition(com.xx.xxx.ainterface,xxx.A)
注意非抽象类和接口、抽象类key的区别。
在spring实现中如果@Service等注解有值，则此处的key应该就是注解的值，在@AutoWire也应该用该值注解，因为在容器中查找实例时，是用该注解值作为key去查找的。
注意，包下的类、抽象类、接口都是扫出来的，因为编译都为他们生成了class文件。
（b）注册类到容器中
其实注册这里就是存入一个hashmap而已，key是类型的简称
protected final Map<String, GPBeanDefinition> beanDefinitionMap = new ConcurrentHashMap<String, GPBeanDefinition>();
（c）非延时加载的类全部实例化到容器的缓存中
本书的实例都是非延时实例化的，spring当然不会这么干，如果类太多那不就成灾难了。
for遍历所有的已注册类且非延时加载类{      1）非延时时调用getBean方法，该方法其实既是获取bean的方法，也是往容器内实例化对象的过程，即当容器内不存在此对象时，就构造一个放入容器，再从容器中拿出，后面的懒加载也是直接调该方法。实例化过程就是调用类的无参构造方法（spring已经支持有参，且支持注入构造参数），构造过程中如果有aop，那么会创建代理对象代替真实对象，最后将对象写入一个hashmap缓存：
 Map<String,Object> factoryBeanObjectCache = new ConcurrentHashMap<String, Object>();
 key是简称以及类全名。
 这样有个地方要注意，
 2）针对具有service、controller等注解的类，遍历所有属性
 for所有属性{
	当有注解GPAutowired时，尝试去容器中查找以及缓存的实例。
	注意这里有个问题，就是比如A类包含B类型属性时，当A先执行实例化时，属性b尝试去容器中找不到，所以注入是失败的。spring在这种情况下需要在查找属性b是当不存在的情况下要先去初始化B实例。但是又会引入新的问题，就是循环依赖时会出现死循环，spring用三级缓存解决。
	本书的例子可以暂时这样解决
	                try {
                        getBean(autowiredBeanName);
                    }
                    catch (Exception e){
                        System.out.println("");
                        continue;
                    }
	可能还有另外一种方式，就是全部先实例化非懒加载的类，然后再逐一对各个实例的属性进行注入。
	但是本书对于这个问题，刚好凑巧，原因是虽然初始化时可能存在注解为@Autowire的属性为null，但是在mvc的初始化过程中又调用getBean方法去获取controller，这个时候又进行了一次注入，而这次注入能保证缓存中所有容器需要的实例都建立好了，所以能找到。但是问题是多了很多不必要的步骤。
 }
}
至此，context的初始化完成。


3、mvc请求及响应过程
当前端经过请求到达web容器后，web容器根据servlet规范，最终调用了servlet的doGet或者doPost方法。此时我们用委派模式去分发请求，交由各个handler去处理。
（1）获取handler
根据请求参数httprequest对象，获取请求的url，到handler队列中用正则匹配到handler对象
（2）获取handler对应的adapter
本书虽然都是用同一个adapter类，但是每个handler都有一个自己的adapter实例，此处获取adapter就是到adapter队列中查找。
（3）参数转换
for遍历handler的方法形参{
只有当有GPRequestParam注解，以及HttpServletRequest、HttpServletResponse两种类型参数时，才将此参数相关信息压入hash表，key是参数名，value是此参数在方法声明中的位置。
所以这里有个问题，当没有注解时，adapter无法进行参数转换和绑定。
}
for遍历请求request中的参数{
以名称为key查询其在要调用handler方法中的下标，转换后填入调用参数数组。
}
调用handler方法
（4）视图解析器匹配并创建view对象
如果handler返回null或者解析器为空则不处理
到解析器列表中（其实本书就一个实例），解析器通过ModelAndView的名称（和html文件对应）创建一个view对象。
（5）view对象渲染结果
读取html文件，然后进行占位符替换。


4、aop
本书主要基于jdk的动态代理实现。
代理实例的生成在GPApplicationContext的getBean方法中，步骤在instantiateBean方法调用时。
（1）第一步就是加载配置文件中的配置
本书中只支持一个切入类，因为配置文件没有配置多个。
配置的内容以GPAopConfig对象形式作为GPAdvisedSupport的构造函数。
每个AOP Bean都实例化一个GPAdvisedSupport对象来处理后续逻辑，因为每个bean的配置不一样，配置当做构造参数传给GPAdvisedSupport。当然因为逻辑都是类似的，也可以做成单例实现。
public class GPAdvisedSupport {
    private Class<?> targetClass; //被代理对象类型，这里不会出现接口、抽象类

    private Object target; //被代理对象

    private GPAopConfig config; //aop配置

    private Pattern pointCutClassPattern; 

    private transient Map<Method, List<Object>> methodCache; //
}
（2）GPAdvisedSupport set方法设置被代理对象，以及被代理类型
（3）GPAdvisedSupport 解析
利用配置的AOP切入类，反射找到切入类的所有方法，并放入列表
利用配置的被代理类，反射找到被代理类的所有方法，并放入列表
for遍历被代理类所有方法{
   如果方法签名符合aop的正则模式就继续
   根据配置的AOP类的before、after等方法，把每一个方法包装成一个MethodIterceptor对象（构造参数是切面类的拦截方法Method以及切面类对象实例，注意因为后面要用反射的方式调此方法，因此还需要传递一个实例，本书在这里为每个MethodIterceptor对象创建了一个AOP切入对象，而不是用一个单实例），并放入拦截器队列
   当前被代理类方法签名Method作为key，MethodIterceptor对象队列为value放入GPAdvisedSupport对象的hash缓存表，也就是每个切面类的方法都对应一个拦截器。
   拦截器父类的成员定义
   public abstract class GPAbstractAspectAdvice implements GPAdvice {
    private Method aspectMethod;
    private Object aspectTarget;
  }
  说明拦截器都持有切面对象以及其方法。
}
到这一步，相关的配置都存储在了GPAdvisedSupport对象中了。
（4）如果当前被代理对象的方法和aop规则匹配了，那么要生成代理对象
本书这里写的不是很好，因为这一步应该在上一步那做，上一步中如果完全匹配不上的话其实还是走了很多逻辑，浪费了太多性能。
创建代理对象的参数是和当前正在创建的Bean绑定的GPAdvisedSupport实例，创建代理用jdk的动态代理
public class GPJdkDynamicAopProxy implements  GPAopProxy,InvocationHandler{
    private GPAdvisedSupport advised; //这个对象就是前面几步创建的对象 @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        List<Object> interceptorsAndDynamicMethodMatchers = this.advised.getInterceptorsAndDynamicInterceptionAdvice(method,this.advised.getTargetClass());
        GPMethodInvocation invocation = new GPMethodInvocation(proxy,this.advised.getTarget(),method,args,this.advised.getTargetClass(),interceptorsAndDynamicMethodMatchers);
        return invocation.proceed();
   }
}
（5）后续在代理类被调用方法时，由jdk动态代理过程自动转到invoke方法。
由getInterceptorsAndDynamicInterceptionAdvice方法获得拦截器列表。不过这里有个地方要注意，传过来的Method对象可能不是被代理类的，而是接口的，所以本书做了一定的适配。
public List<Object> getInterceptorsAndDynamicInterceptionAdvice(Method method, Class<?> targetClass) throws Exception{
        List<Object> cached = methodCache.get(method);
        if(cached == null){
            Method m = targetClass.getMethod(method.getName(),method.getParameterTypes());

            cached = methodCache.get(m);

            //底层逻辑，对代理方法进行一个兼容处理
            this.methodCache.put(m,cached);
        }

        return cached;
}

接着建立GPMethodInvocation对象，用于管理调用链路
public class GPMethodInvocation implements GPJoinPoint {


    private Object proxy; //代理对象
    private Method method;//代理对象被调用的方法
    private Object target;//被代理对象
    private Object [] arguments;
    private List<Object> interceptorsAndDynamicMethodMatchers;//拦截器列表
    private Class<?> targetClass;//被代理对象类型

    private Map<String, Object> userAttributes;
}
（6）GPMethodInvocation对象执行链路过程
找到第一个拦截器（一般是before），执行调用，本书为了整个链路顺利进行，每个拦截器内部持有GPMethodInvocation对象的引用，这是一种双向引用。
调用before拦截器的invoke方法，before拦截器的invoke方法先调用了自己的逻辑（其实主要是aop对象的切面before方法），然后调用了GPMethodInvocation对象的process进行链路下一个拦截器的调用。
下一个链路就是after，after的invoke方法先调用下一个链路的处理。
此时来到了异常拦截器，其invoke方法内做了异常保护，try内部的逻辑还是调用下一级链路。
此时拦截器内容已经为空，就调用了被代理对象的业务逻辑。
之后就是一路返回，到after拦截器那，继续往下调用切面对象的after方法逻辑。

这里提一点，因为服务中自动注入的Service是用其接口声明的，在反射调用时，用接口的Method、实例调用是能够调用成功的。


















































