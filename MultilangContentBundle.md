 * Interface for content translation service
     * Default impl that looks for namespaced attribute trans:<langcode> with node reference or child with name trans:<langcode>. If found, set model fields to translated strings.
 * Interface for language order to try (could be based on anything)
     * Default impl with a langcode array per requested language
 * Navigation: optionally sync the section refs? or main tree with refs and translation trees with refs to main tree?

Can we plug this right into doctrine phpcr-odm? Calling it manually after loading the model sounds not user friendly. Have a translating repository? But then, people would have to extend from our repository and could not use their impl...