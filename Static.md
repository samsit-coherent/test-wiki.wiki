## Configuration
| Property  | Schema | Required | Value(s) |
| --------- | ------ | -------- | -------- |
| type      | data   | true     | null     |
| description | data | true     | `string` |
| options.component | ui | true | static   |

## Example
#### Schema
```json
{
  "type": "object",
  "properties": {
    "sample_static": {
      "type": "null",
      "description": "[@Applicant.FullName.English] Lorem ipsum dolor sit amet, <b>consectetur adipiscing elit</b>, sed do <i>eiusmod tempor</i> incididunt ut <u>labore</u> et dolore magna aliqua."
    }
  }
}
```
#### UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/sample_static",
  "options": {
    "component": "static"
  }
}
```
#### Data
```json
{
  "Applicant": {
    "FullName": {
      "English": "Sam"
    }
  }
}
```
#### Result
![Static](./assets/static.png)
