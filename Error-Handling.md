### Defining custom handler for missing translations

Since `0.7.0` `ngTranslate` provides a method to define a custom handler which gets executed if a translation is missing.

```js
$translateProvider.missingTranslationHandler(function (translationId) {
// do something with translationId
});
```

When not registering a handler, `ngTranslate` uses `$log` service to log a warning message in the console.

**[&rarr; View Plunker](http://plnkr.co/edit/TelWah)**