**NOTE: this configuration must be automatically with a npm script sometime**

**Manual configuration**

The first step, is to define some configuration in the file *src/app.config.ts*, like the base API url, and the environment (dev, prod) of your application.

Example: 
```typescript
export let config = {
    env: 'dev',
    api: {
        dev: {
            baseUrl: 'http://beta.json-generator.com/api/json/get/'
        },
        prod: {
            baseUrl: 'api/backend/'
        }
    }
};
```
Then, you can start defining your api endpoints that the pages you will create later must call (based on your environment) 
They must be defined with the following structure:
 
```json
{
  "name": "endpoint"
}
```

Example:

```typescript
export let config = {
    env: 'dev',
    api: {
        dev: {
            baseUrl: 'http://beta.json-generator.com/api/json/get/',
            api: {
                setup: 'E1utOUgTG',
                users: '4yHf-YBTz',
            }
        },
        prod: {
            baseUrl: 'api/backend/',
            api: {
                setup: 'setup',
                users: 'users'
            }
        }
    }
};
```

The following step is login, [read docs here](https://github.com/MrAPPs-RSM/ng-backend/wiki/Auth-&-Login)



