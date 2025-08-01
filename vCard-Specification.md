# vCard Specification

Understanding the vCard 3.0 format and how php-vcard implements it.

## What is vCard?

vCard (Virtual Contact File) is a file format standard for electronic business cards. vCards are often attached to e-mail messages, but can be exchanged in other ways, such as on the World Wide Web or instant messaging.

## vCard 3.0 Format

php-vcard generates vCard files in the **vCard 3.0 format** (RFC 2426), which is the most widely supported version across contact management applications.

### Basic Structure

Every vCard file follows this structure:

```text
BEGIN:VCARD
VERSION:3.0
[contact fields]
END:VCARD
```

### Example Output

Here's what a complete vCard looks like:

```text
BEGIN:VCARD
VERSION:3.0
FN:John Michael Doe
N:Doe;John;Michael;;
EMAIL;TYPE=INTERNET:john@example.com
TEL;TYPE=WORK:+1234567890
ORG:Tech Corp;Engineering
TITLE:Senior Developer
URL;TYPE=WORK:https://techcorp.com
ADR;TYPE=WORK:;;123 Tech St;San Francisco;CA;94105;USA
BDAY:1985-06-15
NOTE:Met at conference 2024
PHOTO:https://example.com/photo.jpg
X-TWITTER:@johndoe
END:VCARD
```

## Supported Fields

### Core Fields

| Field | Description | php-vcard Method |
|-------|-------------|------------------|
| `FN` | Formatted Name (display name) | Automatically generated from `addName()` |
| `N` | Structured Name | `addName($first, $last, $middle, $prefix, $suffix)` |
| `EMAIL` | Email Address | `addEmail($email, $type)` |
| `TEL` | Telephone Number | `addPhone($number, $type)` |
| `URL` | Website URL | `addUrl($url, $type)` |

### Professional Fields

| Field | Description | php-vcard Method |
|-------|-------------|------------------|
| `ORG` | Organization | `addOrganization($name, $unit)` |
| `TITLE` | Job Title | `addTitle($title)` |

### Address Field

| Field | Description | php-vcard Method |
|-------|-------------|------------------|
| `ADR` | Postal Address | `addAddress($street, $city, $region, $postal, $country, $type)` |

### Personal Fields

| Field | Description | php-vcard Method |
|-------|-------------|------------------|
| `BDAY` | Birthday | `addBirthday($date)` |
| `NOTE` | Note/Comment | `addNote($note)` |
| `PHOTO` | Photo URL | `addPhoto($url)` |

### Custom Fields

| Field | Description | php-vcard Method |
|-------|-------------|------------------|
| `X-*` | Custom Extensions | `addCustom($field, $value)` |

## Field Types and Parameters

### Email Types

- `INTERNET` - Standard internet email (default)
- `HOME` - Personal email address
- `WORK` - Business email address

### Phone Types

- `VOICE` - Standard voice line (default)
- `HOME` - Home phone number
- `WORK` - Work phone number
- `CELL` - Mobile/cellular phone
- `FAX` - Fax number

### URL Types

- `WORK` - Business website (default)
- `HOME` - Personal website

### Address Types

- `HOME` - Home address (default)
- `WORK` - Work address

## Character Encoding

vCard 3.0 uses **UTF-8 encoding** by default, which means it supports:

- International characters (é, ñ, ü, etc.)
- Emoji and symbols
- Various alphabets (Cyrillic, Arabic, Chinese, etc.)

php-vcard automatically handles UTF-8 encoding for all text fields.

## Text Escaping

Special characters in vCard fields are automatically escaped:

- Commas (`,`) → `\,`
- Semicolons (`;`) → `\;`
- Backslashes (`\`) → `\\`
- Newlines (`\n`) → `\n`

php-vcard handles this escaping automatically.

## Compatibility Matrix

| Application | vCard 3.0 Support | Notes |
|-------------|-------------------|-------|
| **Apple Contacts** | ✅ Full | macOS, iOS |
| **Google Contacts** | ✅ Full | Gmail, Android |
| **Microsoft Outlook** | ✅ Full | Windows, macOS, Web |
| **Thunderbird** | ✅ Full | Cross-platform |
| **Yahoo Contacts** | ✅ Full | Web interface |
| **Samsung Contacts** | ✅ Full | Android devices |
| **Windows Contacts** | ✅ Full | Windows 10/11 |

## Best Practices

### Required Fields

While vCard 3.0 is flexible, these fields are recommended for maximum compatibility:

```php
$vcard = (new VCard())
    ->addName('John', 'Doe')        // Required for proper display
    ->addEmail('john@example.com'); // Most contact apps expect this
```

### Phone Number Formatting

vCard accepts any phone number format, but these are recommended:

```php
// International format (recommended)
$vcard->addPhone('+1-555-123-4567');

// Alternative formats (also supported)
$vcard->addPhone('(555) 123-4567');
$vcard->addPhone('555.123.4567');
$vcard->addPhone('5551234567');
```

### Multiple Fields

You can add multiple instances of the same field type:

```php
$vcard = (new VCard())
    ->addName('John', 'Doe')
    ->addEmail('john@work.com', 'WORK')     // Work email
    ->addEmail('john@personal.com', 'HOME') // Personal email
    ->addPhone('+1-555-123-4567', 'WORK')   // Work phone
    ->addPhone('+1-555-987-6543', 'CELL');  // Mobile phone
```

### Address Formatting

For maximum compatibility, provide complete address information:

```php
$vcard->addAddress(
    '123 Main Street',  // Street
    'San Francisco',    // City
    'CA',              // State/Region
    '94105',           // ZIP/Postal
    'USA',             // Country
    'WORK'             // Type
);
```

## Custom Extensions

vCard supports custom fields using the `X-` prefix:

```php
$vcard = (new VCard())
    ->addCustom('X-TWITTER', '@username')
    ->addCustom('X-LINKEDIN', 'https://linkedin.com/in/username')
    ->addCustom('X-EMPLOYEE-ID', 'EMP-12345')
    ->addCustom('X-DEPARTMENT', 'Engineering');
```

## File Extensions

vCard files typically use these extensions:

- `.vcf` - Most common (vCard File)
- `.vcard` - Alternative
- `.contact` - Less common

We recommend using `.vcf` for maximum compatibility.

## MIME Types

For web applications, use these MIME types:

- **Primary:** `text/vcard`
- **Alternative:** `text/x-vcard`

Example:

```php
header('Content-Type: text/vcard');
header('Content-Disposition: attachment; filename="contact.vcf"');
echo $vcard->toString();
```

## Limitations

### vCard 3.0 Limitations

- No support for instant messaging addresses
- Limited photo embedding (URLs only)
- No social media fields (use custom X- fields)

### php-vcard Specific

- Generates vCard 3.0 only (not 2.1 or 4.0)
- Photo support via URL only (no embedded base64)
- No encryption or security features

## Technical References

- **RFC 2426** - vCard MIME Directory Profile
- **RFC 2425** - MIME Content-Type for Directory Information
- **Wikipedia** - [vCard Format](https://en.wikipedia.org/wiki/VCard)

## Next Steps

- [API Reference](API-Reference) - Complete method documentation
- [Quick Examples](Quick-Examples) - Ready-to-use code snippets
- [Advanced Usage](Advanced-Usage) - Complex examples and patterns
