**NOTE: this configuration must be automatically with a npm script sometime**

**Manual configuration**

First, you have to create a file called *app.env.ts*, and put it in src/app.env.ts and define things like the base API url, and the environment (dev, prod) of your application.

**Note**: the *baseFilesUrl* it's necessary only if somewhere in your backend you will need to upload files to the server. It must be an endpoint where to see static files (like images, pdf ...)

Example: 
```typescript
export let env = {
    env: 'dev',
    api: {
        dev: {
            baseFilesUrl: 'http://0.0.0.0:5555/files/output/',
            baseUrl: 'http://0.0.0.0:5555/api/'
        },
        prod: {
            baseFilesUrl: 'http://api-differenzia.mr-apps.com/files/output/',
            baseUrl: 'http://api-differenzia.mr-apps.com/api/'
        }
    }
};

```

The following step is login, [read docs here](https://github.com/MrAPPs-RSM/ng-backend/wiki/Auth-&-Login)



