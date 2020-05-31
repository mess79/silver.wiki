# Collection: Requirements

This document holds the requirements for all the different services

### country_from: String

3 letter country code e.g. GBR

### country_to: String

3 Letter country code e.g. CHN

### category: [{\_id: false, purpose: String, requirement: [{origin : [{ type: Schema.Types.ObjectId, ref: 'requirement_item' }], \_id: false, name: String, link: String, quantity: Number, icon: String, description: String, variable: [], variableInput: {}, nationality: {exclude : Boolean, countryCodes: []}}]}]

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
        /*"variable":[
          "pages","validityMonths"
        ],
        "name":"Passport",
        "link":"false",
        "quantity":1,
        "icon":"false",
        "description":"#pages pages spare and #validityMonths months left after travel",*/
        "quantity":1,
        "link":"false",
        "variableInput":{
          "pages":2,
          "validityMonths":6
        }
      }]
  }]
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
    name: String,
    link: String,
    quantity: Number,
    icon: String,
    description: String,
    variable: [],
    variableInput: {},
    nationality: {
      exclude : Boolean,
      countryCodes: []
    }
  }]
}]
```
