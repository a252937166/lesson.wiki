代码分支：[feature-lesson10](https://github.com/a252937166/lesson/tree/feature-lesson10)

# 什么是Filter

Filter就是我们常说的过滤器，在web应用的开发中，如果存在Filter，那么所有的请求都会先经过Filter处理一遍，才会到我们的Controller中，Controller处理结束后的响应又回到Filter中，由Filter再次加工然后返回给前端。所以一般情况下，我们可以使用Filter来做数据清洗，或者数据封装工作，上一篇文章中的`ValueFilter `就是Filter的一个典型的数据封装的运用。

# Filter的生命周期

```java
//初始化
public void init(FilterConfig filterConfig) throws ServletException;
```

和我们编写的Servlet程序一样，Filter的创建和销毁由WEB服务器负责。 web 应用程序启动时，web 服务器将创建Filter 的实例对象，并调用其init方法，读取web.xml配置，完成对象的初始化功能，从而为后续的用户请求作好拦截的准备工作（filter对象只会创建一次，init方法也只会执行一次）。开发人员通过init方法的参数，可获得代表当前filter配置信息的FilterConfig对象。

```java
//拦截请求
public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException;
```

这个方法完成实际的过滤操作。当客户请求访问与过滤器关联的URL的时候，Servlet过滤器将先执行doFilter方法。FilterChain参数用于访问后续过滤器。

```java
//销毁
public void destroy();
```

Filter对象创建后会驻留在内存，当web应用移除或服务器停止时才销毁。在Web容器卸载 Filter 对象之前被调用。该方法在Filter的生命周期中仅执行一次。在这个方法中，可以释放过滤器使用的资源。

# 实现一个Filter


## 功能

我们实现一个验证用户密码的功能，在filter中获取用户名和密码，如果错误则拒绝请求。

## 加密和解密

新建了一个`AESUtils.java`的文件，加密方式使用apache的Hex工具实现的AES加密，当然加密解密方式可以按照个人喜好随意修改。

## filter

将`account=a;password=1c3169abaedcc6baa5a75852bbca999b`，设置到请求的cookie中，其中`1c3169abaedcc6baa5a75852bbca999b`是`AESUtils.encrypt("password")`的值

```java

/**
 * @author Administrator
 */
@WebFilter(filterName = "login", urlPatterns = "/login/*")
public class LoginFilter implements Filter {

    @Override
    public void init(FilterConfig filterConfig) {

        System.out.println("----------------------->过滤器被创建");
    }

    @Override
    public void doFilter(ServletRequest servletRequest, ServletResponse servletResponse, FilterChain filterChain) throws IOException, ServletException {
        HttpServletRequest req = (HttpServletRequest) servletRequest;
        Cookie[] cookies = req.getCookies();
        String account = null;
        String password = null;
        //判断有没有cookie
        if (cookies != null) {
            for (Cookie cookie : cookies) {
                if ("account".equals(cookie.getName())) {
                    account = cookie.getValue();
                }
                if ("password".equals(cookie.getName())) {
                    password = cookie.getValue();

                }
            }
        }
        //如果账号密码不为空，验证密码
        if (account != null && password != null && password.equals(AESUtils.encrypt("password"))) {
            filterChain.doFilter(servletRequest, servletResponse);
        } else {
            throw new RuntimeException("密码错误");
        }

    }

    @Override
    public void destroy() {
    }
}
```
其中`urlPatterns = "/login/*"`表示要拦截的路径，`LessonApplication.java`加上`@ServletComponentScan(basePackages = "com.ouyang.lesson.filter")`注解

写一个controller，请求路径是/login/test

```java
/**
 * @author ouyangduning
 * @date 2019/10/20 20:13
 */
@RestController
@RequestMapping("login")
public class LoginController {

    @GetMapping("test")
    public MyResponse test() {
        return new MyResponse(ResponseEnum.SUCCESS);
    }
}
```

## 模拟请求

使用postman，在header中添加key为`Cookie`，value为`account=a;password=1c3169abaedcc6baa5a75852bbca999b`，请求地址为`127.0.0.1:8080/login/test`，会返回`请求成功`。再修改`password`的值，会返回`密码错误`。说明filter已经配置成功了。

