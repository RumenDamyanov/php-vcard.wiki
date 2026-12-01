# php-vcard Wiki

Welcome to the php-vcard documentation! This package provides a simple, framework-agnostic way to generate vCard files compatible with all major contact managers.

## Quick Start

```php
use Rumenx\PhpVcard\VCard;

$vcard = new VCard();
$vcard->addName('Jon', 'Snow')
      ->addEmail('jon@example.com')
      ->addPhone('+1234567890');

echo $vcard->toString();
```

## Documentation Sections

### Getting Started
- [Installation](Installation) - How to install via Composer
- [Basic Usage](Basic-Usage) - Simple examples to get you started
- [Quick Examples](Quick-Examples) - Copy-paste examples for common use cases

### Advanced Topics
- [Advanced Usage](Advanced-Usage) - All available fields and methods
- [Framework Integration](Framework-Integration) - Laravel, Symfony, and other frameworks
- [vCard Specification](VCard-Specification) - Understanding the vCard format

### Development

- [Contributing](Contributing) - How to contribute to the project
- [Testing Guide](Testing-Guide) - Running tests and maintaining quality
- [API Reference](API-Reference) - Complete method documentation

## Key Features

✅ **Framework Agnostic** - Works with any PHP framework or plain PHP
✅ **Simple API** - Intuitive method chaining for easy use
✅ **Full vCard Support** - All common and advanced vCard fields
✅ **100% Test Coverage** - Thoroughly tested and reliable
✅ **Modern PHP** - Requires PHP 8.3+ with proper type hints

## Need Help?

- Check the [Basic Usage](Basic-Usage) guide for common scenarios
- See [Quick Examples](Quick-Examples) for copy-paste code
- View [API Reference](API-Reference) for complete method documentation
- [Report issues](https://github.com/RumenDamyanov/php-vcard/issues) on GitHub

---

**Next:** Start with [Installation](Installation) or jump to [Basic Usage](Basic-Usage)
