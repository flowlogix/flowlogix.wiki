# Introduction #

When a Zone gets updated, Tapestry uses an AJAX highlight effect to show that
the zone has been updated.  This highlight color is yellow by default,
and cannot be changed.  ColorHighlightOverride mixin
allows you to change this effect's color.

The mixin also fixes a Tapestry bug that sometimes
allows highlight color to become stale on a page:
[See TAP5-2014 for Details](https://issues.apache.org/jira/browse/TAP5-2014)

**For Tapestry 5.4, the highlight effect has been removed**<br>
Use ColorHighlight mixin to replicate that functionality<br>
<br>
<h1>Details</h1>

The mixin supports the following parameter (BindParameter):<br>
<ul><li>highlightColor (String)<br>
</li></ul><blockquote>Color for the effect<br>
</blockquote><ul><li>highlightColor (String)<br>
</li></ul><blockquote>Color for the effect<br>
</blockquote><ul><li>highlightInterval (Integer) (for T5.4 only)<br>
</li></ul><blockquote>speed of the effect.  If zero or not specified, defaults to 800<br>
<hr />
<i>ColorHighlightOverride</i> overrides the default color for all Zones on the page.</blockquote>

Layout.java:<br>
<pre><code>    // set up a parameter with a default so we can override it from a page<br>
    private @Parameter(defaultPrefix = BindingConstants.LITERAL, value = "#5AACFD") @NotNull String highlightColor;<br>
    private @Parameter(defaultPrefix = BindingConstants.LITERAL) int highlightInterval; // T5.4 only<br>
    private @Mixin ColorHighlightOverride highlightOverride;<br>
</code></pre>
Page.tml:<br>
<pre><code>&lt;div t:type="layout" highlightColor="#EEFFFF"&gt;<br>
    ...<br>
&lt;/div&gt;<br>
</code></pre>
