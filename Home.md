# 👤 php-vcard

Generate a vCard 3.0 file from PHP 8.3 or newer. Each contact field stores one value: a second call replaces the first.

## Quick Start

```php
use Rumenx\PhpVcard\VCard;

$vcard = new VCard();
$vcard->addName('Jon', 'Snow')
      ->addEmail('jon@example.com')
      ->addPhone('+1234567890');

echo $vcard->toString();
```

## 📚 Documentation

### 🚀 Getting started
- 📦 **[Installation](Installation)** — Composer and PHP 8.3
- 🧩 **[Basic Usage](Basic-Usage)** — Name, email, and phone
- ⚡ **[Quick Examples](Quick-Examples)** — Short snippets

### ✨ Use it
- 🔧 **[Advanced Usage](Advanced-Usage)** — The rest of the fields
- 🔌 **[Frameworks](Framework-Integration)** — Laravel and Symfony responses
- 📘 **[vCard Specification](VCard-Specification)** — What the file contains
- 📚 **[API Reference](API-Reference)** — Method signatures

### 🛠️ Project
- 🧪 **[Testing](Testing-Guide)** — Pest, PHPStan, and PHPCS
- 🤝 **[Contributing](Contributing)** — How to send a change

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
