**Table params**

| Name                | Type    | Required | Description                                         |
|---------------------|---------|----------|-----------------------------------------------------|
| table               | Object  | yes      | Table object that defines its structure             |
| table.actions       | Object  | yes      | Actions object that defines table possible actions  |
| actions.columnTitle | string  | yes      | Column title                                        |
| actions.position    | string  | yes      | Defines where to show table actions (left or right) |
| actions.add         | boolean | yes      | Enable/disable add action                           |
| actions.edit        | boolean | yes      | Enable/disable edit action                          |
| table.columns       | Array   | yes      | Structure of the table columns                      |
| table.columns[KEY]  | string  | yes      | Key name of the field                               |

**Column params**

| Name                       | Type            | Required | Description                                                                                                                                            |
|----------------------------|-----------------|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| title                      | string          | yes      | Column title (it appears on top of the table)                                                                                                          |
| type                       | string          | yes      | Column type (boolean, number, string)                                                                                                                  |
| filter                     | Object | false  | no       | Column filter, if false no filter will be applied to the column. If not defined, base filter (text) will be applied                                    |
| filter.type                | string          | no       | Defines the filter type if it mustn't be text. Possibile values are **checkbox** for boolean values or **list** to create a filter with a select-input.|
| filter.config              | Object          | no       | Required only if filter.type = list                                                                                                                    |
| filter.config.selectText   | string          | no       | Select placeholder where no value is selected                                                                                                          |
| filter.config.dataEndpoint | string          | no       | Data endpoint (full url) to call to retrieve data to populate select options                                                                           |

**Api**

List component, will load data making a **GET** request to the defined api endpoint set in *api.name*.

If actions (add, edit, delete) are enabled, you have to define also the endpoint for **add** and **edit**.
You can set these endpoint under the **api** option. Like this:

```json
{
  "api": {
    "name": "users",
    "add": "users/create",
    "edit": "users/edit"
  }
}
```

In this case, the base url is **/users**. So the list will load data fetched from **GET /users**. 

If the **add** button is clicked, the component under **/users/create** will be rendered (obviously you have to define it somewhere in your [setup JSON](https://github.com/MrAPPs-RSM/ng-backend/wiki/Sidebar,-menu,-pages).

The same occurs when the **edit** button is clicked, loading the component under **/users/edit/:id**

The **delete** action will standardly make a **DELETE** request to an url like: **/users/:id** (REST)


Example

```json
{
   "path": "list",
   "type": "list",
   "params": {
      "menu": {
         "title": "Users list",
         "sidebar": true
      },
      "api": {
         "name": "users"
      },
      "table": {
         "actions": {
            "columnTitle": "Actions",
            "add": true,
            "edit": true,
            "delete": true,
            "position": "right"
         },
         "columns": {
            "active": {
               "title": "Active",
               "type": "boolean",
               "filter": {
                  "type": "checkbox"
               }
            },
            "age": {
               "title": "Age",
               "type": "number",
               "filter": false
            },
            "username": {
               "title": "Username",
               "type": "string"
            },
            "email": {
               "title": "E-mail",
               "type": "string"
            },
            "lastName": {
               "title": "Last Name",
               "type": "string",
               "filter": {
                  "type": "list",
                  "config": {
                     "selectText": "Select last name...",
                     "dataEndpoint": "http://beta.json-generator.com/api/json/get/4yhx6nC6z"
                  }
               }
            },
            "firstName": {
               "title": "First Name",
               "type": "string",
               "filter": {
                  "type": "list",
                  "config": {
                     "selectText": "Select...",
                     "dataEndpoint": "http://beta.json-generator.com/api/json/get/4JAQ2206z"
                  }
               }
            },
            "id": {
               "title": "ID",
               "type": "number"
            }
         }
      }
   }
}
```