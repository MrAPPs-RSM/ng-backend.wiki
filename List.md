**Table params**

| Name                     | Type    | Required | Description                                         |
|--------------------------|---------|----------|-----------------------------------------------------|
| table                    | Object  | yes      | Table object that defines its structure             |
| table.messages           | Object  | no       | Messages that will replace default text for modals, toasts, buttons etc...  |
| table.enableDrag         | boolean | no       | Define if drag&drop sorting must be enabled         |
| table.paginationPosition | string  | no       | Pagination position ('top', 'bottom', 'top&bottom') |
| table.actions            | Object  | yes      | Actions object that defines table possible actions  |
| actions.columnTitle      | string  | yes      | Column title                                        |
| actions.position         | string  | yes      | Defines where to show table actions (left or right) |
| actions.add              | Object  | yes      | Object for add config                               |
| actions.add.enable       | boolean | yes      | Enable/disable add action                           |
| actions.add.path         | string  | yes      | Path to add component                               |
| actions.edit             | Object  | yes      | Object for edit config                              |
| actions.edit.enable      | boolean | yes      | Enable/disable add action                           |
| actions.edit.path        | string  | yes      | Path to edit component                              |
| actions.delete           | Object  | yes      | Object for delete config                            |
| actions.delete.enable    | boolean | yes      | Enable/disable delete action                        |
| actions.custom           | Object  | yes      | Object for custom button in list actions            |
| actions.custom.enable    | boolean | yes      | Enable/disable custom action                        |
| actions.custom.path       | string  | no      | Path to custom component                            |
| actions.custom.apiEndpoint| string  | no      | Endpoint to call at button click                    |
| table.columns            | Array   | yes      | Structure of the table columns                      |
| table.columns[KEY]       | string  | yes      | Key name of the field                               |

### Item page title 

When edit or custom action is triggered, a component will be loaded (usually a form) and render data of the clicked row. To customize the title of this component page (default: "Page title **ITEM_ID**"), is possible to define a *:title* url parameter in the **path** of the action, and then define the which list field must be the title, setting a **titleField** param. Example:

```json
"edit": {
  "enable": true,
  "path": "edit/:id/:title",
  "titleField": "name"
}
```

In this case, the **name** column of the clicked row will be the title of the edit page.

### Messages

**Possible messages configuration for list**

| Name            | Type    | Default | Description                                                                                                                                                                       |
|-----------------|---------|-----------------------|----------------------------------------------------|
| noData          | string  | 'No data found'       | Message displayed when no records are found        |
| dragError       | string  | 'Error while sorting' | Message displayed when sort api call fails         |
| modalTitle      | string  | 'Confirm action'      | After save modal title for confirm the action      |  
| modalBody       | string  | 'Are you sure'        | After save modal body for confirm the action       |
| modalConfirm    | string  | 'Confirm'             | Modal confirm button text                          |
| modalDismiss    | string  | 'Dismiss'             | Modal dismiss button text                          |
| success         | string  | 'Operation completed' | Toast message after correct submit                 |
| fail            | string  | SERVER_ERR_RESPONSE   | Toast message after failed submit                  |

### Drag&Drop sorting

If you enable the *enableDrag* option, you have also to define a route in the *api* key of list params, called **sortEndpoint**, when row drop is triggered, the list will make a PATCH request to that endpoint, passing two parameters in JSON body: 

```json
{
  "oldIndex": 2,
  "newIndex": 0
}
```

**oldIndex** is the actual index of the moved row, **newIndex** is the new position of that row.


### Action styles**

For every action (add, edit, delete) you can define a style of the button and the icon inside it.
Example:

```json
{
  "actions": {
    "position": "right",
    "edit": {
      "enable": true,
      "path": "castelli/edit/:id",
      "style": {
        "button": "btn-info",
        "icon": "fa fa-info-circle"
      }
    }
  }
}
```

**Column params**

| Name                       | Type                     | Required | Description                                                                                                                                            |
|----------------------------|--------------------------|----------|------------------------------------------------------|
| title                      | string                   | yes      | Column title (it appears on top of the table)        |                                                                                                    
| type                       | string                   | yes      | Column type (boolean, number, string)                |                                                                                                                 | sort                       | boolean                  | no       | Defines if column can be sortable or not             | 
| filter                     | **Object** or **false**  | no       | Column filter, if false no filter will be applied to the column. If not defined, base filter (text) will be applied                                    |
| filter.type                | string          | no       | Defines the filter type if it mustn't be text. Possibile values are **checkbox** for boolean values or **list** to create a filter with a select-input.|
| filter.config              | Object          | no       | Required only if filter.type = list                                                                                                                    |
| filter.config.selectText   | string          | no       | Select placeholder where no value is selected                                                                                                          |
| filter.config.dataEndpoint | string          | no       | Data endpoint (full url) to call to retrieve data to populate select options                                                                           |


**NOTE**: if you use a Select filter, the structure of the array of options must be the following: 

```json
{
  "value": 1,
  "title": "ID number 1"
}
```

Example

```json
{
  "path": "list",
  "type": "list",
  "params": {
    "menu": {
      "title": "My cool list",
      "sidebar": true,
      "breadcrumbLevel": 1
    },
    "api": {
      "endpoint": "listData",
      "sortEndpoint": "listData/sort"
    },
    "table": {
      "messages": {
        "noData": "No records found",
        "dragError": "Errore while sorting",
        "delete": {
          "modalTitle": "Delete item ",
          "modalBody": "Do you want to confirm?",
          "modalConfirm": "Ok",
          "modalDismiss": "No",
          "success": "Item deleted successfully",
          "fail": "Can't delete item"
        }
      },
      "enableDrag": true,
      "actions": {
        "position": "right",
        "delete": {
          "enable": true
        },
        "edit": {
          "enable": true,
          "path": "edit/:id/:title",
          "titleField": "name"
        },
        "add": {
          "enable": true,
          "path": "create"
        },
        "custom": {
          "enable": true,
          "path": "a/cool/path/:id", // yes, the id will be replaced with the select row item id
          "style": {
            "icon": "fa-icon",
            "button": "btn-info"
          }
        },
        "columnTitle": "Azioni"
      },
      "columns": {
        "id": {
          "title": "ID",
          "type": "number",
          "width": "10%",
          "sort": false // When drag&drop is enabled, is better to disable column sort for all the fields
        },
        "name": {
          "title": "Name",
          "type": "string",
          "sort": false
        }
      }
    }
  }
}
```