When we integrate third party components into the CMF, there are basically 3 options. The first 2 try to find a solution to not create unneeded hard dependencies.

1. Write integration classes in a CMF bundle and load service if 3rd party bundle is available. For example Sonata Admin classes
1. Write CMF integration classes in the 3rd party component and only load them if the CMF is available
1. Write a new bundle which depends on both the CMF and the 3rd party bundle and write integration code in that new bundle.

