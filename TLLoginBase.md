# Introduction #

In order to implement a Login screen with Tynamo Tapestry-Security,
it was necessary to duplicate a lot of functionality present in Tynamo already.
Both LoginBase and LoginFormBase include this basic functionality so you
can develop a Login screen while reusing this functionality from the base classes

The LoginFormBase class also detects whether JavaScript has been enabled in the browser,
and puts it into a Session attribute

# Details #
Login functionality is split up between a Login page and a LoginForm component.
The page handles the basic layout and contains the LoginForm component,
which does the heavy lifting of the authentication process.

LoginBase is an abstract class.  It exports the `${message`} (ReadOnly) Property.
It requires you to override getLoginMessage() method, which should return the message
to display to the user upon logging in.  If the login screen is presented upon a session
expiration, the `sessionExpiredMessage` is presented instead.

Here is an example of a Login page
```
public class Login extends LoginBase
{
    @Override
    protected String getLoginMessage()
    {
        return "You are Unknown User.  Please Log In";
    }
}
```

---

LoginFormBase handles the details of authentication.
The main requirement is to call the login() method.
LoginFormBase also detects whether JavaScript is disabled in the browser

Here is an example of a LoginForm component
```
public class LoginForm extends LoginFormBase
{
    public Object onActionFromLoginForm()
    {
        try
        {
            return login(login, password, rememberMe, null);
        }
        catch(Exception e)
        {
            loginResultMessage = "Authentication Error";
            return null;
        }
    }

    public String getLoginResultMessage()
    {
        if (StringUtils.hasText(loginResultMessage))
        {
            return loginResultMessage;
        } else
        {
            return " ";
        }
    }


    private @Property String login;
    private @Property String password;
    private @Property boolean rememberMe;
    private @Persist(PersistenceConstants.FLASH) @Setter String loginResultMessage;
}
```

---

How to determine if JavaScript is disabled:

Layout.java:
```
   private @SessionAttribute Boolean javaScriptDisabled;
```
The variable will be true if JavaScript is disabled in the client browser
