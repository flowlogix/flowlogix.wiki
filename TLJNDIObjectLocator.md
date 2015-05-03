# Introduction #

This class is used internally by the @EJB annotation.
You can use it inside services or in any other place where @EJB annotation does not work.

# Details #

You can locate beans by name, or interface class (where it strips the Local or Remote suffix) to find the actual
EJB name.

JNDIObjectLocator caches lookups of beans.  Since it does not know whether the bean
is Stateless or Stateful, there is a parameter to the lookup() method to tell it so.

**Important:** Always use stateful = true argument if you are looking up a Stateful
session bean.  This will prevent caching, which will lead to random errors and
session leakage, if not used correctly.

Here is an example of looking up Stateless bean:
```
    private final JNDIObjectLocator jndiLocator = new JNDIObjectLocator();
    private final WebusersFacadeLocal webUsers = jndiLocator.getObject(WebusersFacadeLocal.class);
    private final MenuListLocal menuList = jndiLocator.getObject(MenuListLocal.class);
```
