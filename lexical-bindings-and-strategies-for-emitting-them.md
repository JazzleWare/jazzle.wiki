(This is mostly a note to myself)

during the emit phase, lexical bindings are treated, based on their declaration site and their reference sites, as either a "s-type lexical" (s for simple), or "v-type lexical" (v for the representing object's entry of the same name, which in turn stands for value).

a lexical is v-type if:
  * it has been declared inside a loop, and
  * it has been indirectly referenced

a lexical is s-type if it is not v-type.

Example:
```js
while (false) {
  if (false) {
    let a; // s-type -- it is in a loop, but it has not been indirectly referenced
    (function() { return 12; });
  }
}
```

but

```js
while (false) {
  if (false) {
    let a; // v-type -- it is in a loop, and indirectly referenced
    (function() { return a; });
  }
}
```