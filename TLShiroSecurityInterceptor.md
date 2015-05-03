# Introduction #

Tapestry and Tapestry-Security use Shiro for authentication/authorization.
Ordinarily, if Tapestry pages use EJBs, especially Remote EJBs,
the Shiro authentication context is lost and unknown to the EJB.
ShiroSecurityInterceptor solves this problem by propagating Shiro authentication
context to EJBs and CDI beans via the native authentication mechanism.
This works for Remote EJBs as well

# Details #

All you need to do is to add ShiroSecurityInterceptor to your EJB,
and then you can use Shiro as you would in any other piece of code
```
@Stateful
// Optional @Interceptors, if you don't include the Interceptor in your ejb-jar file
@Interceptors({ ShiroSecurityInterceptor.class }) 
public class UserSession implements UserSessionRemote
{
    @PostConstruct
    public void init()
    {
        // fetch the Principal from Shiro
        UserAuth principal = SecurityUtils.getSubject().getPrincipal().oneByType(UserAuth.class);
        if (principal != null)
        {
            doInit(principal.getWebUser());
        }
    }
}
```

Alternatively, you can intercept all EJBs in your ejb-jar.xml file (incl. .war WEB-INF directory)
```
<?xml version="1.0" encoding="UTF-8"?>
<ejb-jar xmlns = "http://java.sun.com/xml/ns/javaee" 
         version = "3.0" 
         xmlns:xsi = "http://www.w3.org/2001/XMLSchema-instance" 
         xsi:schemaLocation = "http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/ejb-jar_3_0.xsd">
    <interceptors>
        <interceptor>
            <interceptor-class>com.flowlogix.security.ShiroSecurityInterceptor</interceptor-class>            
        </interceptor>    
    </interceptors>
    <assembly-descriptor>
        <interceptor-binding>
            <ejb-name>*</ejb-name>                
            <interceptor-class>com.flowlogix.security.ShiroSecurityInterceptor</interceptor-class>
        </interceptor-binding>    
    </assembly-descriptor>
</ejb-jar>
```

## CDI Bean Security Example ##
In order to use Shiro annotations in your CDI beans, you have to do the following:
  * Add an interceptor class into CDI application:
```
@Interceptor @ShiroSecure
public class ShiroSecurityInterceptor extends com.flowlogix.security.ShiroSecurityInterceptor
{
    // intentionally left blank
}
```
  * Mention that interceptor in your beans.xml file
```
        <interceptors>
            <class>com.my.app.ShiroSecurityInterceptor</class>
        </interceptors>
```
  * Use Shiro annotations in your @ShiroSecure CDI bean
```
@ShiroSecure
@RequiresRoles("manager")
public class SampleSecureBean
{
    public void manage() { 
        // ... do management stuff
    }
}
```
