# about
standards describe the standard feature library and implementation details of any given endpoint.

# syntax

syntax is simple, taking the form of a function call:
```glass
opration(parameters)
```
parameters can contain expressions, evaluations, or blocks:
```glass
operation(~((67*564+97/67)&6),*(get,()),{
   more(code,goes,here)
})
```
as well as the external call:
```glass
external_source.operation(paramenters)
```
comments:
```glass
 ;this is a comment! yay!
```

# api
## importing
Importing should come in two forms, a from-text-form(ftf) and a from-ast-form(faf).\
Importing an ast is unlikely but it does have its use cases. Asts are always json.
#### example
```js
let inst = new glass()
inst.importftf(`
  lop (23, {
     ;TODO: create standard logging 
  })
`)
```
## functions
Functions can be inserted into the program, however the method by which, is by nesesity implemetation based,\
but should in theory, be simmilar to the example.
#### example
```js
inst.importftf("name.log('Hello, World!')")
inst.insertfunc('name','log',(args)=>{
  console.log(args);
})
```
## globals
Globals are inserted in a simmalar way to functions.
#### example
```js
inst.insertglobal('name','threehalfs',1.5)
```
## classes
## callbacks