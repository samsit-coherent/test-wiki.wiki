## Configuration
| Property | Schema | Required | Value(s)  |
| -------- | ------ | -------- | ------ |
| type     | data   | true     | string |
| format   | data   | true     | date   |
| picker   | ui     | false    | date \| month \| year |
| format   | ui     | false    | [syntax reference](https://momentjs.com/docs/#/displaying/format/) |

## Example
#### Schema
```json
{
  "type": "object",
  "properties": {
    "sample_datepicker": {
      "type": "string",
      "format": "date"
    }
  }
}
```
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_datepicker",
}
```
#### Data
```json
{
  "sample_datepicker": "2021-07-29"
}
```
#### Result
![Default DatePicker](./assets/datepicker_default.png)

### Variation: Picker choice
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_datepicker",
  "options": {
    "picker": "month"
  }
}
```
#### Result
![MonthPicker](./assets/datepicker_month.png)

### Variation: Date format
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_datepicker",
  "options": {
    "format": "DD MMM YYYY"
  }
}
```
#### Result
![DatePicker with custom format](./assets/datepicker_format.png)
