## Visible
As described in [JSON Forms](https://jsonforms.io/docs/uischema/rules), visibility can be defined in UI schema using `rule` property. UI schema elements are visible by default without `rule` property.

To configure visibility, `effect` and `condition` properties has to be set.

### Effect
| Property    | Value | Effect |
| ----------- | ----- | ------ |
| rule.effect | SHOW  | Visible |
| rule.effect | HIDE  | Invisible |

### Condition
Setting `condition` to empty JSON `{}` will enable the effect. For more conditional setting please refer to [[Rule Conditions]]

### Example UI schema for invisible
```json
{
  "type": "Control",
  "scope": "#/properties/sample_switch",
  "options": {
    "component": "switch"
  },
  "rule": {
    "effect": "HIDE",
    "condition": {}
  }
}
```

## Read-only (Disabled)
Read-only can be defined in UI schema using `rule` property. UI schema elements are enabled by default without `rule` property.

To configure read-only, `effect` and `condition` properties has to be set.

### Effect
| Property    | Value | Effect |
| ----------- | ----- | ------ |
| rule.effect | ENABLE  | Editable |
| rule.effect | DISABLE  | Read-only |

### Condition
Setting `condition` to empty JSON `{}` will enable the effect. For more conditional setting please refer to [[RULE CONDITIONS]]

### Example UI schema for invisible
```json
{
  "type": "Control",
  "scope": "#/properties/sample_switch",
  "options": {
    "component": "switch"
  },
  "rule": {
    "effect": "DISABLE",
    "condition": {}
  }
}
```

## Required
It is a an array of unique strings defined in schema. The properties defined in required array cannot be nested ones.

### Example schema
#### Data
```json
{
  "Applicant": {
    "FirstName": "Sam",
    "LastName" : "Sit",
    "Gender": "M"
  },
  "Company": "Coherent"
}
```
Assume `Applicant.Gender` and `Company` are required fields.
#### Schema
```json
{
  "type": "object",
  "properties": {
    "Applicant": {
      "type": "object",
      "properties": {
        "FirstName": { "type": "string" },
        "LastName": { "type": "string" },
        "Gender": { "type": "string" }
      },
      "required": ["Gender"]
    },
    "Company": { "type": "string" }
  },
  "required": ["Applicant", "Company"]
}
```
If you want `Applicant.Gender` to be required only when `Applicant` exists, then `Applicant` doesn't need to be in the first required array.
```json
{
  "required": ["Company"]
}
```