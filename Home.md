OnixJS - Documentation
================
![alt text](https://raw.githubusercontent.com/onixjs/core/master/misc/onix-splash.png "OnixJS")

> **Disclaimer**: This framework is in active development and won't be ready for production until we reach release candidate.
 - **Alpha release date**: Feb 2018
 - **Estimated date for beta release**: May 15 2018
 - **Estimated date for release candidate**: EO2Q/2018

# Installation

```sh
$ npm install --save @onixjs/core
```
> **HINT:** Only use this command when you want to update the core version within your project. Not recommended to start a project from scratch.

## OnixJS Starter
Wiring the framework might be unnecessarily difficult, in that spirit we have created some tools that will help you to easily start and build up a project.

The following starter provides you with the configurations to start coding right away.

**Download**: [OnixJS Starter](https://github.com/onixjs/starter)

After you clone the starter, you will simply be required to install the dependencies.

```sh
$ cd starter
$ npm install
```

Then you can start the server using:

```sh
$ npm start
```

You should be able to see something like:

```sh
Loading Onix Server Version:  1.0.0-alpha.23
Example Component is Alive
ONIXJS HOST LOADED: Listening on port 9000
LOADED
```

## Visual Studio Code Plugin

After your starter project is up and running, you are now able to create your own applications. Please consider using the visual studio code plugin that provides you with snippets to easily create your 
 - [SOA Services](https://github.com/onixjs/core/wiki/C.-SOA-Services).
 - [Modules](https://github.com/onixjs/core/wiki/D.-Modules).
 - [Datasources](https://github.com/onixjs/core/wiki/E.-Datasources).
 - [Models](https://github.com/onixjs/core/wiki/F.-Models).
 - [Service Providers](https://github.com/onixjs/core/wiki/G.-Services-(Providers)).
 - [Renderers](https://github.com/onixjs/core/wiki/H.-Renderers).
 - [Components](https://github.com/onixjs/core/wiki/I.-Components).
 - [ACL Groups](https://github.com/onixjs/core/wiki/J.-ACL-Groups).
 - [ACL Rules](https://github.com/onixjs/core/wiki/K.-ACL-Rules).

> Install the `onixjs-snippets` plugin from your VCode or the [Marketplace](https://marketplace.visualstudio.com/items?itemName=rvargas26.onixjs-snippets#overview)

## Examples
Alternatively, you might want to run any of our provided [examples](https://github.com/onixjs/examples) currently implementing the following frameworks:

### Server
- [OnixJS Server](https://github.com/onixjs/examples/tree/master/onixjs-server)

### Web
- [Angular](https://github.com/onixjs/examples/tree/master/onixjs-ng)
- [React](https://github.com/onixjs/examples/tree/master/onixjs-react)
- [VueJS](https://github.com/onixjs/examples/tree/master/onixjs-vue)
- [StencilJS](https://github.com/onixjs/examples/tree/master/onixjs-stencil)

### Desktop
- [Electron](https://github.com/onixjs/examples/tree/master/onixjs-electron)

### Mobile
- [NativeScript](https://github.com/onixjs/examples/tree/master/onixjs-nativescript)
- [ReactNative](https://github.com/onixjs/examples/tree/master/onixjs-reactnative)

> **HINT:** You might want to have some fun by running more than 1 front-end framework at the same time and see real-time communication betweeen those frameworks. (Magic!!!)


[TypeScript]: https://www.typescriptlang.org/
[Service Host]: http://arnon.me/soa-patterns/service-host/
