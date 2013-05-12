### Teaching $translateProvider more languages

To have multiple languages in your app, you first have to teach <code>$translateProvider</code>
that there can be multiple languages. To do that, you have to register translation
tables by language key. Simply register your translation table, but pass a language
key as first parameter, where as the translation table is passed as second parameter.

Here is an example:

````
angular.module('myApp', ['ngTranslate'], ['$translateProvider', function ($translateProvider) {
  // register german translation table
  $translateProvider.translations('de_DE', {
    'GREETING': 'Hallo Welt!'
  });
  // register english translation table
  $translateProvider.translations('en_EN', {
    'GREETING': 'Hello World!'
  });
}]);
````

Since you've now registered more then one translation table, <code>ngTranslate</code>
has to know which one to use. This is where <code>preferredLanguage(langKey)</code> comes in.

````
angular.module('myApp', ['ngTranslate'], ['$translateProvider', function ($translateProvider) {
  // register german translation table
  $translateProvider.translations('de_DE', {
    'GREETING': 'Hallo Welt!'
  });
  // register english translation table
  $translateProvider.translations('en_EN', {
    'GREETING': 'Hello World!'
  });
  // which language to use?
  $translateProvider.preferredLanguage('de_DE');
}]);
````

To switch the language at runtime, <code>$translate</code> service has a method
<code>uses()</code> to set the language. So, saying we have a <code>ng-click</code>
event, which calls a function on our current scope, it could look like this:

````
angular.module('myApp').controller('Ctrl', ['$translate', '$scope', function ($translate, $scope) {

  $scope.toggleLanguage = function () {
    $translate.uses(($translate.uses() === 'en_EN') ? 'de_DE' : 'en_EN');
  };

}]);
````
**[&rarr; View Plunker](http://plnkr.co/edit/MQtVIH)**
### Let your app remember the language

You maybe want your app to remember the choosed language over cross http requests.
Therefore <code>$translateProvider</code> provides a method <code>rememberLanguage(boolVal)</code>.
Just set it to <code>true</code> or <code>false</code> in <code>config()</code> phrase
to use a provided cookie store.