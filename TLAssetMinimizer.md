# Introduction #

Use AssetMinimizer service if you need to insert JavaScript snippets into your page.
It will minimize them in produciton mode.

# Details #
To disable the minification, set the `flowlogix.minimize-assets` symbol to false

Ths script in this example is inserted on the page minimized in production mode:
```
public class ColorHighlight
{
    @SetupRender
    void init()
    {
        js.addScript(script, highlightColor);
    }


    private @Inject @Path("ColorHighlight.js") Asset scriptAsset;
    private @Inject AssetMinimizer minimizer;
    private final String script = minimizer.minimize(scriptAsset);

    private @Parameter(required=true, defaultPrefix=BindingConstants.LITERAL)
            @NotNull String highlightColor;
    private @Environmental JavaScriptSupport js;
} 
```
