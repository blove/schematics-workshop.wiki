## Checkout branch

Checkout the `strings` branch:

```bash
git checkout strings
```

## Add a prompt for the browserType

```json
"browserType": {
  "enum": ["netscape", "internetExplorer"],
  "description": "Supported browser",
  "default": "netscape",
  "x-prompt": "Select the supported browser"
}
```

## Add a check for a missing `name` property

1. in the src/schematic-starter/index.ts file, add a `name` guard and throw a `SchematicsException` if not found.

```ts
if (!_options.name) {
  throw new SchematicsException('Entity name is required');
}
```

## Add a debug statement 

```ts
context.logger.debug(`adding files to ${path} dir`);
```

## Override the `browserType` property

Use the helper method provided to turn the prompt selection into a base64 string;

```ts
_options.browserType = getBase64Image(_options.browserType);
```

## Apply template and move rules to the source files

```ts
return apply(url('./files'), [
  template({
    ...strings,
    ..._options,
  }),
  move(path),
])(context);
```

## String interpolation

1. In the `src/schematic-starter/files/__name@dasherize__.component.html` file, interpolate the `browserType` value.

```ts
<img width="300" alt="browser type" src="<%= browserType %>">
```

2. In the `src/schematic-starter/files/__name@dasherize__.component.ts` file, interpolate the `selector`, `name` and `style` properties using the `dasherize` `classify` methods where appropriate.

```ts
selector: '<%= selector %>',
```

```ts
templateUrl: './<%= dasherize(name) %>.component.html',
styleUrls: ['./<%= dasherize(name) %>.component.<%= style %>']
````

```ts
export class <%= classify(name) %>Component implements OnInit {
```

## Execute with the Sandbox

```bash
npm run test
```