Right now we have different "base path" configuration options in various Bundles. For proper multi domain support we will need to allow configuration of multiple base paths for the different (sub)domains.

A possible solution for this could be to make the current "base path" parameters "dynamic". Right now Symfony2 DIC does not support such dynamic parameters explicitly but its still possible through a hack:
https://github.com/symfony/symfony/issues/7352

We could use this hack by providing a service that can dynamically compute the base path to use based on aspects like the Request. The changes requires in the Bundles would be minimal in the sense that they will simply have to change from injecting a parameter to injecting a service. This way the existing services do not need to mess with the request at all and do not even need to be aware of multi domain configuration.

However the other bit we need for really good multi domain support would be some fallback rule system. For this we might in the end still need services to be aware of the multi domain configuration.

see also https://github.com/symfony-cmf/RoutingBundle/pull/156 for a first step