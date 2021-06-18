## messages.json

The translations that you provide will be stored in a JSON file named `messages.json`. These are located within the `_locales` folder in the [SkipTo extension repository](https://github.com/skipto/extension).

Within the `_locales` folder are sub-folders with names corresponding to [ISO 639-1 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes). Each `messages.json` file resides in its corresponding folder.

### List of messages.json files

* [`en` - English](https://github.com/skipto/extension/blob/master/_locales/en/messages.json)
* [`es` - Spanish](https://github.com/skipto/extension/blob/master/_locales/es/messages.json)
* [`ko` - Korean](https://github.com/skipto/extension/blob/master/_locales/ko/messages.json)

Going forward, only the English version of `messages.json` will include the `description` fields for messages. To review your translations, you may need to refer to the English version to obtain this additional information.

## Translation updates

You may be asked to provide additional translations, especially in this early phase as development is ongoing and minor feature changes may occur.

In such cases, the request will be for only the new messages, referenced by `Message Key`, which need translation. In the `message.json` files, the message keys are the values that precede the object with a property named `message`.

For example, in the following excerpt, the `landmarksLabel` message key refers to the `message` with the value of `Landmarks`.
```
"landmarksLabel": {
  "message": "Landmarks"
}
```
