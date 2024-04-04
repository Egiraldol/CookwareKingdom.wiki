Laravel Pint is a PHP code style fixer that has been developed for those who prefer minimalism in their coding. Pint is built on top of PHP-CS-Fixer, which ensures that your code style remains organized and consistent.By default, Pint does not require any configuration and will fix code style issues in your code by following Laravel's opinionated coding style.

# When to run?

Laravel Pint should always be used before committing to any branch regardless of how good you think your code is.

# Installation:

    composer require laravel/pint --dev

# Runing Pint:

    ./vendor/bin/pint

## Test only:

    ./vendor/bin/pint --test

## Specific files/directories:

    ./vendor/bin/pint app/Models

or

    ./vendor/bin/pint app/Models/User.php

## Detailed changes:

    ./vendor/bin/pint -v

## Uncommited changes only:

    ./vendor/bin/pint --dirty

# Source:

[Laravel Pint](https://laravel.com/docs/11.x/releases)