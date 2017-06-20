The dashboard component is required and the *path* must be *dashboard*, as it will be the first component that ng2Backend will load.

## Components

It's possibile to render some standard dashboard components, like charts, stats etc. Every component will have the following options:

| Name   | Type   | Required | Description                                                    |
|--------|--------|----------|----------------------------------------------------------------|
| type   | string | yes      | Component type                                                 |
| config | Object | yes      | Component configuration, that changes for every different type |


### PieCharts

*Type*: **pieCharts**

| Name         | Type  | Required | Description       |
|--------------|-------|----------|-------------------|
| config.items | Array | yes      | List of pieCharts |

Every item must respect the following structure:

```json
{
  "title": "Active users",
  "stats": "200/290",
  "percentage": 70,
  "icon": "fa fa-users"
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