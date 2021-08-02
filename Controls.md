A control is usually displaying the value of one property from the data in an UI element such as an input field. How a control is rendered depends on the type of the property as defined in the JSON Schema, e.g. a property of type `string` is rendered as a Text Input by default.

## Configuration
| Property | Required | Value(s) |
| -------- | -------- | -------- |
| scope    | true     | `string` |
| label    | false    | `string` \| `HTML` |
| description | false | `string` \| `HTML` |
| options  | false    | `object` |

### Scope
JSON pointer of JSON schema
#### Examples
```json
{
  "type": "object",
  "properties": {
    "Applicant": {
      "type": "object",
      "properties": {
        "FirstName": { "type": "string" },
        "LastName": { "type": "string" },
      },
    },
    "Company": { "type": "string" }
  },
}
```
1. `#/properties/Company`
2. `#/properties/Applicant/properties/FirstName`
2. `#/properties/Applicant/properties/LastName`

### Label
Depending on type of controls, label can be added to the control for display.
#### Example
Schema
```json
{
  "type": "object",
  "properties": {
    "first_name": { "type": "string" }
  }
}
```
UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/first_name",
  "label": "First name"
}
```
Result
![Input with label](./assets/control_label.png)

### Description
Depending on type of controls, description can be added to the control for display.
#### Example
Schema
```json
{
  "type": "object",
  "properties": {
    "first_name": { "type": "string" }
  }
}
```
UI Schema
```json
{
  "type": "Control",
  "scope": "#/properties/first_name",
  "label": "<i>First Name</i>",
  "description": "Please provide your <b>first name</i>"
}
```
Result
![Input with description](./assets/control_description.png)

### Options
Depending on type of controls, options can be added to the control for various functionality/customization. For detail please refer to the specific control pages.

## List of controls
  - [[Checkbox]]
  - [[DatePicker]]
  - [[Horizontal Rule]]
  - [[Inline Frame]]
  - [[Select]]
  - [[Slider]]
  - [[Static]]
  - [[Switch]]
  - [[TextArea]]