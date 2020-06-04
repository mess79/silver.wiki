# Collection: Person

This document adapts depending on the country it is requested for.  The document is made up of 2 types of object.

* Common - objects that are reused over each person such as Name, passport details, home address etc... only the object titled "default.js" is included in every document as it contains the account and host that owns the person.
* country - objects that are relevant to the country in question, this can consist of common objects or specific points that address country specific requirements.

In order to create a document the country object is an array made up of sections (common objects imported from the common folder) and custom country sections:

The actual object holds more details which the server/browser can use when rendering the data, mainly these additional fields:

### label: String

This holds the title for the field for use in a form

### altText: String

Text for accessibility - roll over etc...

### type: String

The form field type, e.g. "date", "dropdown"

### nationalitySpecific : Array

An array of 3 letter country codes for those nationalities that this field relates to, i.e. additional questions

### consulateSpecific : Array

An array of consulate cities for fields specific to an individual consulate

## Document model

Here is an example for a country:
```javascript
[{
  "section": "Personal",
  "import": map.personal
},
{
  "section": "passport",
  "import": map.passport,
  "custom": {
    additional_nationality: {
      label: "Additional Nationalites"
      , altText: "Please disclose all nationalities you are hold whether or not you hold a passport"
    },
    previous_nationality: {
      label: "Previous Nationality"
    },
    previous_nationality: {
      label: "Previous Nationality"
      , nationalitySpecific: ["LBN", "AFG"]
    },
    flights: {
      label: "Flight details"
      , consulateSpecific: ["London", "Belfast"]
    },
    import: map.inviter
  }
}]
```
However the document that is saved to the database holds less data as the information used to advise on form rendering is not saved with the document as well, e.g.:

```javascript
// Common object
"account": [
    "5ec14ea47a3306113e1811cf"
],
"host": "5ec849011ac58b247bb34526",
"first_name": "test",
"surname": "case2",
// Countries
"china": {
    "previous_nationality": "FRE"
},
"india": {
    "previous_nationality": "USA"
}
```
