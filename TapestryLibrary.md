# Flow Logix Tapestry Library #
> 
## Major Features ##

  * New Tapestry annotations such as [@AJAX](TLAJAXAnnotation) for automated session tracking and graceful degradation
  * Session tracking with automatic redirection to login page, even from AJAX requests, if required
  * Form submits from the browser history are handled properly, automatically, instead of throwing exception to the user
  * Components including DynImg, SessionMonitor and Login
  * Mixins including DisableAfterSubmit, DeferZoneUpdate, AjaxLoadingSpinner, and UpdateEvent
  * Use [@EJB](TLEJBAnnotation) annotation in Tapestry objects, including Stateful session beans and bridge Tapestry and JEE
  * Use Shiro Security annotations in EJB and CDI beans
  * CDI (Context and Dependency Injection) Support - Thanks to Magnus Kvalheim
  * Use tapestry-jpa with multiple databases easily with PersistenceRegistry
  * Improved Tapestry DateField calendar functionality
  * Bridges Security between Tapestry-Security/Shiro, EJBs and REST Services
  * Create GWT Components and use them in Tapestry pages / components with GwtSupport
  * End-to-End integration with GWT and SmartGWT
  * Override Tapestry Ajax highlight colors easily with a mixin
  * Automatic wait cursor while waiting for Ajax request (ZoneLoadingSpinner mixin)
  * build-core, a pre-made Maven POM parent for Tapestry and GWT to work with JEE
  * Skinny WAR support, deploy-on-save support for Glassfish and NetBeans

### Runtime Environment ###
The library will run on Java 7+ and in any Servlet or JEE container<br>
Some more advanced features require Servlet 3.0 and a full JEE container such as Glassfish.<br>
<br>
<h3>Compatibility</h3>
Versions 0.8.9 and earlier are compatible with Tapestry 5.3,<br>
All later versions are compatible with Tapestry 5.3.1 and later.<br>
Version 1.4-SNAPSHOT is available for Tapestry 5.4 Beta<br>
<br>
<h3>How to Download</h3>
Releases are in Maven Central Repository.<br>
<br>
<i>Please use the library as a whole and we welcome any contributions that you may have.<br>
We strongly discourage you from copying and pasting this source code piecemeal.</i>

<h3>Documentation</h3>
The Library is documented mostly in the <a href='TLDocIndex.md'>Documentation Wiki</a> <br>
Javadoc is included in the Maven download.<br>
<br>
<h3>Examples</h3>
Examples can be found in the <a href='http://code.google.com/p/hope-website'>Hope Website Project</a>

<h2>Usage</h2>

<h3>pom.xml</h3>
<pre><code>    &lt;dependencies&gt;<br>
        &lt;dependency&gt;<br>
            &lt;groupId&gt;com.flowlogix&lt;/groupId&gt;<br>
            &lt;artifactId&gt;flowlogix-tapestry&lt;/artifactId&gt;<br>
            &lt;version&gt;x.x&lt;/version&gt;<br>
        &lt;/dependency&gt;<br>
    &lt;/dependencies&gt;<br>
</code></pre>

<h3>pom.xml: brings in required dependencies</h3>
<pre><code>    &lt;parent&gt;<br>
        &lt;groupId&gt;com.flowlogix&lt;/groupId&gt;<br>
        &lt;artifactId&gt;tapestry-build-core&lt;/artifactId&gt;<br>
        &lt;relativePath&gt;tapestry-build-core/pom.xml&lt;/relativePath&gt;<br>
        &lt;version&gt;x.x&lt;/version&gt;<br>
    &lt;/parent&gt;<br>
</code></pre>

<h3>pom.xml: if you are running in Jetty or Tomcat, brings in Glassfish runtime dependency</h3>
<pre><code>    &lt;dependency&gt;<br>
        &lt;groupId&gt;org.glassfish.main.extras&lt;/groupId&gt;<br>
        &lt;artifactId&gt;glassfish-embedded-all&lt;/artifactId&gt;<br>
        &lt;version&gt;4.0&lt;/version&gt;<br>
        &lt;scope&gt;runtime&lt;/scope&gt;<br>
    &lt;/dependency&gt;<br>
</code></pre>

The library brings in Tynamo Tapestry-Security into the mix, which requires<br>
the following in your AppModule.java:<br>
<pre><code>    public static void contributeWebSecurityManager(Configuration&lt;Realm&gt; configuration) {<br>
	ExtendedPropertiesRealm realm = new ExtendedPropertiesRealm("classpath:shiro-users.properties");<br>
	configuration.add(realm);<br>
    }<br>
</code></pre>
Also, you need to put an empty <i>shiro-users.properties</i> in your <i>src/main/resources directory</i>

<h3>$HOME/.m2/settings.xml: (optional) Activate the Skinny WAR profile</h3>
<pre><code>&lt;settings&gt;<br>
  &lt;activeProfiles&gt;<br>
      &lt;activeProfile&gt;skinny-war&lt;/activeProfile&gt;<br>
  &lt;/activeProfiles&gt;<br>
&lt;/settings&gt;<br>
</code></pre>

<h3>Generating Runtime Dependencies from your project using tapestry-build-core (optional)</h3>
<pre><code>$ mvn dependency:copy-dependencies dependency:copy antrun:run<br>
</code></pre>

Or you can create a dependency profile which you can activate manually:<br>
<pre><code>$ mvn -Pdeps<br>
</code></pre>
Your Project's pom.xml (excerpt)<br>
<pre><code>&lt;project&gt;<br>
  &lt;profiles&gt;<br>
    &lt;profile&gt;<br>
      &lt;id&gt;deps&lt;/id&gt;<br>
      &lt;build&gt;<br>
        &lt;defaultGoal&gt;dependency:copy antrun:run&lt;/defaultGoal&gt;<br>
         ...<br>
      &lt;/build&gt;<br>
    &lt;/profile&gt;<br>
  &lt;/profiles&gt;<br>
&lt;/project&gt;<br>
</code></pre>

<h3>$HOME/.m2/settings.xml / pom.xml (optional) to use the Snapshot repository</h3>
<pre><code> &lt;settings&gt;<br>
    &lt;profiles&gt;<br>
        &lt;profile&gt;<br>
            &lt;id&gt;sonatype-nexus-snapshots&lt;/id&gt;<br>
            &lt;activation&gt;<br>
                &lt;activeByDefault&gt;true&lt;/activeByDefault&gt;<br>
            &lt;/activation&gt;<br>
            &lt;repositories&gt;<br>
                &lt;repository&gt;<br>
                    &lt;id&gt;central-snapshots&lt;/id&gt;<br>
                    &lt;url&gt;https://oss.sonatype.org/content/repositories/snapshots/&lt;/url&gt;<br>
                    &lt;releases&gt;<br>
                        &lt;enabled&gt;false&lt;/enabled&gt;<br>
                    &lt;/releases&gt;<br>
                    &lt;snapshots&gt;<br>
                        &lt;enabled&gt;true&lt;/enabled&gt;<br>
                    &lt;/snapshots&gt;<br>
                &lt;/repository&gt;<br>
            &lt;/repositories&gt;<br>
        &lt;/profile&gt;<br>
    &lt;/profiles&gt;<br>
&lt;/settings&gt;<br>
</code></pre>
