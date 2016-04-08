## Supported

Taking a look at [the definition file](https://github.com/dsherret/ts-type-info/blob/master/ts-type-info.d.ts) helps.

* Call signatures
    * Type parameters
    * Parameters
    * Return type
* Class
    * Type parameters
    * Extends
    * Implements
    * Constructor
    * Methods / Static methods
    * Properties / Static methods
* Decorators
    * Name
    * Arguments
* Enums
    * Members
* Functions
    * Type parameters
    * Return types
    * Parameters
* Import / re-export statements
* Interface
    * Type parameters
    * Extends
    * New signatures
    * Methods
    * Properties
* TypeAliases
* Namespaces / modules
* Variables

## Unsupported

- Property destructuring ([#31](../issues/31))
- Multiple function signatures ([#114](../issues/114))
- Async ([#55](../issues/55))
- Item order ([#113](../issues/113))

If there's something you really want then open up an [issue](https://github.com/dsherret/ts-type-info/issues) on github or help contribute!