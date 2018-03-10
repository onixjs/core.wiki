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

That is why we bring the `OnixJS Application` concept up because, in order to have a correctly structured Micro-Service, we need to add more concepts that will allow building our relatively small applications like rock-stars.

# Installation

In order to start building a back-end system with OnixJS, the very first thing we have to do is to create a project directory, initialize a new NPM module and install the `@onixjs/core` package.

```sh
$ mkdir myproject && cd myproject
$ npm init
$ npm install --save @onixjs/core
```

# Project Setup
Cool! its time to set up your first `OnixJS Context Environment`.

> HINT: OnixJS Context refers to a set of OnixJS Applications running under the same [Service Host].

```sh
$ mkdir myproject && cd myproject
$ npm init
$ npm install --save @onixjs/core
$ npm install --save-dev typescript @types/node
```

[Service Host]: http://arnon.me/soa-patterns/service-host/

