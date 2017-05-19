# Contents
1. [Tell me, in a few words, what is Nexus Rest Client?](#tell-me-in-a-few-words-what-is-nexus-rest-client)
1. [How do you integrate with Sonatype Nexus](#how-do-you-integrate-with-sonatype-nexus)
1. [Why the heck did you created this library?](#why-the-heck-did-you-created-this-library)
1. [Why would I need it?](#why-would-i-need-it)
1. [And what this library can do for me?](#and-what-this-library-can-do-for-me)
1. [What did you used to create this library?](#what-did-you-used-to-create-this-library)
1. [I had an idea and I wanna help you. So...](#i-had-an-idea-and-i-wanna-help-you-so)
1. [I found a bug. So...](#i-found-a-bug-so)
1. [I don't like your library. Do you recommend me another one?](#i-dont-like-your-library-do-you-recommend-me-another-one)

## Tell me, in a few words, what is Nexus Rest Client?
It's a simple Java library that integrates with [Sonatype Nexus Repository Manager 2.x](http://books.sonatype.com/nexus-book/reference/index.html).

## How do you integrate with Sonatype Nexus?
Through his native and default REST API: [Nexus Core API (Restlet 1.x Plugin)](https://repository.sonatype.org/nexus-restlet1x-plugin/default/docs/index.html).

## Why the heck did you created this library?
Because here at [Oobj](http://oobj.com.br) we had to integrate our main product with our own Sonatype Nexus server installation to browse some artifacts details (versions available, the latest release etc)

## Why would I need it?
If you are developing a software that must integrate with [Sonatype Nexus Repository Manager 2.x](http://books.sonatype.com/nexus-book/reference/index.html), then this library probably can help you.

## And what this library can do for me?
It can do a lot of things, including show an artifact meta-data, details, get the artifact itself (the binary content) and so on.

For more information about the features, please see [Features]() and [How use it]() Wiki pages.

## What did you used to create this library?
Please, see [Dependencies and Limitations](/oobj/nexus-rest-client/wiki/Dependencies-And-Limitations) Wiki page.

## I had an idea and I wanna help you. So...
Please, see [Contributing](/oobj/nexus-rest-client/wiki/Contributing) Wiki page.

## I found a bug. So...
First of all, we are glad to know you are using it.

Please take a look up if the same problem was already related by someone else in the [Github issues page](https://github.com/oobj/nexus-rest-client/issues).

Feel free to open a new issue or comment an existing one.

## I don't like your library. Do you recommend me another one?
Oh, sure. If you really don't like it, [please tell us why](https://github.com/oobj/nexus-rest-client/issues/new).

Anyway, we prepared a list of [Alternatives](/oobj/nexus-rest-client/wiki/Alternatives).