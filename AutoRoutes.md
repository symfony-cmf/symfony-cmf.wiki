# AutoRoutes and Annotations

## Some history

When I started writing the `AutoRoute` functionality I wanted to make the integration as seamless as possible by copying the precedent of the dynamic routing stuff. @dbu then suggested that we integrate the work of @sjopet, which uses annotations for mapping. Or something like that, I can't remember :)

As far as I know this is the first time annotations would be used within the CMF, so it seemed odd to do this just for the AutoRoute functionality, however, I thought if we could implement Annotations (or more generally Mapping) for the existing routing stuff, then I would feel less bad about creating annotations/mapping for one feature.

Another interesting thing thing that has surfaced is the question of "how to generate the slugs?". I think there are three ideas on how to do this, and I think that we are almost in accord on which to use, but the architecture is still an open question.

The aim of this page is to help decide which way we should go forward in terms of mapping, and what to offer some propositions for the slug generation architecture.

## Notes

For simplicity I will assume that AutoRoutes are integrated into `RoutingExtraBundle` but we can also create a new bundle for this functionality. 

Also when I refer to Annotations I mean "Mapping" and you can replace "Annotation" with XML, YAML, PHP mapping etc.

## Auto Route Configuration

### The "traditional" way

The dynamic router maps controlls to classes (or classes to controllers) in the DI configuration (e.g. `config.yml`). I propose here that we add `auto_route` as another node under the root node:

````yaml
symfony_cmf_routing_extra:
    route_basepath: /cms/routes
    dynamic:
        enabled: true
        controllers_by_class:
            Sandbox\MainBundle\Document\DemoClassContent: sandbox_main.controller:classAction
            ....
        templates_by_class:
            Symfony\Cmf\Bundle\ContentBundle\Document\MultilangStaticContent: SandboxMainBundle:MultilangStaticContent:index.html.twig
            ....
    auto_route:
        enabled: true
        auto_routes_by_class:
            Symfony\Cmf\Bundle\BlogBundle\Document\Post:
               base_path: /foo/bar # overwrite symfony_cmf_routing_extra>route_basepath
````

So we configure the auto route functionality in exactly the same way as we configure the dynamic router. I like this method because it follows the rule of least suprise.

### The annotation way

This is an example from the current unit test document for the AutoRoute PR on RoutingExtraBundle.

````php
/**
 * @PHPCR\Document(
 *      referenceable=true
 * )
 *
 * @CMFRouting\AutoRoute(
 *     basePath="/test/routing",
 * )
 */
class Post
````

So this does the same thing as the previous YAML `config.yml` configuration, except:

 * Configuration is FIXED to the class, i.e. it can only be changed by extending the class. I like this because it means you can design things so that they will "just work".
 * When using annotations (as opposed to YAML/XML) for mapping, it is simply VERY QUICK :)

I like this method too, however, I don't like it if it doesn't work in the same way as the existing stuff. This is what currently happens in the AutoRoute PR.


### Which to use?

Personally I think that if we use annotations for AutoRoute we should allow the use of Annotations also for `RoutingExtraBundle` in general (e.g. for the dynamic router class mappings) as described below in "Annotations for all". But, I think initially we can **forget all about annotations** and simply do it the "traditional" way with the possiblity of adding annotations at a later date, for everything.

#### Annotations for all

At some later date I think this would be cool...

````php
/**
 * @PHPCR\Document(
 *      referenceable=true
 * )
 *
 * @CMFRouting\AutoRoute(
 *     basePath="/test/routing",
 * @CMFRouting\Controller("symfony_cmf_blog.blog_controller:viewPostAction")
 * @CMFRouting\Template("ThisTemplate.html.twig")
 */
class Post
````

Values mapped in the "traditional" (DI config) way would override values here. This would be **in addition** to the base functionality.

## Slugging

I think we are in accord that we should be talking about "slug builders". A "slug builder" is a class that accepts and object and some configuration and returns a `slugified-object-title` for use in routing.

I think also think that any of the methods below will use the newly merged `symfony-cmf/CoreBundle:Slugifier/SlugifierInterface` to do the actual work of converting a string into a slugified string, but this is optional as it would be injected as a service.

Note that "Slugger" is just the best name I can come up with right now. The term "Slugifier" should only refer to instances of "SlugifierInterface" which is only concerned with the slugification of simple strings whereas here we are concerned with the slugification of **objects**.

### The enhancer method

This is @dbu s space :) I'm not too familiar with the pattern he is proposing, but I think it is based on the pattern used for the existing RouteEnhancer design, which I think a "filter" pattern no?

````yaml

# how is this configured?

````

````php
class ObjectSlugger implements SluggerInterface
{
    public function supports($object, $params)
    {
    } 

    public function slugThatObject($object, $params)
    {
    }
}

### The factory method

I propose a factory design. The user specifies which "strategy" they would like to use in the mapping and they can also pass options to the strategy class.

````yaml
symfony_cmf_routing_extra_bundle:
    auto_route:
        ...
        auto_routes_by_class:
            Symfony\Cmf\Bundle\BlogBundle\Document\Post: 
                slugger: method_slugger
                options:
                    method: getTitle
````

So here `method_slugger` is an alias for a DIC service:

````php
class MethodSlugger extends SluggerInterface
{
     public function slugThatObject($object, $options)
     {
        $method = $options['method'];
        // .. generate a slugified string
        return $profit;
     }
}
````

I like this method because it is explicit, and without knowing exactly how the "Enhancer Method" configuration works, it also keeps the configuration in one place.

One disadvantage is that this implementation does not allow "chaining" of multiple sluggers.