# Introduction #

Common problem in web form submission is that it is possible to click the submit button twice,
resulting in multiple orders for the same item or other inconsistencies in the Application state.
Along with other solutions, DisableAfterSubmit mixin will disable the button after it's pressed,
and re-enable it when a page, or a specific zone is refreshed

# Details #

DisableAfterSubmit works via JavaScript, so it's not an comprehensive solution,
and should be combined with other solutions such as ClickOnce from Tapestry JumpStart.

As you can see in the example below, the button is inside a form that updates a zone,
_status_ in this case.  After either _eraseJunk_ or _sendDrafts_ button is pressed,
the button is disabled until after the _status_ zone gets refreshed.
This all happens automatically.

```
  <form t:type="form" zone="status">
	<h1>Press 
	<button t:type="submit" value="Here" event="eraseJunk" t:mixins="flowlogix/DisableAfterSubmit">
	  <t:remove>Here</t:remove>
	</button>
	to Erase Junk Email</h1>
	<h1>Press 
	<button t:type="submit" value="Here" event="sendDrafts" t:mixins="flowlogix/DisableAfterSubmit">
	  <t:remove>Here</t:remove>
	</button>
	to Send Draft Emails</h1>
  </form>
```

---

This mixin supports the following parameter:
  * disableAfterSubmitEnabled (Boolean)
> Controls whether this Auto-Disable functionality is enabled for this component

---

## Auto-Disable After Submit for All Submit Components ##

Placing this mixing in your Layout page will auto-enable DisableAfterSubmit in all `<t:submit>` components, or components that are derived from `<t:submit>` components.

Layout.java:
```
  private @Mixin DisableAfterSubmit disableAfterSubmit;
```


This behavior can be turned off or on for individual submit elements by using **disableAfterSubmitEnabled** parameter:
```
  <input t:type="submit" t:id ="fromMemory" type="button" value="Update From Memory"
                              disableAfterSubmitEnabled="false" event="updateFromMemory" />
```
