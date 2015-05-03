# Introduction #

Default Tapestry DateField is great, but still has some things to be desired.
This mixin patches the DateField to fix some easy problems that can be accomplished here.

Usage Eaxmple: Add this into your layout component:
```
    private @Mixin CalendarPopupPatch calendarPatch;
```

# Details #

The following issues with the DateField are fixed:
  * Calendar popup heading/month picker shows "2011 October" instead of "October 2011"
  * Invalid dates entered manually prevents the calendar popup functioning properly: [Issue TAPS-805](https://issues.apache.org/jira/browse/TAP5-805)
  * Calendar popup heading does not appear on Windows due to incorrect color style: [Issue TAPS-1799](https://issues.apache.org/jira/browse/TAP5-1799)
