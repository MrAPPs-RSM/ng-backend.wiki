## Auth & Login 

To define the login, you must provide the config in the *auth* key of the *app.config.ts* 

You can define two input fields (like username & password, or email & password ...). 
Fields can be defined in the same way as form fields [**TODO add link**]

It's also possible to define some config, like setting a title for the login modal.

Example of a basic username/password login configuration:

```json
{
  "auth": {
    "config": {
      "title": "Ng2Backend"
    },
    "fields": [
      {
        "key": "username",
        "type": "text",
        "label": "Username",
        "placeholder": "Username",
        "validators": {
          "required": true
        }
      },
      {
        "key": "password",
        "type": "password",
        "label": "Password",
        "placeholder": "Password",
        "validators": {
          "required": true,
          "minLength": 4
        }
      }
    ]
  }
}
```