## Checkout branch

Checkout the `move` branch:

```bash
git checkout move
```

## Add a prompt for the component name

1. In the src/schematic-starter/schema.json file add a prompt for `name`

```json
"properties": {
  "name": {
    "type": "string",
    "description": "Name of the componet",
    "default": "ng-conf",
    "x-prompt": "Enter the name of the component"
  }
}
```

## Wire up the schema to the schematics CLI

1. In the src/collection.json file, add the `schema` property to each `schematics` entry under the `factory` property.

```json
"factory": "./schematic-starter/index#schematicStarter",
"schema": "./schematic-starter/schema.json"
```

## Add the template method for interpolation

1. In src/schematic-starter/index.ts, use the `template()` function and provide the `strings` and `_options` members

```ts
const rules: Rule[] = [template({ ...strings, ..._options })];
```
2. Add a second Rule that tells the schematic where to place the file

```ts
const rules: Rule[] = [template({ ...strings, ..._options }), move('src/app/components')];
```

## Add the files to the files directory

1. src/schematic-starter/files directory, add the following files

```
__name@dasherize__.component.ts
__name@dasherize__.component.css
__name@dasherize__.component.html
```

## Execute with the Sandbox

```bash
npm run test
```

You should have 3 files added to the sandbox with the filename you provided to the CLI prompt in sandbox/src/app/components.

