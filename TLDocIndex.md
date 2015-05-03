# Introduction #

Flow Logix Tapestry library is a collection of components, services and utilities that primarily integrates Tapestry into JEE environment, as well as adding commonly used utilities and functionality.

# Feature Index #

## Tapestry Annotations ##
  * [@AJAX Annotation](TLAJAXAnnotation)<p>Use in Ajax Event Handlers for graceful degradation and session tracking / login redirection<br>
<ul><li><a href='TLEJBAnnotation.md'>@EJB Annotation</a><p>Use EJBs in your Tapestry pages and components, including Stateful session beans<br>
</li><li><a href='TLCDISupport.md'>CDI Support / @CDI Annotation</a><p>Use CDI beans in your Tapestry pages and components, including Shiro security in EJBs and CDI beans</li></ul>

<h2>Tapestry Components</h2>
<ul><li><a href='TLDynImg.md'>DynImg Component</a><p>Dynamic image, but viewable in DreamWeaver etc.<br>
</li><li><a href='TLEmptyComponent.md'>Empty Component</a><p>Writes an empty component, for Web Designer friendliness<br>
</li><li><a href='TLSessionMonitor.md'>SessionMonitor Component</a><p>Monitors Web session on the page and redirects to login page or reloads the page accordingly<br>
</li><li><a href='TLUserEnvironment.md'>UserEnvironment Base Class</a><p>Get information about Client Browser and Operating System</li></ul>

<h2>Tapestry Mixins</h2>
<ul><li><a href='TLDisableAfterSubmit.md'>DisableAfterSubmit Mixin</a><p>Disables a submit button after it is clicked<br>
</li><li><a href='TLPeriodicUpdater.md'>PeriodicUpdater, DeferZoneUpdate Mixins</a><p>Periodically update a zone, or update it once after a predetermined period of time<br>
</li><li><a href='TLUpdateEvent.md'>UpdateEvent Mixin</a><p>Trigger an AJAX event for a zone update, including an automatic redirect to a login page if session expires<br>
</li><li><a href='TLCalendarPopupPatch.md'>CalendarPopupPatch Mixin</a><p>Overrides Calendar to have "October 2011" vs. "2011 October" and style cleanup<br>
</li><li><a href='TLColorHighlight.md'>ColorHighlight, ColorHighlightOverride Mixins</a><p>Overrides Tapestry's default Ajax update effect highlight color to custom color<br>
</li><li>ZoneLoadingSpinner mixin<p>Automatically shows loading icon when waiting for any zone update on the page</li></ul>

<h2>Security Integration Classes - Tynamo and JEE</h2>
<ul><li><a href='TLSecurityModule.md'>SecurityModule</a><p>Configurable Security Module, including brute force attack prevention, and session expiration message<br>
</li><li><a href='TLLoginBase.md'>LoginBase and LoginFormBase Classes</a><p>Simplifies creation of custom login screens with Tapestry-Security<br>
</li><li><a href='TLShiroSecurityInterceptor.md'>ShiroSecurityInterceptor Class</a><p>Forwards Shiro authentication to EJB context and CDI beans<br>
</li><li><a href='TLWebSecurityFilter.md'>WebSecurityFilter Class</a><p>Forwards Shiro authentication to Servlet context</li></ul>

<h2>GWT/SmartGWT Tapestry Integration Classes</h2>
<ul><li><a href='TLGwtSupport.md'>GwtSupport Class</a><p>Base class for GWT components within Tapestry</li></ul>

<h2>Tapestry Services</h2>
<ul><li><a href='TLAssetMinimizer.md'>AssetMinimizer</a><p>Minimizes dynamic JavaScript snippets<br>
</li><li><a href='TLExternalPageLink.md'>ExternalPageLink</a><p>Creates links to pages that may be external to tapestry</li></ul>

<h2>Utility Classes</h2>
<ul><li><a href='TLJNDIObjectLocator.md'>JNDIObjectLocator Class</a><p>Centralized and cached JNDI lookup, Guesses bean names by class type<br>
</li><li><a href='TLUtil.md'>Streams Class</a><p>Read a String from Stream<br>
</li><li><a href='TLUtil.md'>ExternalServicesUtil</a><p>Get Tapestry services from other servlets<br>
</li><li><a href='TLUtil.md'>TapestryRemoteServerServlet</a><p>Base Class for GWT-RPC servlet
