# Class wide

Inside setUpBeforeClass:
```
<?php

namespace MehrAlsNix\Example\Tests;

use PHPUnit_Framework_TestCase as TestCase;

class ImplementationTest extends TestCase
{
    public static function setUpBeforeClass()
    {
        assumePhpVersion('5.6');
    }

    // ...

}
```
Or even inside a custom @beforeClass annotated method:
```
    // ...

    /**
     * @beforeClass
     */
    public static function setUpSomethingOther()
    {
        assumePhpVersion('5.6');
    }

    // ...
```

Assume that at least php 5.6 is given, before any test methods in a test class are run.
