# Collection: Invoice

All invoices and credit notes.

### invoice_number: Number

The invoice number is auto generated from the counter document

### address: {line1: String, line2: String, line3: String, city: String, county: String, zip: String, country: String}

The invoice to address, this is taken from the order and cannot be changed once closed

### description: [{_id: false, person: [{type: Schema.Types.ObjectId, ref: 'person'}], country_from: String, country_to: String, service: String}]

This contains the information for the invoice from the order

### line_item: [{_id: false, service: String, quantity: Number, amount: Number, tax: Number}]

All the billable items that make up the invoice

### fee_total: Number

The invoice total

### transaction: [{payment_type: String, Reference: String, amount: Number}]

All payments (includes refunds a negative amounts)

### paid: Boolean

Whether the invoice is paid - checked when a payment is made.

### closed: Boolean

Whether the invoice is closed for editing

### credit: Boolean

If this is a credit note rather than an invoice

### account: [{type: Schema.Types.ObjectId, ref: 'account'}]

Details of the person who ordered the service

### host: {type: Schema.Types.ObjectId, ref: 'host'}

Details of the company providing the service

### company: {type: Schema.Types.ObjectId, ref: 'company'}

Details of the company that placed the order

### processing_company: {type: Schema.Types.ObjectId, ref: 'company'}

Details of the office that processed the order

### order: {type: Schema.Types.ObjectId, ref: 'order'}

Reference to the order the invoice is for

### consultant: [{type: Schema.Types.ObjectId, ref: 'account'}]

Details of the consultant who worked on the case.

## Document model

```javascript
invoice_number: Number,
address: {
  line1: String,
  line2: String,
  line3: String,
  city: String,
  county: String,
  zip: String,
  country: String
},
description: [{
  _id: false,
  person: [{
    type: Schema.Types.ObjectId,
    ref: 'person'
  }],
  country_from: String,
  country_to: String,
  service: String
}],
line_item: [{
  _id: false,
  service: String,
  quantity: Number,
  amount: Number,
  tax: Number
}],
fee_total: Number,
transaction: [{
  payment_type: String,
  Reference: String,
  amount: Number
}],
paid: Boolean,
closed: Boolean,
credit: Boolean,
account: [{
  type: Schema.Types.ObjectId,
  ref: 'account'
}],
host: {
  type: Schema.Types.ObjectId,
  ref: 'host'
},
company: {
  type: Schema.Types.ObjectId,
  ref: 'company'
},
processing_company: {
  type: Schema.Types.ObjectId,
  ref: 'company'
},
order: {
  type: Schema.Types.ObjectId,
  ref: 'order'
},
consultant: [{
  type: Schema.Types.ObjectId,
  ref: 'account'
}]
```
