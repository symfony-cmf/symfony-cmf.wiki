The purpose of this page is to explore solutions for referencing documents from code.

## Why?

When developing a CMS implementation the developer should not be coding to data which may or may not be in the database. 

Currently it is necessary to hard code paths to documents. The problem is that these paths may change during the lifetime of the application, causing the application to fail.

## Solutions

### Structural nodes

Structural nodes are Documents which, after being created, are locked from being moved anywhere else. They are effectively static.

If a Structural Document is not found, then an Exception should be thrown.

e.g.

````php
<?php

/**
 * @ODM\Document(structural=true)
 */
class FooDocument
{
}
````

These documents could be created with **Repository Initializers**.

### Advantages

- The internal document structure of the CMS is maintained throughout the lifetime of the application
- Other components (CmfMenuBundle, RoutingBundle) are agnostic to this feature

### Problems

- Multi site / context (see below)

## Roles

Roles would allow the developer to reference documents with a static name, e.g.:

````
{{ path('@privacy_policy') }}
````

````
{{ knp_menu('@main_menu') }}
````

### Problems

- The internal structure of the website can still be changed (or is that a feature?)
- Multi site / context (see below)
- Other components need to be aware of this feature (e.g. CmfMenuBundle, RoutingBundle)

## Multisite problem

Both of the solutions above will not work in a multisite/context setup.

But I think this is a general problem which could be solved by introducing a `scope` which
could, for example, automatically limit Document queries to a subtree.

So I don't think this is necessarily a problem