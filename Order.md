# Collection: Order

### case_number: Number

The order number is auto generated from the counter document

### delivery_address: {line1: String, line2: String, line3: String, city: String, county: String, zip: String, country: String}

The address for the return of the Documents

### delivery_method : String

The desired method of delivery chosen

### requirements: [{_id: false, name: String, quantity_received: Number, status: [{_id: false, date: Date, missing: Boolean, received: Boolean, comment: String }] }]

This is taken from the requirements document and is copied over, it is not referenced as the requirements may chance which would break previous orders.  This will hold the information of the requirements for the case, what has been received/outstanding.  Additionally items can be added manually and comments can be made by each item.  e.g. an example:


```javascript
requirements: [
  {
    name: "photo",
    quantity_received: 1,
    status: [
      {date: "01-01-2002", missing: false, received: true, comment:"wrong size"}
    ]
  }
]
```

### processes: [{line_item: [{_id: false, service: String, quantity: Number, amount: Number, tax: Number}], _id: false, country_to: String, country_from: String, purpose: String, tracking: [{_id: false, status: String, date: {type: Date, required: true, default: Date.now}}],}]

### closed: Boolean

### person: [{type: Schema.Types.ObjectId, ref: 'person' }]

### invoice: [{type: Schema.Types.ObjectId, ref: 'invoice'}]

### account: [{type: Schema.Types.ObjectId, ref: 'account'}]

### consultant: [{type: Schema.Types.ObjectId, ref: 'account'}]

### company: {type: Schema.Types.ObjectId, ref: 'company'}

### processing_company: {type: Schema.Types.ObjectId, ref: 'company'}

### host: {type: Schema.Types.ObjectId, ref: 'host'}

### active: {default: true, type: Boolean}

```javascript
case_number: Number,
delivery_address: {
  line1: String,
  line2: String,
  line3: String,
  city: String,
  county: String,
  zip: String,
  country: String
},
requirements: [{
  _id: false,
  name: String,
  quantity_received: Number,
  status: [{
    _id: false,
    date: Date,
    missing: Boolean,
    received: Boolean,
    comment: String
  }]
}],
processes: [{
  line_item: [{
    _id: false,
    service: String,
    quantity: Number,
    amount: Number,
    tax: Number
  }],
  _id: false,
  country_to: String,
  country_from: String,
  purpose: String,
  tracking: [{
    _id: false,
    status: String, // initiated, recieved, intention to lodge etc...
    date: {
      type: Date,
      required: true,
      default: Date.now
    }
  }],
}],
closed: Boolean,
person: [{
  type: Schema.Types.ObjectId,
  ref: 'person'
}],
invoice: [{
  type: Schema.Types.ObjectId,
  ref: 'invoice'
}],
account: [{
  type: Schema.Types.ObjectId,
  ref: 'account'
}],
consultant: [{
  type: Schema.Types.ObjectId,
  ref: 'account'
}],
company: {
  type: Schema.Types.ObjectId,
  ref: 'company'
},
processing_company: {
  type: Schema.Types.ObjectId,
  ref: 'company'
},
host: {
  type: Schema.Types.ObjectId,
  ref: 'host'
},
active: {
  default: true,
  type: Boolean
}
```
