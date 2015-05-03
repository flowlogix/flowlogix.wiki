# Introduction #

If you have a web site with Tapestry and non-Tapestry pages,
this service will try to create a link to a Tapestry page,
and if that fails, it will create a link to page that is not
handled by Tapestry

# Details #

```
    String link = externalLink.createLink("eitherTapOrJspPage"); 
...
    private @Inject ExternalPageLink externalLink;
```
