# Typed Input

[![Type Coverage](https://shepherd.dev/github/michaelpetri/typed-input/coverage.svg)](https://shepherd.dev/github/michaelpetri/typed-input)
[![Latest Stable Version](https://poser.pugx.org/michaelpetri/typed-input/v)](//packagist.org/packages/michaelpetri/typed-input)
[![License](https://poser.pugx.org/michaelpetri/typed-input/license)](//packagist.org/packages/michaelpetri/typed-input)

## Maintainer Wanted

I haven't actively worked with PHP for several years, so I can only provide limited maintenance for this package. If you use `typed-input` and would like to help maintain it (or take over maintainership), feel free to open an issue or reach out — I'd really appreciate it!

## Installation

```shell
composer require michaelpetri/typed-input 
```

## Usage

```php
$typedInput = TypedInput::fromInput($input);

echo $typedInput->getOption('my-option')->asNonEmptyString();
echo $typedInput->getArgument('my-argument')->asInteger();
```

## Available methods

* `asBoolean`
* `asBooleanOrNull`
* `asInteger`
* `asIntegerOrNull`
* `asPositiveInteger`
* `asPositiveIntegerOrNull`
* `asNaturalInteger`
* `asNaturalIntegerOrNull`
* `asString`
* `asStringOrNull`
* `asNonEmptyString`
* `asNonEmptyStringOrNull`
* `asNonEmptyStrings`
* `asDateTimeImmutable`
