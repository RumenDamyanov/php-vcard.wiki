# API Reference

Complete documentation of all VCard class methods and their parameters.

## Constructor

### `new VCard()`

Creates a new VCard instance.

```php
$vcard = new VCard();
```

**Returns:** `VCard` instance for method chaining

---

## Name Methods

### `addName(string $first, string $last, string $middle = '', string $prefix = '', string $suffix = '')`

Sets the contact's name. This is typically the first method called.

**Parameters:**
- `$first` (string, required) - First name
- `$last` (string, required) - Last name
- `$middle` (string, optional) - Middle name or initial
- `$prefix` (string, optional) - Name prefix (Mr., Dr., etc.)
- `$suffix` (string, optional) - Name suffix (Jr., Sr., III, etc.)

**Example:**
```php
$vcard->addName('John', 'Doe', 'Michael', 'Dr.', 'Jr.');
```

**Returns:** `VCard` instance for method chaining

---

## Contact Methods

### `addEmail(string $email, string $type = 'INTERNET')`

Adds an email address to the contact.

**Parameters:**
- `$email` (string, required) - Email address
- `$type` (string, optional) - Email type. Valid values:
  - `'INTERNET'` (default) - Standard internet email
  - `'HOME'` - Personal email
  - `'WORK'` - Work email

**Example:**
```php
$vcard->addEmail('john@example.com', 'WORK');
$vcard->addEmail('john.personal@gmail.com', 'HOME');
```

**Returns:** `VCard` instance for method chaining

### `addPhone(string $number, string $type = 'VOICE')`

Adds a phone number to the contact.

**Parameters:**
- `$number` (string, required) - Phone number (any format)
- `$type` (string, optional) - Phone type. Valid values:
  - `'VOICE'` (default) - Standard voice line
  - `'HOME'` - Home phone
  - `'WORK'` - Work phone
  - `'CELL'` - Mobile/cell phone
  - `'FAX'` - Fax number

**Example:**
```php
$vcard->addPhone('+1-555-123-4567', 'WORK');
$vcard->addPhone('555.987.6543', 'CELL');
```

**Returns:** `VCard` instance for method chaining

### `addUrl(string $url, string $type = 'WORK')`

Adds a website URL to the contact.

**Parameters:**
- `$url` (string, required) - Website URL (include http/https)
- `$type` (string, optional) - URL type. Valid values:
  - `'WORK'` (default) - Business website
  - `'HOME'` - Personal website

**Example:**
```php
$vcard->addUrl('https://company.com', 'WORK');
$vcard->addUrl('https://johnpersonal.com', 'HOME');
```

**Returns:** `VCard` instance for method chaining

---

## Professional Methods

### `addOrganization(string $name, string $unit = '')`

Sets the contact's organization/company information.

**Parameters:**
- `$name` (string, required) - Company or organization name
- `$unit` (string, optional) - Department, division, or unit

**Example:**
```php
$vcard->addOrganization('Tech Corp', 'Engineering');
$vcard->addOrganization('Freelance'); // No department
```

**Returns:** `VCard` instance for method chaining

### `addTitle(string $title)`

Sets the contact's job title or role.

**Parameters:**
- `$title` (string, required) - Job title or professional role

**Example:**
```php
$vcard->addTitle('Senior Software Engineer');
$vcard->addTitle('Marketing Director');
```

**Returns:** `VCard` instance for method chaining

---

## Address Methods

### `addAddress(string $street, string $city, string $region, string $postal, string $country, string $type = 'HOME')`

Adds a physical address to the contact.

**Parameters:**
- `$street` (string, required) - Street address (number and street name)
- `$city` (string, required) - City name
- `$region` (string, required) - State, province, or region
- `$postal` (string, required) - ZIP code or postal code
- `$country` (string, required) - Country name
- `$type` (string, optional) - Address type. Valid values:
  - `'HOME'` (default) - Home address
  - `'WORK'` - Work address

**Example:**
```php
$vcard->addAddress('123 Main St', 'San Francisco', 'CA', '94105', 'USA', 'WORK');
$vcard->addAddress('456 Oak Ave', 'Portland', 'OR', '97201', 'USA', 'HOME');
```

**Returns:** `VCard` instance for method chaining

---

## Personal Methods

### `addBirthday(string $date)`

Sets the contact's birthday.

**Parameters:**
- `$date` (string, required) - Birthday in YYYY-MM-DD format

**Example:**
```php
$vcard->addBirthday('1985-06-15');
$vcard->addBirthday('1990-12-03');
```

**Returns:** `VCard` instance for method chaining

### `addNote(string $note)`

Adds a text note or comment about the contact.

**Parameters:**
- `$note` (string, required) - Note text (can be multi-line)

**Example:**
```php
$vcard->addNote('Met at tech conference 2024');
$vcard->addNote('Prefers email communication\nExpert in PHP development');
```

**Returns:** `VCard` instance for method chaining

### `addPhoto(string $url)`

Adds a photo URL to the contact.

**Parameters:**
- `$url` (string, required) - URL to photo image

**Example:**
```php
$vcard->addPhoto('https://example.com/photos/john.jpg');
$vcard->addPhoto('https://avatar.service.com/user123.png');
```

**Returns:** `VCard` instance for method chaining

---

## Custom Methods

### `addCustom(string $field, string $value)`

Adds a custom field to the vCard. Useful for non-standard fields.

**Parameters:**
- `$field` (string, required) - Custom field name (should start with 'X-')
- `$value` (string, required) - Field value

**Example:**
```php
$vcard->addCustom('X-TWITTER', '@johndoe');
$vcard->addCustom('X-LINKEDIN', 'https://linkedin.com/in/johndoe');
$vcard->addCustom('X-EMPLOYEE-ID', 'EMP-12345');
```

**Returns:** `VCard` instance for method chaining

---

## Output Methods

### `toString()`

Generates the complete vCard as a string in vCard 3.0 format.

**Parameters:** None

**Example:**
```php
$vcardString = $vcard->toString();
echo $vcardString; // Outputs the complete vCard
```

**Returns:** `string` - Complete vCard content

### `saveToFile(string $filename)`

Saves the vCard to a file on the filesystem.

**Parameters:**
- `$filename` (string, required) - Path and filename to save to

**Example:**
```php
$vcard->saveToFile('/path/to/contact.vcf');
$vcard->saveToFile('storage/vcards/john-doe.vcf');
```

**Returns:** `bool` - `true` on success, `false` on failure

**Throws:** May throw exceptions if file cannot be written

---

## Method Chaining

All methods (except `toString()` and `saveToFile()`) return the VCard instance, allowing for fluent method chaining:

```php
$vcard = (new VCard())
    ->addName('John', 'Doe')
    ->addEmail('john@example.com')
    ->addPhone('+1234567890')
    ->addOrganization('Tech Corp')
    ->addTitle('Developer');

echo $vcard->toString();
```

## vCard 3.0 Format

The generated vCard follows the vCard 3.0 specification (RFC 2426) and includes:

- `BEGIN:VCARD` / `END:VCARD` wrapper
- `VERSION:3.0` declaration
- Proper field formatting and escaping
- UTF-8 character encoding support
- Standard field names and types

## Compatibility

Generated vCard files are compatible with:

- **Apple Contacts** (macOS, iOS)
- **Google Contacts** (Gmail, Android)
- **Microsoft Outlook** (Windows, macOS, Web)
- **Thunderbird** (Windows, macOS, Linux)
- **Most contact management applications**

## Next Steps

- [Quick Examples](Quick-Examples) - Ready-to-use code snippets
- [Advanced Usage](Advanced-Usage) - Complex examples and patterns
- [vCard Specification](VCard-Specification) - Understanding the format
