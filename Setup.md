**NOTE: this configuration must be automatically with a npm script sometime**

**Manual configuration**

The first step, is to define some configuration in the file *src/app.config.ts*, like the base API url, and the environment (dev, prod) of your application.

**Note**: the *baseFilesUrl* it's necessary only if somewhere in your backend you will need to upload files to the server. It must be an endpoint where to see static files (like images, pdf ...)

Example: 
```typescript
export let config = {
    env: 'dev',
    api: {
        dev: {
            baseFilesUrl: 'http://192.168.10.142:5555/files/output/',
            baseUrl: 'http://192.168.10.142:5555/api/'
        },
        prod: {
            baseFilesUrl: 'http://www.webservice.com/files/',
            baseUrl: 'http://www.webservice.com/api/'
        }
    }
};
```

The following step is login, [read docs here](https://github.com/MrAPPs-RSM/ng-backend/wiki/Auth-&-Login)



