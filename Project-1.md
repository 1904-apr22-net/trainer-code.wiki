# project 1: store web application
April 22 2019 Arlington .NET / Nick Escalona

## functionality
* place orders to store locations for customers
* display details of an order
* display all order history of a store location
* display all order history of a customer
* display order history (optional: sorted by earliest, latest, cheapest, most expensive)
* persistent data (SQL)
* client-side validation
* server-side validation
* exception handling
* CSRF prevention
* (optional: search customers by name)
* (optional: display some statistics based on order history)
* (optional: get a suggested order for a customer based on his order history)
* (optional: logging)

## structure

### business logic
* class library
* contains all business logic
* contains domain classes (customer, order, store, product, etc.)
* documentation with XML comments
* has no dependency on UI or any input/output considerations
* repository pattern abstracts EF-based data access

### user interface
* ASP.NET MVC web application
* strongly-typed views
* minimize logic in views
* use dependency injection
* customize the default styling to some extent

### data access
* class library
* contains EF DbContext, entity classes, and repository implementations
* as much as possible no business logic should be here

### test
* use TDD for some of the application
* focus on unit testing business logic
* data access tests (if present) should not impact the app's actual database

## object model
### customer
* has first name, last name, etc.
* cannot place more than one order from the same location within two hours
* (optional: has a default store location to order from)

### order
* has a store location
* has a customer
* has an order time (when the order was placed)
* multiple types of products can be ordered at once
* must have some additional business rules

### location
* has an inventory
* inventory decreases when orders are accepted
* rejects orders that cannot be fulfilled with remaining inventory
* has order history
* (optional: relationship between products sold and inventory required has some complexity for at least one product)

### products

## technologies
* C#/.NET
* ASP.NET MVC
* Entity Framework
* Azure SQL DB
* xUnit, NUnit, or MSTest
* Serilog or NLog
