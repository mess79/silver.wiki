# Collection: RequirementsItem

This item describes the requirements objects that are referenced in the requirements document.  This will allow text to be updated in this document and cascade across all requirements.

### name: String

Name of the requirement

### link: String

Link to an online resource (templates, online form etc)

### quantity: Number

This is the number of this item needed, i.e. 2 photos

### icon: String

The name of the icon to use - will refer to another resource

### description: String

A description of the requirement, i.e. "3.5 x 4.5 photo with a white background"

### variable : []

This is an array of specific additional items that need to be confirmed, e.g.

variables: [
"validity", "passport_empty_pages"
]

## Document model

```javascript
name: String,
link: String,
quantity: Number,
icon: String,
description: String,
variable : []
```
