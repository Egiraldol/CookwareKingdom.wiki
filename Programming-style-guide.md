## Installation:

    composer require laravel/pint --dev

## Runing Pint:

    ./vendor/bin/pint

# Test only:

    ./vendor/bin/pint --test

# Specific files/directories:

    ./vendor/bin/pint app/Models

or

    ./vendor/bin/pint app/Models/User.php

# Detailed changes:

    ./vendor/bin/pint -v

# Uncommited changes only:

    ./vendor/bin/pint --dirty

