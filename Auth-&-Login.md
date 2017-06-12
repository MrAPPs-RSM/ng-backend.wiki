To define the login, you must add some configuration to your *app.config.ts* 

You can define two input fields (like username & password, or email & password ...). 
Fields can be defined in the same way as [form fields](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form)

Example of a basic username/password login configuration:

```typescript
auth: {
        config: {
            title: 'SM-Differenzia',
            api: 'persons/login'
        },
        fields: [
            {
                key: 'username',
                type: 'text',
                label: 'Username',
                placeholder: 'Username',
                validators: {
                    required: true
                }
            },
            {
                key: 'password',
                type: 'password',
                label: 'Password',
                placeholder: 'Password',
                validators: {
                    required: true,
                    minLength: 4
                }
            }
        ]
    }
```