# ng generate
Generates and/or modifies files based on a schematic.
ng generate <schematic> [options]
ng g <schematic> [options]
## schematic
* appShell
* application
* class
* component
* directive
* enum
* guard
* interceptor
* interface
* library
* module
* pipe
* service
* serviceWorker
* webWorker

## Create a feature module with routing
Next, you’ll need a feature module with a component to route to. To make one, enter the following command in the terminal, where customers is the name of the feature module. The path for loading the customers feature modules is also customers because it is specified with the --route option:

`ng generate module customers --route customers --module app.module`

This creates a customers folder with the new lazy-loadable module CustomersModule defined in the customers.module.ts file. The command automatically declares the CustomersComponent inside the new feature module.

Because the new module is meant to be lazy-loaded, the command does NOT add a reference to the new feature module in the application's root module file, app.module.ts. Instead, it adds the declared route, customers to the routes array declared in the module provided as the --module option.