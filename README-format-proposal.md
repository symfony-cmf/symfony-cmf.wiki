_[The following example can be used as a rough guide; sections can be omitted if not relevant. Watch out for relative links, such as LICENSE]_

# Symfony CMF Foo Bundle [build status]

This bundle is part of the [Symfony Content Management Framework (CMF)](http://cmf.symfony.com/)
and licensed under the [MIT License](LICENSE).

The Foo Bundle allows you to add Foo functionality to your project. For example,
if there isn't enough fooness in your application, the Foo Bundle will provide
this missing functionality.

If you are using Bar, then there is an optional Foo Bar integration.


## Requirements

* Symfony 2.x
* [CoreBundle](https://github.com/symfony-cmf/CoreBundle)


## Installation

Add a requirement for ```symfony-cmf/foo-bundle``` to your
composer.json and instantiate the bundle in your `AppKernel.php`:

    new Symfony\Cmf\Bundle\FooBundle\CmfFooBundle()

You must configure the `bar` value in order to use this bundle:

```
cmf_foo:
    bar: some-value
```

For other configuration, see:

`php app/console config:dump-reference cmf_foo`


## Next steps

See the following documentation:

* [FooBundle documentation](http://symfony.com/doc/master/cmf/bundles/foo/index.html) - reference for this bundle
* [All Symfony CMF documentation](http://symfony.com/doc/master/cmf/index.html) - complete Symfony CMF reference
* [Symfony CMF Website](http://cmf.symfony.com/) - introduction, live demo, support and community links


## Contributing

Pull requests are welcome. Please see our [CONTRIBUTING](https://github.com/symfony-cmf/symfony-cmf/blob/master/CONTRIBUTING.md) guide.

Unit and/or functional tests exist for this bundle. You can run the tests with
```phpunit -c .``` in the root directory.


## Authors

* Cool Dude (cd)
* Other Dude (od)
* [And others](https://github.com/symfony-cmf/FooBundle/contributors)
