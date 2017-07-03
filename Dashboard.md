The dashboard component is required and the *path* must be *dashboard*, as it will be the first component that ng2Backend will load.

## Components

It's possibile to render some standard dashboard components, like charts, stats etc. Every component will have the following options:

| Name   | Type   | Required | Description                                                    |
|--------|--------|----------|----------------------------------------------------------------|
| type   | string | yes      | Component type                                                 |
| config | Object | yes      | Component configuration, that changes for every different type |


### Simple stats

*Type*: **simpleStats**

| Name         | Type  | Required | Description       |
|--------------|-------|----------|-------------------|
| config.items | Array | yes      | List of pieCharts |

Every item must respect the following structure:

```json
{
  "title": "Active users",
  "stats": "/endpoint/to/retrieve/data",
  "icon": "fa fa-users"
}
```

*Note*: the stats field can be an endpoint that returns a string, or a JSON like the following

```json
{
  "data": "whatever"
}
```


## Doughnut chart

*Type*: **doughnutChart**

| Name         | Type            | Required | Description                                                  |
|--------------|-----------------|----------|--------------------------------------------------------------|
| config.id    | string          | yes      | Just to avoid jquery errors if multiple charts are displayed |
| config.title | string          | yes      | Component title                                              |
| config.data  | string or Array | yes      | Endpoint to retrieve stats or array                          |


Data structure: 

```json
{
  "value": 20,
  "label": "Label",
  "percentage": "20%",
  "order": 1
}
```

Example:
```json
{
  "type": "doughnutChart",
  "config": {
   "id": "x",
   "title": "Utenti per zone - commerciali",
   "data": "zone/stats/COMM"
  }
}
```