OnixJS - Documentation
================
![alt text](https://raw.githubusercontent.com/onixjs/core/master/misc/onix-splash.png "OnixJS")

Welcome to the OnixJS Documentation!

In here you will be able to learn how to install and create an entire project using OnixJS as your Node.JS Platform Choice, from server applications / micro-services to client applications.

# Overview

OnixJS is the brand new Node.JS Real-Time Framework, built from scratch to address goals like High-Availability, High-Performance, Security, Flexibility, and Stability.

# OnixJS Applications / MicroServices

The OnixJS Platform will allow you to create small back-end micro-services called `Onix Applications`.

Each of these Applications will run in their own system process, independent from any other app. Therefore if there is any crash on any of your applications, the rest of them will continue running while the OnixJS manager restarts the crashed application again.

A complete system is composed of multiple OnixJS Applications, each of these applications must be loosely coupled to others, it must not depend on other applications to start up its own process, and even-though these micro-services are able to freely communicate, their inter-dependency should be subtle.

That is why we bring the `OnixJS Application` concept up, in order to have a correctly structured Micro-Service, we need to add more concepts that will allow building our relatively small applications like rock-stars.

# Installation

In order to start building a back-end system with OnixJS, the very first thing we have to do is to create a project directory, initialize a new NPM module and install the `@onixjs/core` package.

```sh
$ mkdir myproject && cd myproject
$ npm init
$ npm install --save @onixjs/core
```

# Project Setup
**Cool!** it is time to set up your first `OnixJS Context Environment`, since this is a **FrameWork** built in [TypeScript], you will require to install the following development dependencies.

```sh
$ cd myproject
$ npm install --save-dev typescript @types/node
```

Now simply create a `src` directory where your [TypeScript] files will be located:

```sh
$ cd myproject
$ mkdir src
```

> **HINT**: OnixJS Context refers to a set of OnixJS Applications running under the same [Service Host].

### Create onix.config.json
Create a configuration file that will be used to register `OnixJS Applications` within a `OnixJS Context`.


`myproject/onix.config.json`
```json
{
    "apps": [
    ]
}
``` 

The configuration is very self-descriptive, but now that you know that services (in this case applications) will run independently, the `OnixJS` [Service Host] requires a specific configuration that initializes your application.

**Example**:

`**Register:** "FirstApp@first.app"`

- **FirstApp**: The name of the class that the [Service Host] will initialize.
- **first.app**: Directory naming convention, each app directory should end with `.app` and contain a `index.ts` file.

Since each `OnixJS Application` will run in their own process, `OnixJS` will actually require knowing the physical location to create a new child process and execute the application from the given configuration.

> **HINT**: You can register the number of OnixJS Applications you require.

### Create Boot File

OnixJS makes really easy to boot your Applications. Within your `src` directory, create a `index.ts` file with the following code:

`myproject/src/index.ts`
```js
const config = require('../onix.config.json');
import { HostBoot } from '@onixjs/core';
// Create a new HostBoot instance for our OnixJS Config
const boot: HostBoot = new HostBoot(config);
// Run our OnixJS Context
boot.run();
````

This will initialize your `OnixJS Context` and your `OnixJS Applications`.

> **HINT**: The OnixJS [Service Host] will expose a **OnixJS Context Schema** that you can explore in [http://127.0.0.1:3000](http://127.0.0.1:3000) and will later be used by the **OnixJS Client SDK**.

### Configure Compiler

Another basic configuration we require to make in order to have our project up and running is to create a `tsconfig.json` file with the following contents:

`myproject/tsconfig.json`
```json
{
  "compilerOptions": {
    "emitDecoratorMetadata": true,
    "experimentalDecorators": true,
    "noImplicitAny": false,
    "strictNullChecks": true,
    "noUnusedLocals": true,
    "lib": [
      "es2017",
      "dom"
    ],
    "module": "commonjs",
    "moduleResolution": "node",
    "target": "es2017",
    "outDir": "dist",
    "sourceMap": true,
    "declaration": true
  },
  "include": [
    "src"
  ],
  "exclude": [
    "node_modules"
  ]
}
```
### Configure Excecution Script

Open your `package.json` file and configure the main file and then create the start script:

```json
{
  "name": "myprojects",
  "main": "dist/index.js",
  "scripts": {
    "start": "tsc && node dist/index.js"
  }
}
```

### Test Project is Alive
**Congratulations** this is exciting, your very first `OnixJS Project`.

```sh
$ cd myproject
$ npm run start
```

Ok, though we have our project up and running, for now we will get a message like the following:

```txt
/myproject/node_modules/@onixjs/core/dist/src/core/host.boot.js:48
            throw new Error('OnixJS: No apps to be loaded');
            ^

Error: OnixJS: No apps to be loaded
    at new HostBoot (myproject/node_modules/@onixjs/core/dist/src/core/host.boot.js:48:19)

```

Which basically is perfectly fine because it means our project is alive, but now we need to start creating our `OnixJS Applications`.

[TypeScript]: https://www.typescriptlang.org/
[Service Host]: http://arnon.me/soa-patterns/service-host/

