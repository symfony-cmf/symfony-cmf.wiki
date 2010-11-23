# Overview

Here is a first simple diagram to illustrate how JCR compares to RDBMS/NoSQL. You might notice that there is very little difference to the diagram below.

[[http://dl.dropbox.com/u/268634/SymfonyCMF/JCRvsRDBMSvsNoSQL.png]]

# PHPCR

The [[PHPCR|https://github.com/jackalope/phpcr]] is the PHP interface for the JCR specification. This interface does not mimic the JCR interface 1:1 and instead provides a PHP-ified equivalent API. The [[Jackalope Client|https://github.com/jackalope/jackalope]] implements this interface.

# Transport Layer

One important aspect here is the "transport layer". The [[Jackalope Client|https://github.com/jackalope/jackalope]] uses [[Davex|http://wiki.apache.org/jackrabbit/RemoteAccess#DavEx]] (a WebDav dialect) to communicate with Jackrabbit. But we can implement other transport layers. For example we could make a transport layer that communicates with the Jackalope Server in process aka within the same PHP request, if both the Jacklope Client and Server reside on the same server.
 
# Direct PHPCR Access

Now what this diagram tries to illustrate with the two arrows is that the Userland Code will at times interact with Jackalope directly and this is where using the JCR specification gets interesting. So for node traversal, versioning etc one will talk to Jackalope directly. Actually depending on the needs we might provide some tools to better integrate these API's into the model's provided by the D2 PHPCR Manager.

## Node Traversal

For example we might decide to always add a reference to the underlying PHPCR Node object provided by Jackalope to support node traversal:

```php
$article->node->getChildren();
//or just
foreach($article->node) {...}
```

## Versioning

We might also provide a way to mark a model as versioned (f.e. via Annotations), which in turn will automatically inject an instance of a class to access versioned variations for the PHPCR node underlying the model instance:

```php
$article->version->getAll();
```