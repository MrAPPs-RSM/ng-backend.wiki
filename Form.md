**Form params**

| Name                          | Type    | Required | Description                                                                                                                                                                       |
|-------------------------------|---------|----------|-----------------------------------------------------------|
| fields                        | Array   | yes      | Array that contains the fields that the form must render  |
| options                       | Object  | no       | Basic options of the form                                 |
| options.submit                | Object  | no       | Submit button options                                     |
| options.submit.label          | string  | no       | Submit button label (default: 'Save')                     |
| options.submit.redirectAfter  | string  | no       | Path to redirect after form submission                    |
| options.submit.response       | string  | no       | Type of response (Eg: 'terminal')                         |
| options.messages              | Object  | no       | Messages that will replace default text for modals, toasts, buttons etc...  |


**Possible messages configuration for form**

| Name            | Type    | Default | Description                                                                                                                                                                       |
|-----------------|---------|-----------------------|----------------------------------------------------|
| modalTitle      | string  | 'Confirm action'      | After save modal title for confirm the action      |  
| modalBody       | string  | 'Are you sure'        | After save modal body for confirm the action       |
| modalConfirm    | string  | 'Confirm'             | Modal confirm button text                          |
| modalDismiss    | string  | 'Dismiss'             | Modal dismiss button text                          |
| success         | string  | 'Operation completed' | Toast message after correct submit                 |
| fail            | string  | SERVER_ERR_RESPONSE   | Toast message after failed submit                  |


**Field params**   

| Name                 | Type            | Required | Description                                                                             |
|----------------------|-----------------|----------|----------------------------------------|
| type                 | string          | yes      | Defines the input type of the form field                                  |
| key                  | string          | yes      | Key that identifies that field in the form                                            
| label                | string          | yes      | Label                                                                                  
| placeholder          | string          | no       | Placeholder                                                                             
| value                | string,  number | no       | Input value                                                                             |
| description          | string          | no       | Description of the field                                                                
| class                | string          | no       | Css class of the field                                                                  
| validators           | Object          | no       | Object that handle controls to evaluate the field in the form                           |
| validators.required  | boolean         | no       | Defines if that field is required or not                                                
| validators.minLength | number          | no       | Only available for type text and email, defines a minLength                             
| validators.maxLength | number          | no       | Only available for type text and email, defines a maxLength                             
| validator.pattern    | string          | no       | Only available for type text and email, defines a pattern that input value must respect |
| validator.min        | number          | no       | Only available for type number, defines a min number                                   
| validator.max        | number          | no       | Only available for type number, defines a max number                                    |     

## Form field types

Every type has the default options of the above table, and for some types it's possible to define other properties

* [**Text**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form#text)
* [**Email**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form#email)
* [**CheckBox**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form#checkbox)
* [**Select**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form#select)
* [**Date Picker**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form#date-picker)
* [**Date Range Picker**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form#date-range-picker)
* [**Password**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form#password)
* [**Lat & Lng Picker**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form#latitudine-and-longitude)
* [**File upload**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form#file-upload)
* [**List details**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form#list-details)
* [**Calendar**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form#calendar)

No input types:

* [**Divider**](https://github.com/MrAPPs-RSM/ng-backend/wiki/Form#divider)



***

### Text

*Type* : **text**

Simple input text field

Example:

```json
{
	"type": "text",
	"key": "firstName",
	"label": "First name",
	"placeholder": "Insert first name here...",
	"class": "col-sm-6",
	"validators": {
		"required": true,
		"minLength": 4,
		"maxLength": 30
	}
}
```
***

### Textarea

*Type*: **textarea**

When creating a textarea input, is possible to define if it will be a rich text editor (*tinymce*) or a simple textarea.

**Options**

| Name            | Type    | Required | Description                                                         |
|-----------------|---------|----------|---------------------------------------------------------------------|
| options         | Object  | no       | Options object                                                      |
| options.tinyMce | boolean | no       | If set to true it will create a rich text editor as a textarea      |
| options.rows    | number  | no       | Rows of the textarea (it works only if **tinyMce** option is false) |
| options.cols    | number  | no       | Cols of the textarea (it works only if **tinyMce** option is false) |

Example:

```json
{
	"type": "textarea",
	"key": "textarea",
	"label": "Description",
    "validators": {
    	"required": true
	},
	"options": {
		"tinyMce": true
	}
}
```
***

### Url

*Type* : **url**

Input url field can be used when we are expecting a correct full url, like *http://website.com*

Example:

```json
{
	"type": "url",
	"key": "url",
	"label": "Url",
	"placeholder": "Insert full page url here...",
	"class": "col-sm-6",
	"validators": {
		"required": true
	}
}
```

***

### Number

*Type* : **number**

Simple input number field

Example:

```json
{
	"type": "number",
	"key": "number",
	"label": "Number",
	"placeholder": "Insert number here...",
	"validators": {
		"max": 10,
		"min": 5,
		"required": true
	}
}
```

***

### Email

*Type* : **email** 

Example:

```json
{
	"type": "email",
	"key": "email",
	"label": "Email",
	"placeholder": "Insert email here...",
	"class": "col-sm-12",
	"validators": {
		"required": true
	}
}
```

***

### Password

*Type* : **password**

For type password, it's possible to add the **confirm** option, it will create another field and handle password matching.

**Confirm options**

| Name         | Type   | Required | Description                                          |
|--------------|--------|----------|------------------------------------------------------|
| key          | string | yes      | Key that identifies that field in the form           |
| label        | string | yes      | Label                                                |
| placeholder  | string | no       | Placeholder                                          |
| class        | string | no       | Css class of the field                               |
| errorMessage | string | yes      | Error message that appears when password don't match |

Example:

```json
{
	"type": "password",
	"key": "password",
	"label": "Password",
	"placeholder": "Insert password here...",
	"class": "col-sm-6",
	"validators": {
 		"required": true
	},	
	"confirm": {
		"key": "password_confirm",
		"label": "Confirm password",
		"placeholder": "Confirm password here...",
		"class": "col-sm-6",
		"errorMessage": "Password don't match"
	}
}
```

***

### Checkbox

*Type* : **checkbox**

**Params**

| Name         | Type    | Required | Description                                          |
|--------------|---------|----------|------------------------------------------------------|
| checked      | boolean | yes      | Defines if checkbox must be checked or not           |
| disabled     | boolean | yes      | Defines if checkbox must be disabled or not          |

Example

```json
{
	"type": "checkbox",
	"key": "checkbox",
  	"label": "Checkbox test",
	"class": "col-sm-12",
	"checked": true,
	"disabled": false
}
```

***

### Date picker

*Type* : **date**

**Options**

| Name                 | Type   | Required | Description                                                                       |
|----------------------|--------|----------|-----------------------------------------------------------------------------------|
| options              | Object | no       | Date picker options                                                               |
| options.dateFormat   | string | no       | Defines the dateFormat that the picker must have ('dd-mm-yyyy', 'dd/mm/yyyy',...) |                      |

*Note*: if you set a default value with the **value** option, it must respect the *mm/dd/yyyy* standard format

Example: 

```json
{
  "type": "date",
  "key": "date",
  "options": {
    "dateFormat": "dd/mm/yyyy"
  },
  "value": "12/24/2018",
  "label": "Select a date",
  "validators": {
    "required": true
  }
}
```

***

### Date range picker

*Type* : **date_range**

**Options**

| Name               | Type   | Required | Description                                                                       |
|--------------------|--------|----------|-----------------------------------------------------------------------------------|
| options            | Object | no       | Date picker options                                                               |
| options.dateFormat | string | no       | Defines the dateFormat that the picker must have ('dd-mm-yyyy', 'dd/mm/yyyy',...) |
| startDate, endDate | Object | yes      | Object that defines startDate/endDate picker config (same options of any field)                             |

*Note*: if you set a default value with the **value** option, it must be an object respecting the following format (and values must respect the *mm/dd/yyyy* standard format)

Example: 

```json
{
  "description": "desc",
  "label": "Date range select",
  "errorMessage": "Date range invalid",
  "validators": {
    "required": true
  },
  "endDate": {
    "label": "Select end date",
    "value": "12/08/2012",
    "key": "endDate"
  },
  "startDate": {
    "label": "Select start date",
    "value": "12/07/2012",
    "key": "startDate"
  },
  "options": {
    "dateFormat": "dd\/mm\/yyyy"
  },
  "type": "date_range"
}
```

***

### Select

*Type* : **select**

| Name     | Type       | Required | Description                                                                  |
|----------|------------|----------|------------------------------------------------------------------------------|
| values  | **string** | yes      | Data endpoint (full url) to call to retrieve data to populate select options |
| values  | **Array**  | yes      | Array that contains the select options                                       |


For the options of the select, we have to define the **options.data** key, it can be an *Array* or a *string* that defines the data endpoint to retrieve the options.
The structure must be the following:

```json
[
	{
		"id": "option_id",
		"text": "option_text"
	}
]
```

Example:

```json
{
	"type": "select",
	"key": "select",
        "multiple": true,
	"label": "Select a city",
	"placeholder": "No city selected",
	"class": "col-sm-12",
	"values": [
		{
			"id": 1,
			"text": "Amsterdam"
		},
		{
			"id": 2,
			"text": "Bradford"
		},
		{
			"id": 3,
			"text": "Dortmund"
		},
		{
			"id": 4,
			"text": "Marseille"
		}
	],
	"validators": {
		"required": true
	}
}
```

***

### Latitude and Longitude

*Type* : **lat_lng**

For this field type, we have to crate a different json structure.

**Latitude**

| Name            | Type   | Required | Description                                    |
|-----------------|--------|----------|------------------------------------------------|
| lat             | Object | yes      | Latitude object                                |
| lat.key         | string | yes      | Key that identifies latitude field in the form |
| lat.placeholder | string | no       | Latitude input placeholder                     |
| lat.label       | string | no       | Latitude input label                           |

**Longitude**

| Name            | Type   | Required | Description                                     |
|-----------------|--------|----------|-------------------------------------------------|
| lng             | Object | yes      | Longitude object                                |
| lng.key         | string | yes      | Key that identifies longitude field in the form |
| lng.placeholder | string | no       | Longitude input placeholder                     |
| lng.label       | string | no       | Longitude input label                           |

**Options**

| Name               | Type   | Required | Description           |
|--------------------|--------|----------|-----------------------|
| options            | Object | no       | Options object        |
| options.defaultLng | number | no       | Map default longitude |
| options.defaultLat | number | no       | Map default latitude  |
| options.mapZoom    | number | no       | Map zoom              |

**Marker**

| Name             | Type    | Required | Description                          |
|------------------|---------|----------|--------------------------------------|
| marker           | Object  | no       | Map marker object                    |
| marker.lat       | number  | no       | Marker latitude                      |
| marker.lng       | number  | no       | Marker longitude                     |
| marker.draggable | boolean | no       | Defines if marker can be drag or not |
| marker.label     | string  | no       | Marker label                         |

Example:

```json
{
	"type": "lat_lng",
	"lng": {
		"placeholder": "Insert longitude",
		"label": "Longitude",
		"key": "lng"
	},
	"lat": {
		"placeholder": "Insert latitude",
		"label": "Latitude",
		"key": "lat"
	}
	"marker": {
		"draggable": true,
		"lng": 12.447509765625,
		"lat": 43.929549935614595
	},
	"options": {
		"defaultLng": 12.447509765625,
		"defaultLat": 43.929549935614595,
     	"zoom": 8
	},
	"validators": {
		"required": true
	}
}
```

***

### File upload 

Type: **file**

For file upload, we have to define some options

| Name                      | Type    | Required | Description                                                    |
|---------------------------|---------|----------|----------------------------------------------------------------|
| options                   | Object  | yes      | File upload options                                            |
| options.api               | Object  | yes      | Api object for upload/delete files                             |
| options.api.upload        | string  | yes      | Endpoint to call for upload files to server                    |
| options.api.delete        | string  | yes      | Endpoint to call for delete files from server                  |
| options.multiple          | boolean | yes      | Define if multiple files can be selected                       |
| options.labels            | Object  | no      | Labels options                                                  |

For *options.labels* we have the following keys

| Name                   | Type   | Required | Description          |
|------------------------|--------|----------|----------------------|
| labels.dragDropMessage | string | no       | Drag&Drop zone label |
| labels.selectMessage   | string | no       | Select input label   |
| labels.uploadedFiles   | string | no       | Uploaded files label |

Example:

```json
{
  "key": "file",
  "type": "file",
  "label": "File upload",
  "validators": {
    "required": true
  },
  "options": {
    "api": {
      "upload": "upload",
      "delete": "delete"
    },
    "multiple": true,
    "labels": {
      "dragDrop": "Drag & drop files here",
      "select": "or select files",
      "uploadedFiles": "File caricati"
    }
  }
}
```

***

### List details

Type: **list_details**

For list_details type, we have to define some options

| Name                  | Type   | Required | Description                                                                                                            |
|-----------------------|--------|----------|------------------------------------------------------------------------------------------------------------------------|
| options               | Object | yes      | List details options        
| options.labels          | Object         | no       | Labels                     
| options.labels.add      | string         | no       | Label for add button 
| options.labels.confirm  | string         | no       | Label for confirm button   
| options.labels.dismiss  | string         | no       | Label for dismiss button                                                                                         |
| options.noDataMessage | string | no       | Label when list is empty                                                                                               |
| options.actionsTitle  | string | no       | Label for actions column                                                                                               |
| options.columns       | Object | yes      | Object that defines the columns of the table (max 2 fields) Params are the same as defined in [list](#listColumns) |

For the options of the select, we have to define the **options.data** key, it can be an *Array* or a *string* that defines the data endpoint to retrieve the options.

| Name                  | Type    | Required | Description                                                                  |
|-----------------------|---------|----------|------------------------------------------------------------------------------|
| options.data          | string  | yes      | Data endpoint (full url) to call to retrieve data to populate select options |
| options.data          | Array   | yes      | Array that contains the select options                                       |

In every case the structure of data must be the following:

```json
[
	{
		"id": "option_id",
		"text": "option_text"
	}
]
```

Example:

```json
{
  "key": "list-details",
  "type": "list_details",
  "placeholder": "Select friends",
  "label": "Friends",
  "validators": {
    "required": true
  },
  "options": {
    "noDataMessage": "No friend selected",
    "actionsTitle": "Actions",
    "labels": {
      "add": "Add",
      "confirm": "Confirm",
      "dismiss": "Dismiss"
    },
    "columns": {
      "id": {
        "type": "number",
        "title": "ID",
        "filter": false
      },
      "username": {
        "type": "string",
        "title": "Username",
        "filter": false
      }
    },
    "data": [
      {
        "text": "John Doe",
        "id": 1
      },
      {
        "text": "Tim Cook",
        "id": 2
      }
    ]
  }
}
```

***

### Calendar

Type: **calendar**

The calendar component, allows to create default (pre-defined) events for dates.

**Options**:

| Name                    | Type           | Required | Description                                                                                |
|-------------------------|----------------|----------|----------------------------------------------------------|
| options                 | Object         | no       | Calendar options                                                                          
| options.eventIcon       | string         | no       | Icon that identifies all the events in the calendar view                                  
| options.labels          | Object         | no       | Labels                                                                                    
| options.labels.previous | string         | no       | Label for previous button (month pagination)                                               | options.labels.today    | string         | no       | Label for today button (month pagination)
| options.labels.next     | string         | no       | Label for next button (month pagination)  
| options.labels.add      | string         | no       | Label for add button (event actions) 
| options.labels.confirm  | string         | no       | Label for confirm button (event actions)     
| options.labels.dismiss  | string         | no       | Label for dismiss button (event actions)  
| options.labels.clear    | string         | no       | Label for clear events button (event actions)   

**Select options**

| Name               | Type           | Required | Description                                                                                |
|--------------------|----------------|----------|---------------------------------------------------------------------------------------------|
| options.select     | Object         | no       | Calendar select event options                                                             
| select.values      | Array | string | yes      | Array or string (full url to retrieve data) that contains the options list for the select  |
| select.multiple    | boolean        | yes      | Defines if select can be multiple or not                                                   
| select.placeholder | string         | no       | Placeholder                                                                    
   
**Colors**

It's also possible to define colors for events (based on their id define in select options)

| Name               | Type           | Required | Description                                                                                |
|---------------------|---------------|----------|---------------------------|
| options.eventColors | Object        | no       | Defines colors for events |  

Structure: 

```json
{
  "eventColors": {
    "eventId": {
      "primary": "eventColor",
      "secondary": "iconColor"
    }
  }
}
```                                              

Example:

```json
{
  "options": {
    "eventIcon": "fa fa-trash",
    "selectOptions": [
      {
        "id": 1,
        "text": "Plastic"
      },
      {
        "id": 2,
        "text": "Paper"
      },
      {
        "id": 3,
        "text": "Glass"
      }
    ],
    "eventColors": {
      "1": {
        "primary": "#e85656",
        "secondary": "#FAE3E3"
      },
      "2": {
        "primary": "#209e91",
        "secondary": "#D1E8FF"
      },
      "3": {
        "primary": "#2dacd1",
        "secondary": "#D1E8FF"
      }
    },
    "multipleSelect": true
  },
  "key": "calendar",
  "type": "calendar",
  "label": "Calendar"
}
```

***

### Divider

*Type* : **divider**

Simple divider with icon (optional), title (optional), and text (optional).

Example:

```json
{
    "type": "divider",
    "title": "Info",
    "icon": "fa fa-info-circle",
    "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit..."
},
```

