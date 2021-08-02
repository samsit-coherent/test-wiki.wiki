[As explained in JSON Forms](https://jsonforms.io/docs/uischema/layouts), Layout is defined in UI schema only. it helps define the arrangement of components, so normally it doesn't related to any data. However for the use cases in FormBuilder, we need a finer control of visibility (e.g. on section, sub-section), so scope (something like json path) is added to some layouts.

## Categorization (Form)
`Categorization` has `Category` as the only member in the `elements` array. For FormBuilder, we should treat Categorization as the whole Form

### Configuration
| Property  | Schema | Required | Value(s)   |
| --------- | ------ | -------- | ---------- |
| type      | ui     | true     | Categorization |
| elements  | ui     | true     | `Array<Category>` |

## Category (Section)
`Category` is treated as `Section`, so only one `Category` will be displayed once, and it will take the whole page of the form. It should only sit inside the `elements` array of `Categorization`. It's element should be `Group`, which is `Sub-section`.

### Configuration
| Property  | Schema | Required | Value(s)   |
| --------- | ------ | -------- | ---------- |
| type      | ui     | true     | Category |
| scope     | ui     | false    | `string` |
| elements  | ui     | true     | `Array<Group>` |

## Group (Sub-section)
`Group` is treated as `Sub-section`. It should sit inside `Section`.

### Configuration
| Property  | Schema | Required | Value(s)   |
| --------- | ------ | -------- | ---------- |
| type      | ui     | true     | Category |
| scope     | ui     | false    | `string` |
| elements  | ui     | true     | `Array<Group>` |

## Vertical Layout
A layout which renders `Components` vertically. `Horizontal Layout` can also be placed in the `elements` array for multi-column layout.

### Configuration
| Property  | Schema | Required | Value(s)   |
| --------- | ------ | -------- | ---------- |
| type      | ui     | true     | Vertical Layout |
| elements  | ui     | true     | `Array<Component \| Layout>` |

## Horizontal Layout (Multi-column)
A layout which renders `Components` horizontally. `Vertical Layout` can also be placed in the `elements` array for vertical layout.

### Configuration
| Property  | Schema | Required | Value(s)   |
| --------- | ------ | -------- | ---------- |
| type      | ui     | true     | Horizontal Layout |
| elements  | ui     | true     | `Array<Component \| Layout>` |

## Example
### UI Schema
```json
{
  "type": "Categorization",
  "scope": "#/properties/sections",
  "elements": [
    {
      "type": "Category",
      "label": "Basic Information",
      "scope": "#/properties/basicInfo",
      "elements": [
        {
          "type": "Group",
          "label": "Personal Information",
          "elements": [
            {
              "type": "VerticalLayout",
              "elements": [
                {
                  "type": "HorizontalLayout",
                  "options": {
                    "columnCount": {
                      "xs": 1,
                      "sm": 3,
                      "md": 3,
                      "lg": 3
                    }
                  },
                  "elements": [
                    {
                      "type": "Control",
                      "scope": "#/properties/lastName",
                      "label": "Last Name"
                    },
                    {
                      "type": "Control",
                      "scope": "#/properties/givenName",
                      "label": "Given Name"
                    },
                    {
                      "type": "Control",
                      "scope": "#/properties/chineseName",
                      "label": "Chinese Name"
                    }
                  ]
                },
                {
                  "type": "HorizontalLayout",
                  "options": {
                    "columnCount": {
                      "xs": 1,
                      "sm": 2,
                      "md": 2,
                      "lg": 2
                    }
                  },
                  "elements": [
                    {
                      "type": "Control",
                      "scope": "#/properties/gender",
                      "label": "Gender"
                    },
                    {
                      "type": "Control",
                      "scope": "#/properties/birthDate",
                      "label": "Date of Birth"
                    },
                    {
                      "type": "Control",
                      "scope": "#/properties/nationality",
                      "label": "Nationality"
                    },
                    {
                      "type": "Control",
                      "scope": "#/properties/smokingHabit",
                      "label": "Smoking Habit"
                    },
                    {
                      "type": "Control",
                      "scope": "#/properties/natureOfBusiness",
                      "label": "Nature of Business"
                    },
                    {
                      "type": "Control",
                      "scope": "#/properties/occupation",
                      "label": "Occupation"
                    }
                  ]
                }
              ]
            }
          ]
        },
        {
          "type": "Group",
          "label": "Contact Information",
          "elements": [
            {
              "type": "VerticalLayout",
              "elements": [
                {
                  "type": "HorizontalLayout",
                  "options": {
                    "columnCount": {
                      "xs": 1,
                      "sm": 2,
                      "md": 2,
                      "lg": 2
                    }
                  },
                  "elements": [
                    {
                      "type": "Control",
                      "scope": "#/properties/phoneNumber",
                      "label": "Mobile Number (+852)"
                    },
                    {
                      "type": "Control",
                      "scope": "#/properties/email",
                      "label": "Email Address"
                    }
                  ]
                },
                {
                  "type": "VerticalLayout",
                  "elements": [
                    {
                      "type": "Control",
                      "scope": "#/properties/addressLine1",
                      "label": "Address Line 1"
                    },
                    {
                      "type": "Control",
                      "scope": "#/properties/addressLine2",
                      "label": "Address Line 2"
                    },
                    {
                      "type": "Control",
                      "scope": "#/properties/addressLine3",
                      "label": "Address Line 3"
                    }
                  ]
                }
              ]
            }
          ]
        },
        {
          "type": "Group",
          "label": "Health Condition",
          "elements": [
            {
              "type": "VerticalLayout",
              "elements": [
                {
                  "type": "Control",
                  "scope": "#/properties/healthCondition",
                  "label": "Has the Insured Person ever been diagnosed, or had any indication or symptoms of cancer or tumor of any kind, diseases of heart, stroke, high blood pressure, diabetes, mental or neurological disorders, HIV infection, or any medical conditions affecting brain, thyroid, blood, lungs, stomach, intestine, liver, kidneys, bones or joints?",
                  "options": {
                    "component": "checkbox",
                    "labelPosition": "right"
                  }
                },
                {
                  "type": "Control",
                  "scope": "#/properties/healthConditionDetails",
                  "label": "",
                  "options": {
                    "multi": true,
                    "showCount": true
                  },
                  "rule": {
                    "effect": "ENABLE",
                    "condition": {
                      "type": "LEAF",
                      "scope": "#/properties/healthCondition",
                      "expectedValue": true
                    }
                  }
                }
              ]
            }
          ]
        },
        {
          "type": "Group",
          "label": "Declarations",
          "elements": [
            {
              "type": "VerticalLayout",
              "elements": [
                {
                  "type": "Control",
                  "scope": "#/properties/regularIncome",
                  "label": "I have a regular source of income.",
                  "options": {
                    "component": "checkbox",
                    "labelPosition": "right"
                  }
                },
                {
                  "type": "Control",
                  "scope": "#/properties/annualIncome",
                  "label": "Annual Income (HKD)",
                  "options": {
                    "component": "slider",
                    "min": 6000,
                    "max": 12000000
                  },
                  "rule": {
                    "effect": "SHOW",
                    "condition": {
                      "type": "LEAF",
                      "scope": "#/properties/regularIncome",
                      "expectedValue": true
                    }
                  }
                },
                {
                  "type": "Control",
                  "scope": "#/properties/declaration",
                  "label": "I declare to the best of my knowledge and belief that all the statements and answers in the above are full, complete and true and form part of the application and the basis of the policy to be issued. I understand and agree that if any of the statements and answers given in the above are inaccurate or incomplete or I have not disclosed any material facts, Coherent Capital Advisors Limited shall be entitled to cancel the policy or to re-issue the policy with changes even after the policy has been issued.",
                  "options": {
                    "component": "checkbox",
                    "labelPosition": "right"
                  }
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

### Schema
```json
{
  "type": "object",
  "properties": {
    "lastName": {
      "type": "string"
    },
    "givenName": {
      "type": "string"
    },
    "chineseName": {
      "type": "string"
    },
    "gender": {
      "type": "string"
    },
    "birthDate": {
      "type": "string",
      "format": "date"
    },
    "nationality": {
      "type": "string"
    },
    "smokingHabit": {
      "type": "string"
    },
    "natureOfBusiness": {
      "type": "string"
    },
    "occupation": {
      "type": "string"
    },
    "addressLine1": {
      "type": "string",
      "minLength": 10
    },
    "addressLine2": {
      "type": "string"
    },
    "addressLine3": {
      "type": "string"
    },
    "email": {
      "type": "string"
    },
    "phoneNumber": {
      "type": "string"
    },
    "regularIncome": {
      "type": "boolean"
    },
    "annualIncome": {
      "type": "number"
    },
    "healthCondition": {
      "type": "boolean"
    },
    "healthConditionDetails": {
      "type": "string",
      "description": "List out your health conditions in the below box if applicable.",
      "maxLength": 100
    },
    "declaration": {
      "type": "boolean"
    }
  },
  "required": [
    "lastName",
    "givenName",
    "addressLine1"
  ]
}
```

### Result
![Form](./assets/form.png)
