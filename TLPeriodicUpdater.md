# Introduction #

Use PeriodicUpdater mixin in a zone for delayed update or a periodic update
after a predetermined time interval

In the following example, a zone is refreshed one time, 5 seconds later
after an event triggered it's initial refresh using PeriodicUpdater.
This can be useful to inform the user of a change in status of an operation,
and then change it back to the default some time afterward:
```
  <t:zone t:id="status" mixins="flowlogix/PeriodicUpdater"
          event="updateStatus" period="5" deferOnce="true">
    <h3>E-Mail Operation Status: ${emailStatus}</h3>
  </t:zone>
```

PeriodicUpdater is used to keep refreshing a zone not just once,
but continually every time interval

# Details #

PeriodicUpdater supports the following parameters:
  * event (String, Required)
> AJAX event handler to refresh the zone

  * context (String)
> Any kind of context to be passed to the event handler

  * period (Integer) Default is 2
> How long to wait, in seconds, before refreshing the zone

  * deferOnce (Boolean) Default is false
> If set to true, the zone update is deferred until the zone is refreshed,
> and it is refreshed only once from there
