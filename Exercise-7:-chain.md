## Checkout branch

Checkout the `chain` branch:

```bash
git checkout chain
```

## Chain multiple rules into a single rule.

In the src/schematic-starter/index.ts file:

1. In the main function, return the `chain` method and include the `addFiles` `Rule` function. Invoke with the tree and context to return a `Tree`.

```ts
return chain([addFiles(_options)])(tree, _context);
```

## Refactor return type to use `mergeWith`

In the `addFiles` helper function:

1. Use `mergeWith` to return the source files and accompanying `Rule`'s. With `mergeWith`, you can merge an input tree with the source passed in returning a `Rule`

```ts
const templateSource = apply(url("./files"), [
  template({
    ...strings,
    ..._options
  }),
  move(path)
]);

return mergeWith(templateSource);
```