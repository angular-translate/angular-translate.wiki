### From 0.6.0 to 0.7.0

#### [deprecated] $translateProvider#rememberLanguage()
`rememberLanguage()` is no longer supported. Please make sure to use the new storage interfaces:

* `useLocalStorage()`
* `useCookieStorage()`
* `useStorage()`

They'll take care of the rest. [[More information|Multi-Language#let-your-app-remember-the-language]]