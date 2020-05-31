# Collection: Host

This is a document to hold the information about the hosting website.

### name : String

Name of the account - internal use only, can be displayed but not used by the server for any processes

### active : false

Whether or not the host is active.  Hosts cannot be deleted or the object_id links would break, instead the host active setting would be switched to "false"

### *domain: String*

*possibly a duplicate of the host variable in this object*

### *address : [{_id: false, line1: String, line2 : String, line3 : String, city : String, county : String, zip : String, country : String }]*

*possibly a duplicate of the processing company document - maybe this should be replaced with a object referencing the processing_company collection*

###host : String

This is the host as referred by the server in the response object - this is how the server determines the correct host document.

###email : String

A general email for the host company, ideally the main point of contact

## Document model

```javascript
name : String,
active : false,
domain: String,
address : [{
  _id: false,
  line1: String,
  line2 : String,
  line3 : String,
  city : String,
  county : String,
  zip : String,
  country : String
}],
host : String,
email : String
```
