---
tags:
  - nodejs
  - web-dev
---
- A `WeakSet` or a `WeakMap` are similar to the raw data structure except that they hold a weak reference to the Objects stored in it.
- By weak reference, if the referenced object is garbage collected, the entry in the weak set or weak map is also removed, i.e., the reference in the weak map or weak set is not tracked by the garbage collector.
- Given that they store weak reference to objects, below are some differences to be noted,
	- `WeakMap` can take only Objects as Keys and `WeakSet` can only store Objects as values.
		- `WeakMap` does hold a strong reference to the values, when the Object in the key is garbage collected, the value is also marked eligible for garbage collection, given it is not strongly referenced else where.
	- Both `WeakMap` and `WeakSet` does not have a `size`/`length` property, as the values in them can be garbage collected at any time.
	- Both `WeakMap` and `WeakSet` are not iterable. To iterate through both, we need to use a combination of `WeakRef` and `FinalizationRegistry` 
		- For every entry pushed to  the `WeakSet` / `WeakMap`, we store a `WeakRef` of the object to a plain `Set`.
		- We also register each Object being pushed in to the `WeakSet` / `WeakMap` to a `FinalizationRegistry` with the corresponding `WeakRef` as `heldValue`.
		- Whenever the object is garbage collected, the callback passed to the `FinalizationRegistry` is invoked with the respective `WeakRef`, which we can also make sure to remove from the `Set` of `WeakRef`s 
```javascript
class IterableWeakSet {
  #refs = new Set(); // Stores WeakRefs so we can iterate
  #registry = new FinalizationRegistry((weakRef) => {
    // Runs automatically after the target object is garbage-collected
    this.#refs.delete(weakRef);
  });

  add(obj) {
    // Prevent duplicates if already present
    for (const ref of this.#refs) {
      if (ref.deref() === obj) return this;
    }

    const weakRef = new WeakRef(obj);
    this.#refs.add(weakRef);
    // Pass `weakRef` (not `obj`!) as the heldValue so `obj` stays collectible
    this.#registry.register(obj, weakRef, weakRef);
    return this;
  }

  *[Symbol.iterator]() {
    for (const ref of this.#refs) {
      const obj = ref.deref(); // Returns the object, or `undefined` if already collected
      if (obj !== undefined) {
        yield obj;
      }
    }
  }
}
