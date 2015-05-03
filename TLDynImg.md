# Introduction #

In Tapestry, you may find yourself putting this in your tamplate:
```
  <img src="${context:image/tapestry_banner.gif}" alt="Banner"/>
```
This works well, but does not show up correctly in an HTML designer such as DreamWeaver,
thus negating one of the tenets of Tapestry, which is to separate the domain of the designer and the programmer.
This is especially true if you your image source is dynamic.

DynImg component solves that problem:
```
  <f:dynimg t:id="logo_top_white_Image" src="${context:images/Logo_Top_White.png}">
    <img src="/website/images/Logo_Top_White.png" /> 
  </f:dynimg>
```

# Details #

In the example above, _f:DynImg_ renders at runtime, which can be a dynamic image,
but at design-time, a static image shows up in the HTML designer, which makes the site look
realistic to the designer.

DynImg supports all the attributes that `<img>` tag supports via Tapestry's informal parameter mechanism.
This can be turned off via the _renderInformals_ component parameter.
