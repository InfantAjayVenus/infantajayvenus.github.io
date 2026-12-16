---
tags:
  - core
  - nodejs
---
- A Symbol is a primitive like Number or Boolean.
- The sole purpose of a Symbol is to be used as a Key in Objects, Maps and WeakMaps.
	- They can also be used as primitive constants as 0-bit identifiers.
- They are a unique primitive value that are not Objects.
- Symbols can be garbage collected despite being primitive values.
- They're not shared by reference like other primitives.
- They exist so that properties can be added to an object as a part of a symbol within that object without clashing with other existing properties.
  ```javascript
  let obj = {
  id: "abc"
  };
  const sym = Symbol('identifier');
  obj[sym] = {
	  id: '123',
  };
  ```  
  - Note that even if a new Symbol was create with the same string key like `const sym2 = Symbol('identifier');`, it will only create a new primitive value rather than sharing reference. `obj[sym2]` will yield undefined as they are two different values.
  - Symbols which are part of the object does not show up on an iterator, which also means it gets dropped when passed to `structuredClone` , `JSON.stringify` or other serialisation like network.
	  - Although Symbols part of a Map can be iterated over.
  - Even if not serialised, if passed across modules without passing the symbol's reference along, it cannot be accessed.
	  - This is not strictly true as we can get all the symbol keys using `Object.getOwnPropertySymbols(obj)` or `Reflect.ownKeys(obj)` . But we will have to walk through all the properties of each symbol to identify the data we're interested in or we'll never know if the data we're looking for is correct or not.
  - `Symbol.for` can help with above case by creating the symbol in a global Symbol registry which lives in the Engine's runtime across modules. So when two different modules create a symbol with `Symbol.for('identifier')` the same symbol is returned. When called the first it creates and sets it in the registry, when called subsequent times, it returns the reference of the existing symbol.
	  - This allows Symbols to be passed across modules as long as the key string is shared / known.
	  - This still doesn't prevent Symbol keys from getting dropped over serialisation.
	  - This also means, global symbols cannot be used as keys for WeakMap, for the same reason as why a string cannot be used.
  - There are some Well-known Symbols like `iterator` which are predefined values set within the Symbol's definition. They can be used like `Symbol.iterator`.