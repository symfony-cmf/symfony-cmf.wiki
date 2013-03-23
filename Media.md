# Media

This is a page for discussing a new SymfonyCmfMediaBundle, see https://groups.google.com/forum/?fromgroups=#!topic/symfony-cmf-devs/wM-YuOFZhKU

## Functional

**Goal:** storing and editing (=uploading and/or metadata) any media (images, binary documents 
like pdf, embedded movies, uploaded movies, mp3s, whatever) and provide a generic base of common
interfaces and models that allow the user to build media management solutions for a CMS.

This can be achieved providing:
* base documents
* base FormTypes
* and handlers for common processes related to the storage layer

It can also provide adapters for:
* media browsers (elFinder, ckFinder, MceFileManager, whatever)
* image manipulation (Imagine, LiipImagineBundle)

## Technical

Use interfaces to define functionality and allow handlers to process the functionality depending on the interfaces, also rendering can use the interfaces (example: display a thumbnail or a placeholder in an admin list).

We should either refactor parts out of SonataMediaBundle or at the very least make sure to name methods the same as it does, wherever we do the same things:
https://github.com/sonata-project/SonataMediaBundle/tree/master/Model

Fields with the * are required to have a non-empty content, others may be empty strings resp. null.

### Interfaces

The base is a MediaInterface, it contains:
* id* (or uuid): (required) to identify the media
* name*: used as internal reference for the user, can be the filename
* description or legend or caption
* getImage: an image could just do the same as when requesting binary content, but the embedded video would provide their preview then
* hasImage: see if there is an image
* metadata: additional information stored in a hashmap (key-value array)
* copyright
* author
* created
* updated

FileInterface
* size
* mime type
* extension

BinaryInterface extends FileInterface
* binaryContent a php stream of media data

FileSystemInterface extends FileInterface
* path a filesystem path to the media data file

ImageInterface extends FileInterface (impl must extend either binary or filesystem i.)
* width 0 for unknown
* height 0 for unknown

PlayableInterface
* duration

* NOTE: model classes *may* implement PublishWorkflowInterface from core. The default models provided in this bundle *must* implement it.

### Base class(es)

Using the interfaces leaves it open to use separate classes for each media type or one media class for all. Also how data is persisted can be changed depending on the situation, an example is that a file size can be persisted in the metadata but also can have it's own field. This way a project can start with an Image class and later grow.

### SonataMediaBundle

Sonata uses one media class and the integration can be done by implementing the interfaces in the PHPCR model of the SonataMediaBundle.

The phpcr model should probably then extend the base model we do in the cmf media bundle, rather than be a copy of it. when we use the interfaces, there is a dependency anyways.

The cmf media bundle will have interfaces that play well with what sonata wants, but we don't start implementing any handlers and whatnot code. so its: 
if you want to write your own code, you have some common core interfaces and models to use. if you want a framework that does it for you, use sonata media. 

The SonataMediaBundle stores all uploaded files in the filesystem.

### Embedded vs path reference

The difference between embedded content and a path should be managed. The BinaryInterface and the FileSystemInterface can be used to identify the difference.

## Questions (& Answers)

* What will getImage return? And how will media implementing the FileSystemInterface and BinaryInterface convert to the output?
* Should `MediaInterface::getImage` be `MediaInterface::getThumbnail`? (dantleech)
* What about download files? see for example https://github.com/symfony-cmf/symfony-cmf/issues/95 - we could provide a generic controller that provides files out of phpcr-odm, but this could be quite a security issue if not properly restricted.