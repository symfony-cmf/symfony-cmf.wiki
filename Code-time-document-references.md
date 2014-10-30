The purpose of this page is to explore solutions for referencing documents from code.

## Why?

When developing a CMS implementation the developer should not be coding to data which may or may not be in the database. 

Currently it is necessary to hard code paths to documents. The problem is that these paths may change during the lifetime of the application, causing the application to fail.

## Solutions

### Structural nodes

Structural nodes are Documents which, after being created, are locked from being moved anywhere else. They are effectively static.

If a Structural Document is not found, then an Exception should be thrown.

## Roles

Roles would allow the developer 

````
{{ path('@privacy_policy') }}
````

````
{{ knp_menu('@main_menu') }}
````

