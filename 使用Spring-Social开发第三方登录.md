#OAuth协议简介
- 服务提供商 Provider
- 资源所有者 Resource
- 第三方应用 Client
举例来说：很多应用都可以使用微信登录，这些应用从微信中获取相关的用户信息，那么微信就是服务提供商，而资源的所有者就是用户本身，而第三方应用就是真正使用的应用。

在服务提供商中，还有两个概念：
- 认证服务器 Authorization Server
- 资源服务器 Resource Server
还是举上面的例子：应用访问微信时，首先访问的是微信后台的认证服务器，当认证服务器同意以后，返回一个token给第三方应用，然后第三方应用才能拿着这个token去微信后台的资源服务器获取用户信息。

下面是OAuth协议的流程图：
![oauth协议.png](http://upload-images.jianshu.io/upload_images/4302734-5362141fa37ec51b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/620)
根据第二步同意授权的不同，可以分为如下几种授权模式：
1. 授权码模式 authorization code
2. 密码模式 resource owner password credentials
3. 客户端模式 client credentials
4. 简化模式 implicit

这里我们主要将最常见的授权码模式：
![授权码模式](http://upload-images.jianshu.io/upload_images/4302734-bef9b011b1061035.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/620)
从图中可以看出授权码模式和其他几种模式不同之处有二：
1. 授权码模式中，第三方应用先将用户导向到认证服务器中，用户同意授权这个操作是在认证服务器中完成的。比如我们选中微信登录，我们使用微信扫二维码登录这一步就是同意授权。而其他登录同意授权是在第三方应用中完成的，这就有可能发生第三方应用伪造用户同意授权的情况。
2. 认证服务器收到用户同意授权后发送授权码给第三方应用，然后第三方应用再拿着授权码去申请token。而其他授权模式是直接去申请令牌的。

当第三方应用从资源服务器中获取到用户信息后，根据用户信息构建Authentication并放入SecurityContext后就完成了类似于微信登录这种第三方登录的功能了，完整的流程图如下：
![image.png](http://upload-images.jianshu.io/upload_images/4302734-217b93666c411055.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/620)
而这个流程实际上已经由SpringSocial实现了,所以接下来我们来学习如何使用spring social实现第三方登录。

我们先来了解一下使用spring social过程中的一些接口。
在服务提供商方面封装了几个接口：
1. 在服务提供商相关方面提供了一个称为ServiceProvider的接口。使用OAuth2.0协议过程中，spring social模块又基于这个接口实现了一个抽象类，称为AbstractOAuth2ServiceProvider，针对不同的第三方登录，如QQ，微信，微博就需要实现对应的实现类。
2. 在上图中第一步到第五步这些oauth2协议中的步骤实现提供了一个称为OAuth2Operations接口和相应的抽象类OAuth2Template。
3. 上图中的第六步由于每个应用实现都不同，spring social提供了ApiBinding接口和对应的AbstractOAuth2ApiBinding抽象类。
4. 前面三个接口都是和服务提供商相关的接口，而第7步只和第三方应用相关的，用户封装用户信息，实现登录，为此spring social 提供了一个connection接口（注意有很多种connection接口，注意区分），相应的，也提供了一个OAuth2Connection抽象类。为方便使用spring social以工厂模式来进行实现，提供了一个ConnectionFactory抽象类以及对应的OAuth2ConnectionFactory实现类，我们只要使用这个实现类就可以创建connection实例并完成封装用户信息的工作。实际上OAuth2ConnectionFactory封装了1,2,3三点中的所有步骤。