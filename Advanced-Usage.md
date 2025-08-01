# Advanced Usage

This guide covers all available fields and advanced features of php-vcard.

## All Available Fields

### Personal Information

```php
$vcard = new VCard();

// Name (required)
$vcard->addName('Tyrion', 'Lannister');

// Title/Job
$vcard->addTitle('Hand of the Queen');

// Organization with optional department
$vcard->addOrganization('House Lannister', 'Casterly Rock');

// Birthday (YYYY-MM-DD format)
$vcard->addBirthday('1978-06-11');
```

### Contact Information

```php
// Email
$vcard->addEmail('tyrion@lannister.com');

// Phone
$vcard->addPhone('+1-555-LANNISTER');

// Address
$vcard->addAddress(
    'The Rock',           // Street
    'Lannisport',        // City
    'Westerlands',       // State/Province
    '12345',             // Postal Code
    'Westeros'           // Country
);

// Website
$vcard->addUrl('https://house-lannister.com');
```

### Additional Fields

```php
// Photo (URL to image)
$vcard->addPhoto('https://example.com/tyrion.jpg');

// Notes
$vcard->addNote('A Lannister always pays his debts. Drinks and knows things.');

// Custom fields (X-prefixed)
$vcard->addCustom('X-NICKNAME', 'The Imp');
$vcard->addCustom('X-HOUSE', 'Lannister');
$vcard->addCustom('X-MOTTO', 'Hear Me Roar');
```

## Complete Example

```php
use Rumenx\PhpVcard\VCard;

$vcard = (new VCard())
    ->addName('Tyrion', 'Lannister')
    ->addTitle('Hand of the Queen')
    ->addOrganization('House Lannister', 'Casterly Rock')
    ->addEmail('tyrion@lannister.com')
    ->addPhone('+1-555-LANNISTER')
    ->addAddress('The Rock', 'Lannisport', 'Westerlands', '12345', 'Westeros')
    ->addUrl('https://house-lannister.com')
    ->addBirthday('1978-06-11')
    ->addPhoto('https://example.com/tyrion.jpg')
    ->addNote('A Lannister always pays his debts.')
    ->addCustom('X-NICKNAME', 'The Imp')
    ->addCustom('X-HOUSE', 'Lannister');

// Save to file
$vcard->saveToFile('tyrion_lannister.vcf');
```

## vCard Output

The above example generates:

```vcf
BEGIN:VCARD
VERSION:3.0
N:Lannister;Tyrion
FN:Tyrion Lannister
TITLE:Hand of the Queen
ORG:House Lannister;Casterly Rock
EMAIL:tyrion@lannister.com
TEL:+1-555-LANNISTER
ADR:;;The Rock;Lannisport;Westerlands;12345;Westeros
URL:https://house-lannister.com
BDAY:1978-06-11
PHOTO:https://example.com/tyrion.jpg
NOTE:A Lannister always pays his debts.
X-NICKNAME:The Imp
X-HOUSE:Lannister
END:VCARD
```

## Method Reference

| Method | Parameters | Description |
|--------|------------|-------------|
| `addName()` | `firstName`, `lastName` | Sets the contact's name (required) |
| `addEmail()` | `email` | Adds email address |
| `addPhone()` | `phone` | Adds phone number |
| `addAddress()` | `street`, `city`, `state`, `zip`, `country` | Adds postal address |
| `addOrganization()` | `organization`, `unit?` | Adds company/organization |
| `addTitle()` | `title` | Adds job title |
| `addUrl()` | `url` | Adds website URL |
| `addBirthday()` | `date` | Adds birthday (YYYY-MM-DD) |
| `addPhoto()` | `url` | Adds photo URL |
| `addNote()` | `note` | Adds notes/description |
| `addCustom()` | `key`, `value` | Adds custom field |
| `toString()` | - | Returns vCard as string |
| `saveToFile()` | `filename` | Saves vCard to file |

## Next Steps

- [Framework Integration](Framework-Integration) - Use with Laravel, Symfony, etc.
- [vCard Specification](VCard-Specification) - Understanding the format
- [API Reference](API-Reference) - Complete documentation
