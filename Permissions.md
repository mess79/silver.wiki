# Permissions

All users are allocated a permission level:

Client level:
* client
* client_manager

Processing company level:
* consultant
* manager
* company_admin

Server admin levels
* server_admin
* superuser

## Client level:

#### client

This is a basic user, can create new orders and see people, orders and invoices that they own.

#### client_manager

As with the client but they can see all orders, people and invoices for everyone within the company.  i.e. to run reports.

## Processing company level:

#### consultant

Can see and update orders, people and invoices for the processing company

#### manager

As per the consultant level but with additional permissions to reverse payments and make certain amendments to orders and invoices

#### company_admin

As the manager but can update requirements, forms, letters etc...

## Server admin level

#### server_admin

Able to make changes to all companies, people, orders and invoices

#### superuser

Able to make changes to all aspects, specifically including hosts.