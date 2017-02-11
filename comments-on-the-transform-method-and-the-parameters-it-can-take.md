#signature
`transformNode(nodeToTransform, pushTarget, isValue)

#nodeToTransform
this is the actual node we are running the transform on

#isVal
Sometimes, there is a difference between converting a node as a value vs. converting it as a statement; for example:
```js
[a, b] = 12

// transforms to
t = arrIter(12);
a = t.get();
b = t.get();
```

but

```js
([a, b] = 12) * 12

// transforms to
(t = arrIter(12), a = t.get(), b = t.get(), t.val) * 12
```

that is why some transformers take an `isVal` parameter -- to tell the transformer whether it should convert the node as a value (`isVal: true`) or as a statement (`isVal: false`)

#pushTarget
sometimes transforming a node results in more than a single node; furthermore, those nodes can actually require getting inserted somewhere before the original node. That is where a `pushTarget` comes in handy; example:
```js
...
// assuming we are inside a generator

// original node
a = (yield) * (yield)

// result:
yield; // <-- this,
t = sent; // <-- this,
yield; // <-- this,
a = t * sent // <-- and this
...
```

in the case above, the current active yield container is the push target (i.e., the resulting nodes are `push`ed to it.)