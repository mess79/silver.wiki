# Collection: Order

All order details

### case_number: Number

The order number is auto generated from the counter document

### delivery_address: {line1: String, line2: String, line3: String, city: String, county: String, zip: String, country: String}

The address for the return of the Documents

### delivery_method : String

The desired method of delivery chosen

### requirements: [{_id: false, name: String, status: [{_id: false, date: Date, omitted: Boolean, satisfied: Boolean, quantity_received: Number, comment: String }] }]

This is taken from the requirements document and is copied over, it is not referenced as the requirements may chance which would break previous orders.  This will hold the information of the requirements for the case, what has been received/outstanding.  Additionally items can be added manually and comments can be made by each item.  e.g. an example:


```javascript
requirements: [
  {
    name: "photo",
    status: [
      {date: "01-01-2002", omitted: false, satisfied: false, quantity_received: 1, comment:"wrong size"},
      {date: "02-01-2002", omitted: false, satisfied: false, quantity_received: 2, comment: "new photos, wrong background colour"},
      {date: "03-01-2002", omitted: false, satisfied: true, quantity_received: 3, comment:"3rd photo received and acceptable"}
    ]
  }
]
```

### processes: [{line_item: [{_id: false, service: String, amount: Number, tax: Number}], \_id: false, country_to: String, country_from: String, purpose: String, tracking: [{_id: false, status: String, date: {type: Date, required: true, default: Date.now}}],}]

The processes object contains the array of service(s) being provided and also the array of tracking of each service, e.g. here is an example of a single process on an order:

```javascript
processes: [{
  line_item: [{
    service: "visa",
    amount: 100,
    tax: 20
  }],
  country_to: "CHN",
  country_from: "GBR",
  purpose: "Business",
  tracking: [{
    status: "initiated",
    date: "01-01-2002"
  },{
    status: "received",
    date: "01-01-2002"
  },{
    status: "intention to lodge",
    date: "03-01-2002"
  }],
}]
```

### closed: Boolean

Whether the order is closed, this can only happen once the tracking on all items is complete and an invoice has been created.

### person: [{type: Schema.Types.ObjectId, ref: 'person' }]

This references the person(s) (an array as one order can hold multiple people) the order is for

### invoice: [{type: Schema.Types.ObjectId, ref: 'invoice'}]

This references the invoice(s) (an array as one order can hold multiple invoices) for the order

### account: [{type: Schema.Types.ObjectId, ref: 'account'}]

This references the client account(s) (an array as one order can hold multiple client owners) for the order

### consultant: [{type: Schema.Types.ObjectId, ref: 'account'}]

This references the company consultant account(s) (an array as one order can hold multiple consultant owners) for the order

### company: {type: Schema.Types.ObjectId, ref: 'company'}

This is the company who has requested the order

### processing_company: {type: Schema.Types.ObjectId, ref: 'company'}

This is the processing company of the host business

### host: {type: Schema.Types.ObjectId, ref: 'host'}

The website host

### active: {default: true, type: Boolean}

Whether the order is active or not, orders cannot be deleted but instead are made inactive if they are not to be used.

## Document model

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
  status: [{
    _id: false,
    date: Date,
    omitted: Boolean,
    satisfied: Boolean,
    quantity_received: Number,
    comment: String
  }]
}],
processes: [{
  line_item: [{
    _id: false,
    service: String,
    amount: Number,
    tax: Number
  }],
  _id: false,
  country_to: String,
  country_from: String,
  purpose: String,
  tracking: [{
    _id: false,
    status: String, // initiated, received, intention to lodge etc...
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
