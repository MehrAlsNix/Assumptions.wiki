# Composer

## cli

```
$ composer require --dev mehr-als-nix/assumptions:1.0.*
```

## manual

Add a dependency on `mehr-als-nix/assumptions` to your project's `composer.json` file.

Here is a minimal example of a manually created `composer.json` file that just defines a development-time dependency on Assumptions 1.0:

```
{
    "require-dev": {
        "mehr-als-nix/assumptions": "1.0.*"
    }
}
```

## global

For a system-wide installation of Composer, simply run:

```
$ composer global require "mehr-als-nix/assumptions=1.0.*"
```
