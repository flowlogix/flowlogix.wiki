# Introduction #

Sometimes, it's useful to trigger another AJAX event when a zone is refreshed.
For example, a form needs to be updated in response to a selection.
UpdateEvent mixin is used to call an arbitrary event that is triggered by a Zone update.

In this example, the _gridUpdated_ event handler gets called every time the Grid refreshes,
either by paging through it, sorting, or other user actions:
```
    <t:zone t:id="usersGridZone" t:mixins="flowlogix/UpdateEvent" updateEvent="gridUpdated">        
      <table t:id="usersGrid" t:type="grid" border="1" source="userList" 
           t:rowClass="evenOdd.next" exclude="_persistence_shouldRefreshFetchGroup"/>
    </t:zone>
```

# Details #

UpdateEvent supports the following parameters:
  * updateEvent (String)
> AJAX event handler to call after a zone is refreshed

  * context (String)
> Any kind of context to be passed to the event handler
