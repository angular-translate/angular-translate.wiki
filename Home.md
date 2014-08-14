### 2.0.0 UPGRADE NOTIFICATION
## PLEASE NOTE SOME BREAKING CHANGES BEFORE UPGRADING OR SENDING ISSUES (see below) https://plus.google.com/+PascalPrecht/posts/UCKLrorMymq 

## ATTENTION: This Wiki is out of date! Please read the online docs (http://angular-translate.github.io/)!
## We won't fix any issues on this wiki nor for angular-translate 1.x ##
***
Hey folks!

We finally made it: angular-translate 2.0 is out now and ready to use!

It comes with plenty bug fixes, new features and also breaking changes.
Here's what you get from the new release:

## Features

- *Fallback Languages*
The Fallback language mechanism has been rewritten from the ground up!
You can now also change fallback languages at runtime or even change an
entire fallback stack.

Docs: http://angular-translate.github.io/docs/#/guide/08_fallback-languages

- *Directive compilation*
You asked for it, you get it! `translate` directive now also supports directive
compilation. Which means, if you have translations that contain directives,
they get compiled too! Read the docs to find out how to do it.

Docs: http://angular-translate.github.io/docs/#/guide/05_using-translate-directive#using-translate-directive_post-compiling

- *translateCloak directive*
Tired of using workarounds to avoid flickers on initial page load when using
asynchronous loaders? In 2.0 we introduce `translate-cloak` directive.
Simply apply it to the html body tag and you can control your app with an
`translate-cloak` class, that could for example hide everything, until all
needed data is loaded. We also provide a method on the `$translateProvider`
to change the class name.

Docs: 
- http://angular-translate.github.io/docs/#/api/pascalprecht.translate.$translateProvider#methods_cloakclassname
- http://angular-translate.github.io/docs/#/api/pascalprecht.translate.directive:translateCloak

- *Determine preferred language*
People asked for it at meetups. angular-translate should be able to determine the
preferred language by itself, using browser properties. We did it.

Docs: http://angular-translate.github.io/docs/#/guide/07_multi-language#multi-language_determining-preferred-language-automatically

- *Language negotiation*
Useful in combination with determining preferred language.

Docs: http://angular-translate.github.io/docs/#/guide/09_language-negotiation

- *Custom translate-value attributes*
You are now able to be a bit more declarative with the all new translate-value-* attributes!

Docs: http://angular-translate.github.io/docs/#/guide/06_variable-replacement#variable-replacement_custom-translate-value-attributes

- *Value sanitization and escaping of variable content*
We implemented a new security mechanism to get around escaped HTML etc..

Docs: http://angular-translate.github.io/docs/#/guide/19_security

- *Tools*
We are also working on tools around angular-translate! Checkout our new `Tools` chapter
to find out what's going on there!

Docs: http://angular-translate.github.io/docs/#/guide/20_tools

## Breaking Changes

- *Anonymous translation tables are no longer supported!*
You now have to always register translation table with a language key.

Docs: http://angular-translate.github.io/docs/#/guide/02_getting-started#getting-started_aaaand-action

- **$translate.uses() -> $translate.use()**
In terms of consistency we decided to rename the `.uses()` method to `.use()`

-**$translate() is now async!**
It is promise based, so you can't use synchronous anymore.
Docs: http://angular-translate.github.io/docs/#/guide/03_using-translate-service

- *Events are now only emitted on $rootScope*
All angular-translate events are now emitted on $rootScope level, which means you can't
simply listen with `$scope.$on()` anymore. You have to you `$rootScope` for that now"
`$rootScope.$on()`. This is to have a better performance when broadcasting events.

Docs: http://angular-translate.github.io/docs/#/guide/03_using-translate-service#using-$translate-service_things-to-keep-in-mind



## Other things to mention
The entire angular-translate project is now an organization on github, which means
all repositories have been moved there. (https://github.com/angular-translate)

angular-translate is no longer licensed under WTFPL license. It is now licensed under
MIT.


# Thanks to everyone who helped out!
I like to thank everybody who helped out to get this version done! We want to introduce
a shorter release cycle from now on, to make it easier to release new features.

All this would not have been possible without the super-awesome angular-translate Team!
So big credits go to:

- Daniela Valero (https://github.com/DanielaValero)
She developed the great grunt-po2json-angular-translate plugin and made an awesome job
while working on our new blog!

- Thorsten Spaeth (https://github.com/tspaeth)
He rocked the all new fallback language mechanism, kudos to him if you like it!

- Max Prychynenko (https://github.com/DWand)
Max is always open for new ideas! He translates the docs to russian and ukrainian and also
works on screencasts!

- Jan Philipp (https://github.com/knalli)
Hug him, if you like the new directive compilation in angular-translate! He's always pushing
things forward and comes with new perspectives when it comes to finding solutions for
problems!

- Benjamin Longearet (https://github.com/firehist)
If you know the grunt-angular-translate plugin, you should know him too! Ping him if you have
any questions about that great plugin. He's also very open for feature requests!


*Thank you.*﻿