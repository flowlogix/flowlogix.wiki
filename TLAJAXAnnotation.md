# Introduction #

When using Tapestry event handlers, you can either return a Block
or page class/instance for page navigation,
depending on if its an AJAX request or not.  You cannot return both.
This prevents reuse of the component and the event handler in AJAX and non-AJAX scenarios,
known as graceful degradation.  @AJAX annotation allows you to return Block
in either case, and the code will handle the non-AJAX case automatically.

## Session Support ##

Using AJAX event handlers bring up issues if there are instance variables on the page
that are stored in the session, such as @Persist, @SessionState or @SessionAttribute fields.
There can be cases when an event handler gets called but the session is expired,
leading to access of uninitialized variables.
The @AJAX annotation handles this case automatically by default.
If an event is triggered, and the session has expired in the mean time,
the event handler will not get called, and the page is redirected to itself.
This accomplishes three things:
  * The event handler is not called for an inconsistent object
  * The page is reloaded, and is made consistent by initialization and activation logic
  * If required, the user will be prompted to log in, and re-establish the session
If this behavior is not desired, you can use @AJAX(requireSession = false).<br>
For example, if the page/compoent does not have any session variables or state.</li></ul>

<h3>Discarding persistent variables ###

You can use @AJAX(discardAfter = true) if you don't want to keep @Persist'ed values
after the AJAX calls.  This is useful for graceful degradation and Flash @Persist 'ed
instance variables.

### Basic use case with automatic session handling and graceful degradation ###
```
    @OnEvent(value = "updateFromMemory", component = "fromMemory")
    @AJAX
    private Block updateFromMemory()
    {
        return usersGridZone.getBody();
    }
```

### Using Flash @Persist'ed variables and no session on the page ###
```
    @OnEvent(value = "sendDrafts")
    @AJAX(discardAfter = true, requireSession = false)
    private Block sendDrafts()
    {
        int numSent = emailManager.sendDrafts(draftFolderName, sentFolderName);
        if(numSent > 0)
        {
            emailStatus = String.format("Draft E-Mail%s Sent (%d)", (numSent > 1)? "s": "", numSent);
        }
        else
        {
            emailStatus = String.format("Draft E-Mail%s Sent (%d)", (numSent > 1)? "s": "", numSent);
        }
        return status.getBody();
    }

    private @Getter @Persist(PersistenceConstants.FLASH) String emailStatus; 
    private @InjectComponent Zone status; 
```

## Examples ##
Can be found [Here](http://code.google.com/p/hope-website/source/browse/#hg%2Fsrc%2Fmain%2Fjava%2Fcom%2Fflowlogix%2Fwebsite%2Fpages)
