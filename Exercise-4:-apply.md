## Apply the files

This exercise is similar to create files with the `tree.create()` command, only here we're reading from a directory and optionally applying `Rules` against the template.

1. Use the `url()` function to retrieve the source from the `'./files'` directory.

```ts
const _url = url('./files')
```

2. use the `apply()` function to apply rules (empty for now) and invoke it with the `context`

```ts
return apply(_url, [])(context)
```

3. Execute with the Sandbox

```bash
npm run test
```

You should have an `index.html` in the root of the `sandbox` folder.
