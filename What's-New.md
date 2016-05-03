## TsTypeInfo 2.5

Added all these functions:

* `createCallSignature`
* `createCallSignatureParameter`
* `createClass`
* `createClassConstructor`
* `createClassConstructorParameter`
* `createClassMethod`
* `createClassMethodParameter`
* `createClassProperty`
* `createClassStaticMethod`
* `createClassStaticMethodParameter`
* `createClassStaticProperty`
* `createDecorator`
* `createEnum`
* `createEnumMember`
* `createFile` -- already done
* `createFunction`
* `createFunctionParameter`
* `createImport`
* `createIndexSignature`
* `createInterface`
* `createInterfaceMethod`
* `createInterfaceMethodParameter`
* `createInterfaceProperty`
* `createNamespace`
* `createReExport`
* `createTypeAlias`
* `createVariable`

It allows for definitions to be created. For example:

```typescript
import {createVariable} from "ts-type-info";

const variable = createVariable({ name: "myName", type: "string" });

variable.write(); // outputs: let variable: string;
```

[Issues](../issues?q=milestone%3A"Version+2.5"+is%3Aclosed)

## TsTypeInfo 2.4

* `TypeDefinition`
    * `getCallSignature`
    * `getDefinition`
    * `getProperty`
    * `getTypeArgument`
* `TypeExpressionDefinition`
    * `getType`
* `ImportDefinition`
    * `addNamedImports`
    * `setDefaultImport`
    * `getNamedImport`
    * `getStarImport`
* `ReExportDefinition`
    * `addNamedExports`
    * `getNamedExport`
    * `getStarExport` 

[Issues](../issues?q=milestone%3A"Version+2.4"+is%3Aclosed)

## TsTypeInfo 2.3

* `async` keyword
* Tuple types
* FileNotFound displays absolute path
* Write get and set accessors
* Write imports and re-exports
* Support `import "./name";`
* Support star import with default import

[Issues](../issues?q=milestone%3A"Version+2.3"+is%3Aclosed)

## TsTypeInfo 2.2

* Added ability to bind writing methods in manipulation methods
* Fix thrown errors' message property (2.2.1)
* Fix error when calling createFile with no parameters (2.2.2)

[Issues](../issues?q=milestone%3A"Version+2.2"+is%3Aclosed)

## TsTypeInfo 2.1

* Multiple function signature support
* Interface index signatures
* Interface call signatures
* Improved writing

[Issues](../issues?q=milestone%3A"Version+2.1"+is%3Aclosed)

## TsTypeInfo 2.0

### Breaking Changes

* [#104](../issues/104) - Removed parent property to reduce complexity 
* [#115](../issues/115) - FileDefinition.defaultExport -> FileDefinition.defaultExportExpression
* [#109](../issues/109) - Using code-block-writer 3.0 - The writer now adds the appropriate indentation when passing it a newline
* [#108](../issues/108) - Throw error when someone specifies a file that doesn't exist

### New Features

#### Manipulation Methods

There are a lot more manipulation methods now. For example: `addInterfaces`, `addArguments`, and `addClasses` to only name a few.

```typescript
myFunction.addParameters({
    name: "myFirstParameter",
    type: "string"
}, {
    name: "mySecondParameter",
    type: "number[]"
    isRestParameter: true
});
```

#### `get[Def]` Methods

Most objects now have `get[Def]` methods. For example:

```typescript
const myClass = file.getClass("MyClass");
// or
const firstClassWithThreeMethods = file.getClass(c => c.methods.length === 3);
```