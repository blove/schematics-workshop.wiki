## Create prompt in collection.json

1. Open the collection.json file.
2. Add a new `properties` top-level property.
3. Within that, define a `name` property.
4. Set the `type` property value to `string`.
5. Provide a `description` property and value.
6. Provide the prompt text via the `x-prompt` property.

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