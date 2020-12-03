## From Javascript to D
Do note that using [N-API](https://nodejs.org/api/n-api.html#n_api_n_api)'s `napi_value` allows lazy¹ conversion from most Javascript types (function types are one exception). This library includes N-API and some simple tools to simplify working with `napi_value`s, however, it's recommended to only use them when low-level management is needed. in general it's a better idea to use the following implemented conversions:

### Eager/by value
The values are converted for all the members (in structures/collections) and modifications from the D side of the converted values produce no effects on the JS side. Similar to copy by value.

Boolean -> bool

Number -> byte, ubyte, short, ushort, int, uint, float, double

Object -> Associative arrays, plain structs
Undefined/Null -> Can be represented with `std.typecons.Nullable`, conversion of a null value back to JS yields null instead of undefined.

String -> string, wstring (no dstring).

Array -> Type []


### Lazy/by reference
Members and indices are accessed with Javascript as middleman, this means that unused members produce no overhead but aren't checked. Modifications from D side also affect the corresponding Javascript side.

Function -> delegate

Object -> JSObj, JSVar (JSObj is a template which allows defining the expected members, functions and types of the object, while JSVar doesn't do checks).

Multiple possible types -> Algebraic (actually uses a different internal object, as the expected type must be specified with a template parameter).

## From D to Javascript

Here everything except JSVar/JSObj is sent by value, when the D side must be modified use either functions, delegate*, return values or store mutable from JS values as JSVar/JSObj. 

bool -> Boolean

byte, ubyte, short, ushort, int, uint, float, double -> Number

Associative array, struct, JSObj, JSVar -> Object

std.typecons.Nullable when null -> Null

string, wstring -> String

function, delegate * -> Function, note that delegates must be sent as pointers because it's important to keep them alive from D.

std.variant.Algebraic and std.typecons.Nullable export to their contained data respective type.