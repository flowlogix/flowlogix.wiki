# Introduction #

Tapestry and Tapestry-Security use Shiro for authentication/authorization.
This authentication would ordinarily not be available to other Servlets in
the Web application.  WebSecurityFilter solves this problem automatically.
Just by using this Library, your Shiro authenticated user is automatically
available in your other Servlets.

# Details #

WebSecurityFilter is added automatically in your Servlet 3.0 context
using Annotations.
Now you can freely use Shiro in all your Servlets.

In certain cases, such a cluster failover, WebSecurityFilter gets called without
Shiro getting initialized at all.  In such cases, a method for backup Shiro initialization
only in this circumstance is provided.  Configuration example (partial web.xml) listed below.

```
    <absolute-ordering>
        <name>my-tapestry-filter</name>
        <name>WebSecurityFilter</name>
        <others/>
    </absolute-ordering>

  <filter>
        <filter-name>WebSecurityFilter</filter-name>
        <init-param>
            <param-name>backupShiroInit</param-name>
            <param-value>true</param-value>
        </init-param>
        <init-param>
            <param-name>realms</param-name>
            <param-value>com.myapp.website.security.MyRealm1, com.myapp.website.security.MyRealm2</param-value>
        </init-param>
        <init-param>  <!-- Optional -->
            <param-name>securityManager</param-name>
            <param-value>org.apache.shiro.web.mgt.DefaultWebSecurityManager;</param-value>
        </init-param>
  </filter>
```
