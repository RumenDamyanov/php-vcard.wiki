# Testing Guide

Learn how to test vCard generation and ensure your implementation works correctly.

## Running Tests

### Prerequisites

Ensure you have the development dependencies installed:

```bash
composer install
```

### Running the Test Suite

```bash
# Run all tests
composer test

# Run tests with coverage
composer test:coverage

# Run tests with verbose output
./vendor/bin/pest --verbose

# Run specific test file
./vendor/bin/pest tests/Unit/VCardTest.php
```

### Static Analysis

```bash
# Run PHPStan analysis
composer analyse

# Run PHP CS Fixer (check only)
composer format:check

# Run PHP CS Fixer (fix issues)
composer format
```

## Test Coverage

The package maintains **100% test coverage** across all methods and scenarios.

### Coverage Report

```bash
# Generate HTML coverage report
composer test:coverage

# Open coverage report
open coverage/index.html
```

## Writing Your Own Tests

### Basic Test Example

```php
use Pest\TestCase;
use Rumenx\PhpVcard\VCard;

it('can create a basic vcard', function () {
    $vcard = (new VCard())
        ->addName('John', 'Doe')
        ->addEmail('john@example.com');

    $output = $vcard->toString();

    expect($output)->toContain('BEGIN:VCARD');
    expect($output)->toContain('VERSION:3.0');
    expect($output)->toContain('FN:John Doe');
    expect($output)->toContain('EMAIL;TYPE=INTERNET:john@example.com');
    expect($output)->toContain('END:VCARD');
});
```

### Testing with PHPUnit

```php
use PHPUnit\Framework\TestCase;
use Rumenx\PhpVcard\VCard;

class VCardGenerationTest extends TestCase
{
    public function testBasicVCardCreation()
    {
        $vcard = (new VCard())
            ->addName('Jane', 'Smith')
            ->addEmail('jane@example.com')
            ->addPhone('+1234567890');

        $output = $vcard->toString();

        $this->assertStringContainsString('FN:Jane Smith', $output);
        $this->assertStringContainsString('EMAIL;TYPE=INTERNET:jane@example.com', $output);
        $this->assertStringContainsString('TEL;TYPE=VOICE:+1234567890', $output);
    }

    public function testFileOutput()
    {
        $filename = tempnam(sys_get_temp_dir(), 'vcard_test');

        $vcard = (new VCard())
            ->addName('Test', 'User')
            ->addEmail('test@example.com');

        $result = $vcard->saveToFile($filename);

        $this->assertTrue($result);
        $this->assertFileExists($filename);

        $content = file_get_contents($filename);
        $this->assertStringContainsString('FN:Test User', $content);

        unlink($filename);
    }
}
```

## Testing HTTP Responses

### Laravel Testing

```php
use Tests\TestCase;
use App\Models\User;
use Rumenx\PhpVcard\VCard;

class VCardControllerTest extends TestCase
{
    public function test_user_vcard_download()
    {
        $user = User::factory()->create([
            'first_name' => 'John',
            'last_name' => 'Doe',
            'email' => 'john@example.com',
        ]);

        $response = $this->get("/contact/{$user->id}/vcard");

        $response->assertStatus(200)
                ->assertHeader('Content-Type', 'text/vcard')
                ->assertHeader('Content-Disposition', 'attachment; filename="John Doe.vcf"');

        $content = $response->getContent();
        $this->assertStringContainsString('FN:John Doe', $content);
        $this->assertStringContainsString('EMAIL;TYPE=INTERNET:john@example.com', $content);
    }
}
```

### Symfony Testing

```php
use Symfony\Bundle\FrameworkBundle\Test\WebTestCase;

class ContactControllerTest extends WebTestCase
{
    public function testVCardDownload()
    {
        $client = static::createClient();

        $client->request('GET', '/contact/1/vcard');

        $this->assertResponseIsSuccessful();
        $this->assertResponseHeaderSame('Content-Type', 'text/vcard');

        $content = $client->getResponse()->getContent();
        $this->assertStringContainsString('BEGIN:VCARD', $content);
        $this->assertStringContainsString('VERSION:3.0', $content);
        $this->assertStringContainsString('END:VCARD', $content);
    }
}
```

## Validation Testing

### Field Validation

```php
it('handles special characters correctly', function () {
    $vcard = (new VCard())
        ->addName('José', 'García')
        ->addNote('Special chars: ,;\\n');

    $output = $vcard->toString();

    expect($output)->toContain('FN:José García');
    expect($output)->toContain('NOTE:Special chars: \\,\\;\\n');
});

it('handles empty values gracefully', function () {
    $vcard = (new VCard())
        ->addName('', 'Doe')  // Empty first name
        ->addEmail('test@example.com');

    $output = $vcard->toString();

    expect($output)->toContain('FN: Doe');
    expect($output)->toContain('N:Doe;;;;');
});
```

### File System Testing

```php
it('creates directories when saving to nested path', function () {
    $tempDir = sys_get_temp_dir() . '/vcard_test_' . uniqid();
    $filename = $tempDir . '/subdir/test.vcf';

    $vcard = (new VCard())
        ->addName('Test', 'User')
        ->addEmail('test@example.com');

    $result = $vcard->saveToFile($filename);

    expect($result)->toBeTrue();
    expect($filename)->toBeFile();

    // Cleanup
    unlink($filename);
    rmdir(dirname($filename));
    rmdir($tempDir);
});
```

## Performance Testing

### Memory Usage

```php
it('handles large datasets efficiently', function () {
    $startMemory = memory_get_usage();

    // Generate 1000 vCards
    for ($i = 0; $i < 1000; $i++) {
        $vcard = (new VCard())
            ->addName("User{$i}", 'Test')
            ->addEmail("user{$i}@example.com")
            ->addPhone("+123456{$i}")
            ->toString();
    }

    $endMemory = memory_get_usage();
    $memoryUsed = $endMemory - $startMemory;

    // Should use less than 10MB for 1000 vCards
    expect($memoryUsed)->toBeLessThan(10 * 1024 * 1024);
});
```

### Output Size Testing

```php
it('generates appropriately sized output', function () {
    $vcard = (new VCard())
        ->addName('John', 'Doe')
        ->addEmail('john@example.com')
        ->addPhone('+1234567890')
        ->addOrganization('Company')
        ->addTitle('Developer');

    $output = $vcard->toString();

    // Basic vCard should be under 1KB
    expect(strlen($output))->toBeLessThan(1024);

    // But should contain meaningful content
    expect(strlen($output))->toBeGreaterThan(100);
});
```

## Integration Testing

### Database Integration

```php
it('works with database records', function () {
    // Mock database record
    $userData = [
        'first_name' => 'Alice',
        'last_name' => 'Johnson',
        'email' => 'alice@example.com',
        'phone' => '+1555123456',
        'company' => 'Tech Corp',
        'title' => 'Engineer'
    ];

    $vcard = (new VCard())
        ->addName($userData['first_name'], $userData['last_name'])
        ->addEmail($userData['email'])
        ->addPhone($userData['phone'])
        ->addOrganization($userData['company'])
        ->addTitle($userData['title']);

    $output = $vcard->toString();

    expect($output)->toContain('FN:Alice Johnson');
    expect($output)->toContain('ORG:Tech Corp');
    expect($output)->toContain('TITLE:Engineer');
});
```

## Test Utilities

### Helper Functions

```php
function createTestVCard(): VCard
{
    return (new VCard())
        ->addName('Test', 'User')
        ->addEmail('test@example.com')
        ->addPhone('+1234567890');
}

function assertValidVCard(string $content): void
{
    expect($content)->toStartWith('BEGIN:VCARD');
    expect($content)->toEndWith('END:VCARD');
    expect($content)->toContain('VERSION:3.0');
}

// Usage
it('creates valid vcard structure', function () {
    $vcard = createTestVCard();
    $output = $vcard->toString();

    assertValidVCard($output);
});
```

### Mock Data

```php
function createMockContact(): array
{
    return [
        'first_name' => 'Mock',
        'last_name' => 'User',
        'email' => 'mock@example.com',
        'phone' => '+1555000000',
        'company' => 'Mock Corp',
        'title' => 'Mock Title',
        'address' => [
            'street' => '123 Mock St',
            'city' => 'Mock City',
            'state' => 'MC',
            'zip' => '12345',
            'country' => 'Mock Country'
        ]
    ];
}
```

## Continuous Integration

The package includes GitHub Actions for automated testing:

- Tests run on PHP 8.3 and 8.4
- Code coverage reported to Codecov
- Static analysis with PHPStan
- Code formatting checks with PHP-CS-Fixer

See `.github/workflows/tests.yml` for the complete CI configuration.

## Next Steps

- [API Reference](API-Reference) - Complete method documentation
- [Quick Examples](Quick-Examples) - Ready-to-use code snippets
- [Advanced Usage](Advanced-Usage) - Complex examples and patterns
