## Create prompt in collection.json

1. Open the collection.json file.
2. Add a new `properties` top-level property.
3. Within that, define a `name` property.
4. Set the `type` property value to `string`.
5. Provide a `description` property and value.
6. Provide the prompt text via the `x-prompt` property.

Here is an example of a string prompt:

```typescript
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

## Define an Interface

1. Open the index.ts file and define a new `HelloWorldOptions` interface.
2. The interface should have a single `name` member that is a `string` type.
3. Modify the argument to the `helloWorld` function to specify the type for the `_options` argument.

## Include the name in the file

In the index.ts file modify `tree.create()` to include the name:

```typescript
tree.create('hello-world.html', `<p>Hi, ${_options.name}!`)
```

## Build the project

```bash
npm build
```
or
```bash
yarn build
```

## Execute the hello-world schematic using the CLI

```bash
schematics .:hello-world --dry-run=false
```