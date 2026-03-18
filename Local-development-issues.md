# Problem with uploading images to the Media library or at /media/add/image

Comes from the image_effects module and a library that uses dgettext.

* https://github.com/shivammathur/homebrew-php/issues/1862

* https://github.com/Homebrew/homebrew-core/issues/137431


Temp change to "fix" the problem:

vendor/lsolesen/pel/src/Pel.php 
or
vendor/fileeye/pel/src/Pel.php

```php
self::$hasdgetext = false;//function_exists('dgettext');
```