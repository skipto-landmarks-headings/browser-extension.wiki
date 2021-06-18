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

In such cases, the request will be only for new messages, referenced by `message key`, which need translation. In the `messages.json` files, the message keys are the values that precede the object with a property named `message`.

For example, in the following excerpt, the `landmarksLabel` message key refers to the `message` with the value of `Landmarks`.
```
"landmarksLabel": {
  "message": "Landmarks"
}
```
## Messages with placeholders

A message value that needs to be translated may include 'placeholders', which are strings enclosed within dollar sign symbols ('$'). Please translate all of the text in the phrase, including punctuation, but without modifying the placeholders, as they will be replaced with content from the web page.

### Example: `headingLevel`
```
  "headingLevel": {
    "message": "$TEXT$, heading level $LEVEL$",
    "description": "aria-label attribute value for heading menu item with added heading level info",
    "placeholders": {
      "TEXT": {
        "content": "$1",
        "example": "Top headlines"
      },
      "LEVEL": {
        "content": "$2",
        "example": "2"
      }
    }
  }
```
In this example, the `headingLevel` message value includes the placeholders `$TEXT$` and `$LEVEL$`.

When placeholders are present, it is important to understand the purpose of the message, as indicated by the `description` field, as well as what a fully rendered message will look like.

This message is used as the value of the `aria-label` attribute, which is placed on each heading menu item, and includes heading level information.

Its construction begins with the heading `$TEXT$` content, followed by a `comma` character (necessary for the screen reader voice to pause briefly after the text content), the phrase `heading level`, and finally a numeric value representing the `$LEVEL$`.

Using the `example` fields above, the aria-label value would be rendered as: `"Top headlines, heading level 2"`.

Extrapolating from this example, one can see that the aria-label for each heading menu item will be rendered dynamically, based on its text content, the translation you provide for ', heading level' (note punctuation and any necessary space characters before or after), and its numeric heading level value.