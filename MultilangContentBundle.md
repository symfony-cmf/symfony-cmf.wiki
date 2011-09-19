first draft is online at https://github.com/symfony-cmf/symfony-cmf/tree/master/src/Symfony/Cmf/Bundle/MultilangContentBundle

 * Interface for content translation service
     * Default impl that looks for namespaced attribute trans:<langcode> with node reference or child with name trans:<langcode>. If found, set model fields to translated strings. If not found, throws a not found exception.
 * Interface for language order to try (could be based on anything), injected
     * Default impl with a langcode array per requested language
     * To have no language fallback, just use always the current language and no others.
 * Navigation: optionally sync the section refs? or main tree with refs and translation trees with refs to main tree?

Can we plug this right into doctrine phpcr-odm? Maybe PostLoad for the lifecycle callbacks would be the place
[[http://www.doctrine-project.org/docs/mongodb_odm/1.0/en/reference/annotations-reference.html?highlight=postload#haslifecyclecallbacks]]
then people would have to annotate all their documents correctly to get multilang, which sounds ok.
Calling it manually after loading the model sounds not user friendly at all. Have a translating repository is less than ideal as you have to make doctrine use that repository and people would have to extend from our repository and could not use their impl...