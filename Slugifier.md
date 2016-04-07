We miss a PSR for slugifiers. In the meantime, we created https://github.com/symfony-cmf/slugifier-api/ to have a general interface for slugifiers.

Slugifier implementations
=========================

 * **bacon/bacon-string-utils**: https://github.com/Bacon/BaconStringUtils/blob/master/src/BaconStringUtils/Slugifier.php
    * Signature: `public function slugify($string)`
    * Always returns a string
    * Unicode handling
    * Doesn't throw exceptions
 * **ddd/slug**: https://github.com/ddd-php/Slug/blob/master/Infra/SlugGenerator/DefaultSlugGenerator.php#L45
   * Signature: `public function slugify(array $fieldValues, array $options = array())`
   * Always returns a string
   * No special handling of special strings
   * Doesn't throw Exceptions
 * **cocur/slugify**: https://github.com/cocur/slugify/blob/master/src/Cocur/Slugify/Slugify.php
   * Signature: `public function slugify($string, $separator = '-')`
   * Always returns a string
   * No special handling of special strings
   * Doesn't throw Exceptions
 * **bergie/midgardmvh_helper_urlize**: https://github.com/bergie/midgardmvc_helper_urlize
   * Signature: `public static function string($string, $replacer = '_')`
   * On empty string returns "n-a"
   * No exceptions
 * **gedmo/doctrine-extensions**: https://github.com/l3pp4rd/DoctrineExtensions/blob/master/lib/Gedmo/Sluggable/Util/Urlizer.php
   * Signature: `public static function urlize($text, $separator = '-')`
   * Always returns a string, no special handling of empty strings
 * **aferrandini/urlizer**: https://github.com/aferrandini/urlizer
   * Same code as doctrine-extensions.
 * **kervinbrun/slug.php**: https://github.com/kevinlebrun/slug.php/blob/master/lib/Slug/Slugifier.php
   * Signature: `public function slugify($string)`
   * No special handling of empty strings
   * Always returns a string.
 * **jbroadway/urlify**: https://github.com/jbroadway/urlify
   * Signature: `public static function filter($text, $length = 60, $language = "")`
   * Always returns a string
   * No special handling of empty strings
   * No exceptions
 * **fpn/tag-bundle**: https://github.com/FabienPennequin/FPNTagBundle/tree/master/Util
   * Signature: `public function slugify($name)`
   * Always returns a string
   * No special handling of empty strings
   * No exceptions