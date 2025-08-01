# Installation

Installing php-vcard is simple with Composer.

## Requirements

- PHP 8.3 or higher
- Composer

## Install via Composer

```bash
composer require rumenx/php-vcard
```

## Verify Installation

Create a simple test file to verify the installation:

```php
<?php
require_once 'vendor/autoload.php';

use Rumenx\PhpVcard\VCard;

$vcard = new VCard();
$vcard->addName('Test', 'User');

echo $vcard->toString();
```

This should output a valid vCard:

```
BEGIN:VCARD
VERSION:3.0
N:User;Test
FN:Test User
END:VCARD
```

## Next Steps

- [Basic Usage](Basic-Usage) - Learn the fundamentals
- [Quick Examples](Quick-Examples) - Copy-paste examples
