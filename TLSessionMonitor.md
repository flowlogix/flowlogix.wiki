# Introduction #

Controls how the user's session expiration is handled.
This component is useful in pages that require a session.
For example, if this component is present in a page that requires a login,
after the session expires, the user is automatically redirected to a login page.
It can also extend the user's session indefinitely (keepAlive) as long
as the page containing the component is running in a browser.

# Details #

SessionMonitor works in conjunction with Security module and the login screen to present a
"Session Expired" message if there was a redirect to the login screen due to session expiring.

```
  <f:sessionMonitor idlecheck="900"/>
```

SessionMonitor supports the following parameters:
  * keepAlive (Boolean) Default is false
> Determines whether to extend the user's session as long
> as the browser window is open

  * idleCheck (Integer)
> How often to check for expired session, in minutes
> Default is 15 minutes

  * endedHandler (String, JavaScript method)
> optional handler to call when session expires
