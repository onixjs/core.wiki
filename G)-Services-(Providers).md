![alt text](https://raw.githubusercontent.com/onixjs/core/master/misc/onix-splash.png "OnixJS")

# Description
In this section, you will learn how to create and configure an OnixJS Service Providers.

Consider that a SOA Service and a Service Provider are different artifacts, where the first one considers an entire application that runs in their own process, while an Injectable Service Provider is a class that provides certain functionality expected to be shared and injected across a module context.

# Service Provider Example

```js
import { Inject, Service } from '@onixjs/core';
import { Model } from 'mongoose';
import { MyModel } from './my.model';

@Service()
export class SubscriptionService {

  @Inject.Model(MyModel) private model: Model<any>;

  async create(todo: MyModel): Promise<SubscriptionModel> {
    return this.model.create(todo);
  }

  async find(): Promise<MyModel[]> {
    return this.model.find();
  }

  async remove(todo: SubscriptionModel): Promise<SubscriptionModel> {
    return this.model.remove(todo);
  }
}
```

The example above explains basically 3 things:

- An injectable service provider requires being decorated using the `@Service` decorator.
- Any injectable artifact can be injected within a service provider.
- An injectable service provider should be created in order to re-use certain code.

> **HINT:** Injectable artifacts can be either Models, Services, Renderers or System Notifier.