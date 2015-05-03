# Introduction #

Writes an empty element, usually a `<span> or <div>`.
This is for DreamWeaver fidelity, like [DynImg](TLDynImg)
The body of the element is rendered, but informal arguments are not

# Details #

Basically, it is a component that's rendered without its informal arguments,
allowing these arguments to be only visible to the designer.
```
<span t:type="flowlogix/empty" class="DesignerOnlyStyle">
  This body is visible at run-time too, but the class parameter is design-time only
</span>
```
An opposite of this is to use the if(false) component:
```
<span t:type="if" test="false">
  This body visible only to the designer
</span>
```

Empty support the following parameters:
  * element (String, Default is the tag being rendered)
> If you want to override the element type being rendered, so its different at design-time than at run-time
