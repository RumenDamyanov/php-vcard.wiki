# Basic Usage

This guide covers the fundamental usage of php-vcard for creating simple contact cards.

## Creating Your First vCard

```php
use Rumenx\PhpVcard\VCard;

$vcard = new VCard();
$vcard->addName('Jon', 'Snow');
$vcard->addEmail('jon@winterfell.com');
$vcard->addPhone('+1-555-NORTH');

// Get as string
$vcardContent = $vcard->toString();

// Or save to file
$vcard->saveToFile('jon_snow.vcf');
```

## Method Chaining

All `add*` methods return the VCard instance, allowing for fluent method chaining:

```php
$vcard = (new VCard())
    ->addName('Arya', 'Stark')
    ->addEmail('arya@braavos.com')
    ->addPhone('+1-555-FACELESS')
    ->addAddress('House of Black and White', 'Braavos', 'Free Cities', '00000', 'Essos');
```

## Essential Fields

### Name (Required)
```php
$vcard->addName('FirstName', 'LastName');
```

### Email
```php
$vcard->addEmail('user@example.com');
```

### Phone
```php
$vcard->addPhone('+1234567890');
// or with formatting
$vcard->addPhone('+1-555-123-4567');
```

### Address
```php
$vcard->addAddress(
    '123 Main Street',  // Street
    'Anytown',          // City
    'CA',               // State
    '12345',            // ZIP
    'USA'               // Country
);
```

## Output Options

### As String
```php
$content = $vcard->toString();
echo $content;
```

### Save to File
```php
$vcard->saveToFile('contact.vcf');
```

### In Web Response (Laravel Example)
```php
return response($vcard->toString(), 200, [
    'Content-Type' => 'text/vcard',
    'Content-Disposition' => 'attachment; filename="contact.vcf"'
]);
```

## Next Steps

- [Advanced Usage](Advanced-Usage) - Learn about all available fields
- [Framework Integration](Framework-Integration) - Use with Laravel, Symfony, etc.
- [Quick Examples](Quick-Examples) - More copy-paste examples
