To start generating the admin panel, you must create an endpoint called **setup** (example: *www.webservice.com/api/setup*).
It will be the first api call that the app will do.
Here are the possible options

**Options**

| Name                 | Type    | Required | Description                                                                                                                                                                       |
|----------------------|---------|----------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| path                 | string  | yes      | Url path that page must match (i.e. dashboard => www.mywebsite.com/dashboard)                                                                                                     |
| type                 | string  | yes      | Defines which type of component the page must load ([**dashboard**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Dashboard), [**list**](https://github.com/MrAPPs-RSM/ng-backend/wiki/List) or [**form**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form)). It's also possibile to define a **group** type to create multi-level menu in the sidebar |
| params               | Object  | yes      | Component params                                                                                                                                                                  |
| params.menu          | Object  | yes      | Options related with the menu                                                                                                                                                     |
| params.menu.title    | string  | yes      | Title that will be displayed in the sidebar menu and as page title                                                                                                                |
| params.menu.icon     | string  | no       | Icon that will be displayed in the sidebar menu. (All icons available [here](http://ionicons.com/) or [here](http://fontawesome.io/icons/))                                                                              |
| params.menu.sidebar  | boolean | yes      | Show/hide page in the sidebar menu                                                                                                                                                |
| params.menu.selected | boolean | no       | Defines if the page must be selected when page loads                                                                                                                              |
| params.menu.expanded | boolean | no       | Only if type = **group**, defines if the sub-menu of the group must be expanded when page loads                                                                                   |
| params.menu.order    | number  | no       | Defines the order in which menu items will be displayed                                                                                                                           |
| params.menu.breadcrumbLevel | number | yes | Defines the elements order in the breadcrumb | 
| params.messages      | Object | no | Defines labels, modals and toasts texts (more info in Form, Dashboard and List) | 
| api                  | Object  | yes      | Object that defines api parameters for the component                                                                                                                              |
| api.endpoint          | string  | yes      | Endpoint                                                                                                                                                                                             |
| api.fixedQueryParam  | string  | no       | Available only for type list, to define a fixed filter to apply to the GET request of elements that will populate the list
| api.filter           | string  | no       | Available only for type form in edit mode and **Loopback** web service, useful to define a filter that loopback will apply to the query for retrieving data from the defined endpoint

Example:

```json
[
  {
    "path": "pages",
    "children": [
      {
        "path": "dashboard",
        "type": "dashboard",
        "params": {
          "menu": {
            "title": "Dashboard",
            "icon": "ion-android-home",
            "sidebar": true,
            "selected": false,
            "expanded": false,
            "order": 0
          }
        }
      },
      {
        "path": "users",
        "type": "group",
        "params": {
          "menu": {
            "title": "Users",
            "icon": "ion-person",
            "sidebar": true,
            "selected": false,
            "expanded": true,
            "order": 100
          }
        },
        "children": [
          {
            "path": "list",
            "type": "list",
            "params": {
              "menu": {
                "title": "Users list",
                "sidebar": true
              },
              "api": {
                "endpoint": "users"
              }
            }
          },
          {
            "path": "create",
            "type": "form",
            "params": {
              "menu": {
                "title": "Create user",
                "sidebar": true
              },
              "api": {
                "endpoint": "users"
              }
            }
          },
          {
            "path": "edit",
            "type": "form",
            "params": {
              "menu": {
                "title": "Edit user",
                "sidebar": false
              },
              "api": {
                "endpoint": "users",
                "filter": "{\"include\": \"message\"}"
              }
            }
          }
        ]
      }
    ]
  }
]
```
