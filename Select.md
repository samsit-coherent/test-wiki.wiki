## Configuration
| Property  | Schema | Required | Value(s)   |
| --------- | ------ | -------- | ---------- |
| component | ui     | true     | select |
| options.options | ui | true   | `Array<{ label: string; value: string \| number }>` |
| options.placeholder | ui | false | `string` |

## Example
#### Schema
```json
{
  "type": "object",
  "properties": {
    "sample_select": {
      "type": "string"
    }
  }
}
```
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_select",
  "options": {
    "component": "select",
    "options": {
      "options": [
        {
          "label": "Cuba",
          "value": "CUBA"
        },
        {
          "label": "France",
          "value": "FRANCE"
        },
        {
          "label": "Portugal",
          "value": "PORTUGAL"
        },
        {
          "label": "Thailand",
          "value": "THAILAND"
        }
      ]
    }
  }
}
```
#### Data
```json
{
  "sample_select": "CUBA"
}
```
#### Result
![Select](./assets/select_default.png)

## Variation: With dashed line
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_select",
  "options": {
    "component": "select",
    "placeholder": "Please choose a country",
    "options": {
      "options": [
        {
          "label": "Cuba",
          "value": "CUBA"
        },
        {
          "label": "France",
          "value": "FRANCE"
        },
        {
          "label": "Portugal",
          "value": "PORTUGAL"
        },
        {
          "label": "Thailand",
          "value": "THAILAND"
        }
      ]
    }
  }
}
```
#### Result
![Select with placeholder](./assets/select_placeholder.png)
