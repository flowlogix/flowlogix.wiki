# Introduction #

Tapestry and GWT Utility Classes

# Utility Classes #

  * ## Streams - Utility class to read a String from a Stream ##
> Reads a String from a Stream
> The Stream is not closed or touched in any way other than reading the String

  * ## ExternalServiceUtil - Get Tapestry-IOC services from other servlets ##
> Provides an easy way to acquire instance of a T-IOC Service

> Example:
```
SymbolSource symbolSource = ExternalServiceUtil.getTapestryService(getServletContext(), SymbolSource.class);
```

  * ## TapestryRemoteServiceServlet - Base Class for GWT-RPC servlets ##
> Use TapestryRemoteServiceServlet instead of RemoteServiceServlet for GWT-RPC servers

> Example:
```
@WebServlet({"/.../rowCount"})
public class RowCountServiceImpl extends TapestryRemoteServiceServlet implements RowCountService
{
...
}
```
