## Create a new schematics project using the CLI
The Schematics CLI uses the following command pattern for executing schematics: 

`schematics <directory>:<schematic> [options]`

```bash
schematics blank --name=hello-world
```

## Create hello-world file

Open index.ts and use the Tree.create() method to create a new hello-world.html file with the contents “Hello World!”.

```bash
cd hello-world
```

``bash
cd src/schematic-starter/index.ts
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