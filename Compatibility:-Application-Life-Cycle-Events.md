ASP.NET Core does not provide support for the IIS Integrated Pipeline. Therefore, the events of the [ASP.NET Application Life Cycle for IIS 7.0][[IIS7Lifecycle](https://learn.microsoft.com/en-us/previous-versions/aspnet/bb470252(v=vs.100))] are now executed as part of the ASP.NET Core request handling.

CoreForms acts as an _Endpoint_ in the [ASP.NET Core Middleware order][[AspNetCoreMiddlewareOrder](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/?view=aspnetcore-6.0#middleware-order)]. Integrated Pipeline events will therefore be executed 

* _within_ the middleware pipeline
* _outside_ of CoreForms page execution

This might work for some event type, especially those that closely interact with application code. Other event handlers, especially those that work on an infrastructure level and/or should be shared with other endpoints such as MVC, must typically be ported to the new middleware infrastructure.

