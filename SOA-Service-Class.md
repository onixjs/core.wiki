![alt text](https://raw.githubusercontent.com/onixjs/core/master/misc/onix-splash.png "OnixJS")

# Description

In this section you will learn how to create and configure a SOA Service Class.

A SOA Application Class is simply a container that will extend functionality from the core `Application`, in here you install modules that will be loaded within that application.

You won't be required to add any functionality or logic within this class, is more likely a configuration class where as stated before you will install modules.

# SOA Service Example

```js
import { Application, SOAService } from '@onixjs/core';
import { MainModule } from './modules/main.module';

@SOAService({
  modules: [MainModule]
})
export class MySOAService extends Application {}
```
