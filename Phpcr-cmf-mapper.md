To map from PHPCR to symfony2, we have the phpcr-odm doctrine project available at doctrine: [[https://github.com/doctrine/phpcr-odm]]

----

*Archived from beberleins email*

Note for this section: There is an Apache project for Java already that does Object/Content mapping which could be a reference: [[http://incubator.apache.org/graffito/jcr-mapping/index.html]]

Any PHPCR interface implementation only has two (or three) "entities" of that content domain: Node, Property and Node-Types. We have to have a mapper that translates these entities into plain old php objects (POPO) of the users domain. For example translate a node of the
type "Article" to an object "Application\MyBundle\Entities\Article".

This mapper can have a sort of similar interface to the Doctrine persistence solutions but it would act as a translation/mapping layer only and should not
try to hide the PHPCR interfaces behind it. I have hacked up a Gist with input from jwage and kris yesterday that shows example code: [[http://gist.github.com/618690]]

This mapper is a standalone project that can be written and tested against the PHPCR interfaces using a very simple dummy implementation that has only a PHP in memory storage (or phpunit mock objects?).

There are only two different types of methods that actually return nodes from the PHPCR interfaces. The find by path or uuid method exactly return one node. The Find by Query (SQL, XPATH, Lucene) return an array of nodes. A simple API for the mapper would look like this: [[http://gist.github.com/618690#file_gistfile1.php]]

And the usage would be something like: [[http://gist.github.com/618690#file_gistfile2.txt]]