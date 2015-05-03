# Introduction #

This module is automatically included to configure the integration modules.
It exports Tapestry @Symbols to customize this configuration.

The security module has the following features:
  * Configures Login Screen extensions with Tapestry-Security
  * Detects whether JavaScript has been turned on in the browser
  * Configures Login redirection on session expiry and an appropriate message
  * Configures authentication propagation of between Tapestry/Shiro and Servlet/JEE security models
  * When user login is unsuccessful, delays further attempts at login, thus preventing brute force attacks
  * Disallow Asset directory listing in certain cases: [Issue TAP5-1779](https://issues.apache.org/jira/browse/TAP5-1779)

# Details #

SecurityModule exports the following Tapestry @Symbols:
  * Utilizes Tynamo Tapestry-Security LOGIN\_URL, UNAUTHORIZED\_URL and SUCCESS\_URL symbols

  * Symbols.REMEMBER\_ME\_DURATION / flowlogix.security.remembermeduration
> Length of the "Remember Me" authentication period, in days.  Default is 2 weeks
  * Symbols.INVALID\_AUTH\_DELAY / flowlogix.security.invalid-auth-delay
> Length of the delay after an unsuccessful login, in seconds.
> Prevents brute force attacks.  Default is 3
  * Symbols.SESSION\_EXPIRED\_MESSAGE / flowlogix.security.session-expired-message
> Message to show when redirected to a login screen upon session expiry.
> Default is "Your Session Has Expired"
