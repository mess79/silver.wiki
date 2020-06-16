# Collection: RequirementsItem

This item describes the requirements objects that are referenced in the requirements document.  This will allow text to be updated in this document and cascade across all requirements.

### name: String

Name of the requirement

### icon: String

The name of the icon to use - will refer to another resource

### description: String

A description of the requirement, i.e. "\#pages pages spare and \#validityMonths months left after travel" "\#" show where the variables need to be inserted.

### comment: string

An internal comment, to allow us to differentiate between similar requirements, i.e. "business letter", "business letter for Nigerian visas". 

### variable : []

This is an array of specific additional items that need to be confirmed, e.g.

```javascript
"variable":[
  "pages","validityMonths"
],
"name":"Passport",
"icon":"false",
"comment":"standard passport requirement",
"description":"#pages pages spare and #validityMonths months left after travel"
```

## Document model

```javascript
name: String,
icon: String,
description: String,
comment: String,
variable : []
```
