# 单体应用和微服务的区别
1. 单体应用是一个归档包(例如war格式)包含所有功能的应用程序，通常被称为单体应用，即使集群或模块化但依然没有改变结构，UI和若干业务模块最终都被打包在一个war包中，该war包包含了整个系统所有的业务功能。
2. 单体应用存在的一些问题
* 复杂性高：添加一个简单的功能，或者修改一个BUG都会带来隐含的缺陷。
* 技术债务：随着时间推移和需求裱花和人员更迭，类似于"不坏不修"。
* 部署效率低：随着代码的增加，构建和部署的时间也会增加。
* 可靠性差：某个应用BUG，例如死循环可能导致整个应用的崩溃。
* 扩展能力有限：单体应用只能作为一个整体进行扩展，无法根据业务模块的需要进行伸缩。
* 阻碍技术创新：例如把某项技术转换，时间和成本都是很高的。
3. 微服务的定义：微服务结构风格是一种将一个单一应用程序开发为一组小型服务的方法，每个服务运行在自己的进程中，服务间通信采用轻量级通信机制(通常用HTTP资源API)。这些服务围绕业务能力构建并且可通过安全自动部署机制独立部署。这些服务共用一个最小型的集中式的管理，服务可用不用的语言开发，使用不同的数据存储技术。
4. 微服务架构的优点
* 易于开发和维护：一个微服务只会关注一个特定的业务功能，所以它业务清晰，代码量较少。开发和维护单个微服务相对简单。而整个应用是由若干个微服务构建而成的，所以整个应用也会被维持在一个可控状态。
* 单个微服务启动较快：单个微服务代码量较少，所以启动比较快。
* 局部修改容易部署：单体用用只要又修改，就要重新部署整个应用。微服务解决了这样的问题。一般来说，对某个微服务进行修改，只需要重新部署这个微服务就可以。
* 技术栈不受限制：在微服务架构中，可以结合项目业务及团队的特点，合理地选择技术栈
* 按需伸缩：可根据需求需要，实现细粒度的扩展。例如，系统中的某个微服务遇到了瓶颈，可以集合这个微服务的业务特点，增加内存，升级CPU或者增加节点。
5. 微服务带来的挑战
* 运维要求高：在单体架构中，只需要保证一个应用的正常运行。而在微服务中，需要保证几十甚至几百个服务的正常运行与协作，测试很爽的。
* 分布式固有的复杂性：使用微服务架构是分布式系统。对于一个分布式系统，系统的容错，网路延迟，分布式事务等都会带来巨大的挑战
* 接口调整成本高：微服务之间通过接口进行通信。如果修改某一个微服务的API，可能使用了该接口的微服务都需要调整。
* 重复劳动：很多微服务可能都会使用到相同的功能，而这个功能并没有达到分解为一个微服务的程度，这个时候，可能各个服务都会开发这一功能，从而导致代码重复，尽管可以使用共享库来解决这个问题，但是共享库在在多语言环境下不一定行的通。
6. 微服务设计原则
* 单一原则：单一职责原则指的是一个单元(类，方法或者服务等)只应关注调整个系统功能中单独，有界限的一部分。
* 服务自治原则：服务自治是指每个微服务应具备独立的业务能力，依赖与运行环境。在微服务架构中，服务是独立的业务单元，应该与其他服务高度解耦。每个微服务从开发，测试，构建，部署。都应当可以独立运行，而不应该依赖其他的服务。
* 轻量级通信机制：微服务之间应该通过轻量级的通信机制进行交互。轻量级通信机制应该具备两点：①体量较轻②应该是跨语言，跨平台的。微服务架构中，常用的协议有REST,AMQP,STOMP,MQTT等。
* 微服务的粒度：微服务的粒度是难点，也是常常争论的难点。应当使用合理的粒度划分微服务，而不是一味地把服务做小，代码量的多少不能作为微服务划分的依据，因为不同的微服务本身的业务复杂性不同，代码也不同。在微服务的设计阶段，就应该确定其边界。微服务之间应该相对独立且保持松耦合
# 微服务的注册与发现
1. 服务提供者，服务消费者，服务发现组件三者的关系
* 各个微服务在启动时，将自己的网络地址等信息注册到服务发现组件中，服务发现组件会存储这些信息。
* 服务消费者可从服务发现组件查询服务服务提供者的的网络地址，并使用该地址调用服务提供者的接口。
* 各个微服务与服务发现组件使用使用一定机制(例如心跳)通信。服务发现组件若长时间与某服务实例通信，就会注销该实例。
* 微服务网络地址发生变更(例如实例增减或者IP端口发生变化等)时，会重新注册到服务发现组件。使用这种方法，服务消费者就无须人工修改提供者的网络地址。
2. 服务发现组件(服务注册中心,每个服务默认是注册的到中心，所以要registerWithEureka=false)应该具备以下功能
* 服务注册表：是服务发现组件的核心，它用来记录各个微服务的信息，例如微服务的名称，IP，端口等。服务注册表提供API和管理API，查询API用于查询可用的微服务实例，管理API用于服务的注册和注销。
* 服务注册与服务发现：服务注册时指微服务在启动时，将自己的信息注册到服务发现组件上的过程。服务发现是指查询可用微服务列表及其网络地址的机制
* 服务检查；服务发现组件使用一定机制定时检测已注册的服务，如发现某实例长时间无法访问，就会从服务注册表中移除该实例.
3. Eureka的的服务注册中心(@EnableEurekaServer在启动类上加上)
```
server:
 port: 8888  
eureka:  
 client:  
  registerWithEureka: false;  //表示是否将自己注册到Eureka Server上，默认为true。由于是当前应用所以false。  
  fetchRegistery: false     //表示是否将自己注册到Eureka Server获取注册信息。默认为true。因为是单点不需要同步所以为false。  
  serviceUrl:  
   defaultZone: http://localhost:8888/eureka/ //设置与Eureka交互的地址，查询服务和注册服务都需要依赖这个地址。默认是http://localhost:8888/eureka/.  
```
4. Eureka的服务注册中心上注册微服务(@EnableEurekaClient在启动类上加上)[服务消费者和服务提供者均不同，不要混淆]
```
spring:
 applicaiton:
  name: whc-cloud-user  //这是你的微服务在服务注册中心上的名称
eureka:  
 client:
  serviceUrl:  
   defaultZone: http://localhost:8888/eureka/  
 instance:
  prefer-ip-address: true  //设置为true表示这个服务(提供或者消费者)要注册在服务注册中心上
```
5. Eureka的高可用
* 修改本地hosts 127.0.0.1 peer1 peer2 
* 高可用的意思就是不让Eureka Server服务注册中心一旦发生问题导致其他服务调用的问题，所以就是集群Eureka Server，让服务注册中心相互注册到对方的节点上面,具体操作和以上的操作相似。
```
spring:
 //要指定profile=peer1
 profiles：peer1  //peer2也是再相互注册就可以完成，以后的微服务再注册可以注册两种上面也可以选择其一注册，因为多个Eureka Server之间的数据会相互同步。
```
6. 健康检查和用户认证请自行解决,不再累述。
# Ribbon实现刻划断侧负载均衡
1. Ribbon是Netflix发布的负载均衡器，它有助于控制HTTP和TCP客户端的行为。为Ribbon配置服务提供者列表后，Ribbon就可基于某种负载均衡算法，自动地帮助服务消费者去请求。Ribbo默认为我们提供了很多地负载均衡算法，例如轮询，随机等。也可以自定义地负载均衡算法。
2. Ribbon整合服务消费者
```
@Bean
@LoadBalance //加上这个注解就可以使RestTemplate具备负载均衡地能力，想要深入请自己看源码。
public RestTemplate restTemplate(){
return new RestTemplate();
}
```
3. 虚拟主机名
`
服务注册地时候地spring.applicaiton.name会自动映射你的微服务地网络地址(localhost:server port)
`
# Feign实现声明式REST调用
```
# GET请求多参数的URL(GET不能使用@RequestBody)

方法一:
@FeignClidnt(name="whc-cloud-user(虚拟主机名上文注册的名字)")
public interface UserFeignClient{
@RequestMapping(value="/get",method= RequsetMethod.GET)
public User get1(@RequsetParam("id")Long id,@RequsetParam("username")String username);
}

方法二:
@FeignClidnt(name="whc-cloud-user(虚拟主机名上文注册的名字)")
public interface UserFeignClient{
@RequestMapping(value="/get",method= RequsetMethod.GET)
public User get1(@RequsetParam Map<String,Object> map);
}

//调用的时候
public User get(String username,String password){
HashMap<String,Object> map=Maps.newHashMap();
map.put("id","1");
map.put("username","赵亮");
return this.userFeignClient(feign接口).get2(map);
}
```
```
# Post请求包含多个参数

# 服务提供者的Controller
public class UserController{
@PostMapping("/post")
public User post(@RequsetBody User user){
...
  }
}

# Feign求请求的时候

@FeignClientI(name="whc-cloud-user")
public interface UserFeignClient{
@RequsetMapping(value="/post",method=RequsetMethod.POST)
public User post(@RequsetBody User user);
}
```

```
#使用Feign上传文件

#一定要导入feign-form相关依赖 feign-form和feign-form-spring(均为@3.0.3)

#编写上传文件的Feign Client

@FeignClient(name="whc-cloud-user",configuration= UploadFeignClient.MultipartSupport.Class)
public interface UploadFeignClient{
@RequsetMapping(value="/upload",method= RequstMethod.POST,produces = {MediaType.AOOLCATION_JSON_VALUE},
consumes = MediaType.MULTIPART_FORM-DATA-VALUE)
@ResponseBody

```




