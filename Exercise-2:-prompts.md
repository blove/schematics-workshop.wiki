## Create a prompt in collection.json

1. Open the schema.json file.
2. Add a new `properties` top-level property.
3. Within that, define a `name` property.
4. Set the `type` property value to `string`.
5. Provide a `description` property and value.
6. Provide the prompt text via the `x-prompt` property.

Here is an example of a string prompt:

```json
{
  "properties": {
    "name": {
      "type": "string",
      "description": "The name of the person to 👋 to.",
      "x-prompt": "What is the name of the person you want to say hi to?"
    }
  }
}
```

Next, add an `enum` prompt such as the one below

```json
{
  "properties": {
    "fileExtension": {
      "enum": ["ts", "html", "css", "spec.ts"],
      "description": "The file extension type",
      "default": "ts",
      "x-prompt": "Select a file type extension"
    }
  }
}
```

## Connect the Schematic Schema

In order utilize prompts, you need tell the CLI which schema to use.

1. Open the src/collection.json file and under the `factory` entries add a `schema` property that points the the schema files you just edited. 

```json
"factory": "./schematic-starter/index#schematicStarter",
"schema": "./schematic-starter/schema.json"
```

## Define an Interface

1. Open the index.ts file and define a new `HelloWorldOptions` interface.
1. The interface should have `name` and `fileExtension` members that are `string` and an `Array` of values type respectively.
1. Modify the argument to the `helloWorld` function to specify the type for the `_options` argument.

## Modify the tree.create method
1. Read the prompt value from the `_options` and interpolate the values in the file name and content arguments to `tree.create()`

```ts
tree.create(`${_options.name}.${options.fileExtension}`, `<p>Hi, ${_options.name}!`)
```

## Build the project

```bash
npm build
```

## Execute the hello-world schematic using the CLI

```bash
schematics .:hello-world --dry-run=false
```