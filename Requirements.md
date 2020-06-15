# Collection: Requirements

This document holds the requirements for all the different services.  This can only be edited by the server_admin or superuser.

### country_from: String

3 letter country code e.g. GBR

### country_to: String

3 Letter country code e.g. CHN

### category: [{\_id: false, purpose: String, requirement: [{origin : [{ type: Schema.Types.ObjectId, ref: 'requirement_item' }], \_id: false, link: String, quantity: Number, variableInput: {}, nationality: {exclude : Boolean, countryCodes: []}}]}]

An array of requirements based on the service type, references the RequirementsItem document and inserts the variables into the description:

```javascript
"country_from":"GBR",
"country_to":"CHN",
"category":[
  {
    "purpose":"Business",
    "requirement":[
      {
        "nationality":{
          "countryCodes":[
            "ESP","ITA"
          ],
          "exclude":true
        },
        "origin":[
          {"$oid":"5c52025cfba160407062c19f"} // reference to RequirementsItem document
        ],
        "quantity":1,
        "link":"false",
        "variableInput":{
          "pages":2,
          "validityMonths":6
        }
      }]
  }],
"active": true
```

## Document model

```javascript
country_from: String,
country_to: String,
category: [{
  _id: false,
  purpose: String,
  requirement: [{
    origin : [{ type: Schema.Types.ObjectId, ref: 'requirement_item' }],
    _id: false,
    link: String,
    quantity: Number,
    variableInput: {},
    nationality: {
      exclude : Boolean,
      countryCodes: []
    }
  }]
}],
active: {
  default: true,
  type: Boolean
}
```
