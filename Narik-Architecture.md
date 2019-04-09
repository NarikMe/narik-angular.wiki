# Narik Architecture

Narik framework divides to multiple libraries that each of them has a separate NPM module. Some of them are critical and some are optional so you can easily choose what you want from Narik.

- **narik-infrastructure**
    This library contains base interfaces and classes that are used in Narik.
    It also contains **shared enums**, **Injection Tokens**
- **narik-core**
    This library is the core of Narik. Many core services of Narik are implemented in this library. It also contains narik decorators.
- **narik-common**
    This library contains some share utility classes, extension methods and directives
- **narik-app-common**
This library is like **narik-core **. Base classes and services that are needed for an application are implemented in this library.

- **narik-ui-core**
This library contains base classes for Narik UI components. All other narik UI libraries should inherit these library classes to create new ui component. This guarantees that all different ui library follows a unified standard and signature.  
[More Information about UI component framework](https://github.com/NarikMe/narik-angular/wiki/UI-component-framework)

- **narik-ui-material**
This library contains all Narik UI component wrappers for Angular Material
- **narik-ui-devextreme**
This library contains all Narik UI component wrappers for Devextreme
- **narik-ui-ng-bootstrap**
This library contains all Narik UI component wrappers for Ng-Bootstrap
- **narik-ui-ngx-bootstrap**
This library contains all Narik UI component wrappers for Ngx-Bootstrap
- **narik-ui-primeng**
This library contains all Narik UI component wrappers for Primng
Narik **narik-client-storage**
This library implements client-store  dataprovider.  
[More Information about Data framework](https://github.com/NarikMe/narik-angular/wiki/Data-framework)

- **narik-jwt-authentication**
This library implements jwt authentication.  
[More Information about Authentication and Authorization serviceservice](https://github.com/NarikMe/narik-angular/wiki/Authentication-and-Authorization-service)

- **narik-signalr-client**
This library implements SignalR client .
