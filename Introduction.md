# Node dlang

|Contents|
|--|
|[Conversions](https://github.com/NotSpooky/node_dlang/wiki/Conversions)|

Node dlang is a library over [N-API](https://nodejs.org/api/n-api.html#n_api_n_api "N-API") which allows creating NodeJS native modules using only D. These modules can be directly executed by NodeJS or `require`d from Javascript code like any other module.

For that purpose, this library automatically converts between D's and Javascript's types.

There are a couple of simple steps needed:

### Adding Node dlang to your Dub project

Create a DUB project with:
```shell
dub init
```
Assuming JSON format, add the following fields to dub.json:
```json
"dependencies": {
	"node_dlang": "*"
},
"configurations": [
	{
		"name": "example_windows",
		"platforms": ["windows"],
		"targetType": "dynamicLibrary",
		"targetPath" : ".",
		"targetName" : "module.node",
		"postGenerateCommands": ["move module.node.dll module.node"]
	}, {
		"name": "example_posix",
		"platforms": ["posix"],
		"targetName" : "module.node",
		"targetType": "dynamicLibrary",
		"postGenerateCommands": ["mv libmodule.node.so module.node"]
	}
]
```

The configurations make sure the project is built as a dynamic library (Native modules are just dynamic libraries with some special info) and rename the library with the expected .node extension.

Compilation is done with
```shell
dub build
```

And the generated module.node can be require'd from Javascript or, if the MainFunction template is used executed directly from NodeJS.

The library is imported with:
```d
import node_dlang;
```

As of now static functions and constant fields can be exported mixin in exportToJs:

```d
// MainFunction is used to execute on load instead of registering to exports.
mixin exportToJs! (foo, MainFunction!atStart);
``` 
Where foo and atStart are `extern (C)` functions.

Finally, to execute your code from Javascript, you can either use `require` in a JS file:
```javascript
// Use relative paths if you haven't made an NPM package yet
const mymodule = require ('./module.node');
console.log (mymodule.foo (1, 3));
```

Or execute directly with node in case you have `MainFunction`s:
```shell
node example.js
```
In this example, atStart would be executed.