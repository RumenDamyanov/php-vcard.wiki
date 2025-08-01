# Quick Examples

Ready-to-use code snippets for common vCard generation scenarios.

## Basic Contact

```php
use Rumenx\PhpVcard\VCard;

$vcard = (new VCard())
    ->addName('John', 'Doe')
    ->addEmail('john.doe@example.com')
    ->addPhone('+1234567890');

echo $vcard->toString();
```

## Business Contact

```php
$vcard = (new VCard())
    ->addName('Jane', 'Smith')
    ->addEmail('jane.smith@company.com', 'WORK')
    ->addPhone('+1234567890', 'WORK')
    ->addPhone('+0987654321', 'CELL')
    ->addOrganization('Tech Corp', 'Engineering')
    ->addTitle('Senior Developer')
    ->addUrl('https://techcorp.com')
    ->addAddress('123 Tech Street', 'San Francisco', 'CA', '94105', 'USA', 'WORK');

file_put_contents('jane-smith.vcf', $vcard->toString());
```

## Complete Personal Contact

```php
$vcard = (new VCard())
    ->addName('Alice', 'Johnson', 'Marie')
    ->addEmail('alice@personal.com', 'HOME')
    ->addEmail('alice@work.com', 'WORK')
    ->addPhone('+1555123456', 'HOME')
    ->addPhone('+1555654321', 'CELL')
    ->addPhone('+1555999888', 'WORK')
    ->addAddress('456 Home Ave', 'Portland', 'OR', '97201', 'USA', 'HOME')
    ->addBirthday('1985-06-15')
    ->addNote('Met at conference 2024')
    ->addUrl('https://alice-portfolio.com')
    ->addCustom('X-TWITTER', '@alicejohnson');

$vcard->saveToFile('alice-complete.vcf');
```

## Laravel: Download vCard Route

```php
// routes/web.php
Route::get('/contact/{user}/vcard', function (User $user) {
    $vcard = (new VCard())
        ->addName($user->first_name, $user->last_name)
        ->addEmail($user->email)
        ->addPhone($user->phone);

    return response($vcard->toString(), 200, [
        'Content-Type' => 'text/vcard',
        'Content-Disposition' => 'attachment; filename="' . $user->name . '.vcf"'
    ]);
})->name('user.vcard');
```

## Laravel: Bulk Export Command

```php
// app/Console/Commands/ExportContactsCommand.php
class ExportContactsCommand extends Command
{
    protected $signature = 'contacts:export {--department=}';

    public function handle()
    {
        $query = User::query();

        if ($department = $this->option('department')) {
            $query->where('department', $department);
        }

        $users = $query->get();
        $exportDir = storage_path('exports/vcards');

        if (!is_dir($exportDir)) {
            mkdir($exportDir, 0755, true);
        }

        $this->info("Exporting {$users->count()} contacts...");

        foreach ($users as $user) {
            $vcard = (new VCard())
                ->addName($user->first_name, $user->last_name)
                ->addEmail($user->email)
                ->addPhone($user->phone)
                ->addOrganization($user->company, $user->department)
                ->addTitle($user->job_title);

            $filename = $exportDir . '/' . $user->slug . '.vcf';
            $vcard->saveToFile($filename);
        }

        $this->info("Export complete! Files saved to: {$exportDir}");
    }
}
```

## Symfony: API Endpoint

```php
// src/Controller/ContactController.php
#[Route('/api/contact/{id}/vcard', methods: ['GET'])]
public function getVCard(int $id): Response
{
    $contact = $this->contactRepository->find($id);

    if (!$contact) {
        throw $this->createNotFoundException();
    }

    $vcard = (new VCard())
        ->addName($contact->getFirstName(), $contact->getLastName())
        ->addEmail($contact->getEmail())
        ->addPhone($contact->getPhone())
        ->addOrganization($contact->getCompany());

    return new Response(
        $vcard->toString(),
        200,
        [
            'Content-Type' => 'text/vcard',
            'Content-Disposition' => 'attachment; filename="contact-' . $id . '.vcf"'
        ]
    );
}
```

## API with Validation

```php
// Laravel Controller
class VCardController extends Controller
{
    public function generate(Request $request)
    {
        $validated = $request->validate([
            'first_name' => 'required|string|max:255',
            'last_name' => 'required|string|max:255',
            'email' => 'required|email',
            'phone' => 'nullable|string',
            'company' => 'nullable|string',
            'title' => 'nullable|string',
        ]);

        $vcard = (new VCard())
            ->addName($validated['first_name'], $validated['last_name'])
            ->addEmail($validated['email']);

        if ($validated['phone']) {
            $vcard->addPhone($validated['phone']);
        }

        if ($validated['company']) {
            $vcard->addOrganization($validated['company']);
        }

        if ($validated['title']) {
            $vcard->addTitle($validated['title']);
        }

        return response($vcard->toString())
            ->header('Content-Type', 'text/vcard')
            ->header('Content-Disposition', 'attachment; filename="contact.vcf"');
    }
}
```

## Batch Processing

```php
function generateVCardsFromArray(array $contacts): void
{
    foreach ($contacts as $contact) {
        $vcard = (new VCard())
            ->addName($contact['first_name'], $contact['last_name'])
            ->addEmail($contact['email']);

        if (!empty($contact['phone'])) {
            $vcard->addPhone($contact['phone']);
        }

        if (!empty($contact['company'])) {
            $vcard->addOrganization($contact['company']);
        }

        $filename = 'vcards/' . slugify($contact['first_name'] . '-' . $contact['last_name']) . '.vcf';
        $vcard->saveToFile($filename);
    }
}

// Usage
$contacts = [
    ['first_name' => 'John', 'last_name' => 'Doe', 'email' => 'john@example.com'],
    ['first_name' => 'Jane', 'last_name' => 'Smith', 'email' => 'jane@example.com'],
];

generateVCardsFromArray($contacts);
```

## Database Integration

```php
// PDO Example
$pdo = new PDO($dsn, $username, $password);
$stmt = $pdo->prepare("SELECT * FROM contacts WHERE active = 1");
$stmt->execute();

while ($contact = $stmt->fetch(PDO::FETCH_ASSOC)) {
    $vcard = (new VCard())
        ->addName($contact['first_name'], $contact['last_name'])
        ->addEmail($contact['email'])
        ->addPhone($contact['phone'])
        ->addOrganization($contact['company']);

    $filename = 'exports/contact-' . $contact['id'] . '.vcf';
    $vcard->saveToFile($filename);
}
```

## Web Form Handler

```php
if ($_POST) {
    $vcard = (new VCard())
        ->addName($_POST['first_name'], $_POST['last_name'])
        ->addEmail($_POST['email']);

    if (!empty($_POST['phone'])) {
        $vcard->addPhone($_POST['phone']);
    }

    if (!empty($_POST['company'])) {
        $vcard->addOrganization($_POST['company']);
    }

    header('Content-Type: text/vcard');
    header('Content-Disposition: attachment; filename="contact.vcf"');
    echo $vcard->toString();
    exit;
}
?>

<!DOCTYPE html>
<html>
<head>
    <title>Generate vCard</title>
</head>
<body>
    <form method="POST">
        <input type="text" name="first_name" placeholder="First Name" required>
        <input type="text" name="last_name" placeholder="Last Name" required>
        <input type="email" name="email" placeholder="Email" required>
        <input type="tel" name="phone" placeholder="Phone">
        <input type="text" name="company" placeholder="Company">
        <button type="submit">Generate vCard</button>
    </form>
</body>
</html>
```

## Testing Helper

```php
// Test utility function
function createTestVCard(): VCard
{
    return (new VCard())
        ->addName('Test', 'User')
        ->addEmail('test@example.com')
        ->addPhone('+1234567890')
        ->addOrganization('Test Company');
}

// Usage in tests
$vcard = createTestVCard();
$output = $vcard->toString();

assert(str_contains($output, 'Test User'));
assert(str_contains($output, 'test@example.com'));
```

## Next Steps

- [Framework Integration](Framework-Integration) - Detailed framework guides
- [Advanced Usage](Advanced-Usage) - Complex examples and all fields
- [API Reference](API-Reference) - Complete method documentation
