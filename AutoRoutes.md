# AutoRoutes and Annotations

## Some history

When I started writing the `AutoRoute` functionality I wanted to make the integration as seamless as possible by copying the precedent of the dynamic routing stuff. @dbu then suggested that we integrate the work of @sjopet, which uses annotations for mapping.

As far as I know this is the first time annotations would be used within the CMF, so it seemed odd to do this just for the AutoRoute functionality, however, I thought if we could implement Annotations (or more generally Mapping) for the existing routing stuff, then I would feel less bad about creating annotations/mapping for one feature.


## Configuration

### The "traditional" way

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

So this method 


````yaml
