# Framework Integration

Learn how to use php-vcard with popular PHP frameworks and why no special adapters are needed.

## Why No Framework Adapters?

php-vcard follows a **simple, framework-agnostic approach**:

- ✅ **Pure PHP Class** - No framework dependencies
- ✅ **Standard Operations** - Just strings and file operations
- ✅ **Universal Compatibility** - Works everywhere PHP works
- ✅ **No Magic** - Simple instantiation with `new VCard()`
- ✅ **Easy Debugging** - No hidden framework layers

## Laravel Integration

### Basic Usage

```php
use Rumenx\PhpVcard\VCard;

Route::get('/contact/{id}', function ($id) {
    $user = User::find($id);

    $vcard = (new VCard())
        ->addName($user->first_name, $user->last_name)
        ->addEmail($user->email)
        ->addPhone($user->phone);

    return response($vcard->toString(), 200, [
        'Content-Type' => 'text/vcard',
        'Content-Disposition' => 'attachment; filename="' . $user->name . '.vcf"'
    ]);
});
```

### Controller Method

```php
class ContactController extends Controller
{
    public function downloadVCard(User $user)
    {
        $vcard = (new VCard())
            ->addName($user->first_name, $user->last_name)
            ->addEmail($user->email)
            ->addPhone($user->phone)
            ->addOrganization($user->company, $user->department)
            ->addAddress(
                $user->address_street,
                $user->address_city,
                $user->address_state,
                $user->address_zip,
                $user->address_country
            );

        return response($vcard->toString())
            ->header('Content-Type', 'text/vcard')
            ->header('Content-Disposition', 'attachment; filename="' . $user->full_name . '.vcf"');
    }
}
```

### Artisan Command

```php
class GenerateVCardsCommand extends Command
{
    protected $signature = 'contacts:export {--output=vcards}';

    public function handle()
    {
        $users = User::all();
        $outputDir = $this->option('output');

        if (!is_dir($outputDir)) {
            mkdir($outputDir, 0755, true);
        }

        foreach ($users as $user) {
            $vcard = (new VCard())
                ->addName($user->first_name, $user->last_name)
                ->addEmail($user->email)
                ->addPhone($user->phone);

            $filename = $outputDir . '/' . $user->slug . '.vcf';
            $vcard->saveToFile($filename);

            $this->info("Generated: {$filename}");
        }
    }
}
```

## Symfony Integration

### Controller Action

```php
use Rumenx\PhpVcard\VCard;
use Symfony\Component\HttpFoundation\Response;

class ContactController extends AbstractController
{
    public function downloadVCard(int $userId): Response
    {
        $user = $this->userRepository->find($userId);

        $vcard = (new VCard())
            ->addName($user->getFirstName(), $user->getLastName())
            ->addEmail($user->getEmail())
            ->addPhone($user->getPhone());

        return new Response(
            $vcard->toString(),
            200,
            [
                'Content-Type' => 'text/vcard',
                'Content-Disposition' => 'attachment; filename="' . $user->getFullName() . '.vcf"'
            ]
        );
    }
}
```

### Service Class

```php
class VCardService
{
    public function createUserVCard(User $user): VCard
    {
        return (new VCard())
            ->addName($user->getFirstName(), $user->getLastName())
            ->addEmail($user->getEmail())
            ->addPhone($user->getPhone())
            ->addOrganization($user->getCompany())
            ->addTitle($user->getJobTitle());
    }

    public function exportUsersToDirectory(array $users, string $directory): void
    {
        foreach ($users as $user) {
            $vcard = $this->createUserVCard($user);
            $filename = $directory . '/' . $user->getSlug() . '.vcf';
            $vcard->saveToFile($filename);
        }
    }
}
```

## CodeIgniter Integration

```php
class ContactController extends BaseController
{
    public function downloadVCard($userId)
    {
        $userModel = new UserModel();
        $user = $userModel->find($userId);

        $vcard = (new VCard())
            ->addName($user['first_name'], $user['last_name'])
            ->addEmail($user['email'])
            ->addPhone($user['phone']);

        return $this->response
            ->setHeader('Content-Type', 'text/vcard')
            ->setHeader('Content-Disposition', 'attachment; filename="' . $user['name'] . '.vcf"')
            ->setBody($vcard->toString());
    }
}
```

## Plain PHP Usage

```php
require_once 'vendor/autoload.php';

use Rumenx\PhpVcard\VCard;

// Get user data from database
$userData = getUserFromDatabase($_GET['id']);

$vcard = (new VCard())
    ->addName($userData['first_name'], $userData['last_name'])
    ->addEmail($userData['email'])
    ->addPhone($userData['phone']);

// Set headers and output
header('Content-Type: text/vcard');
header('Content-Disposition: attachment; filename="' . $userData['name'] . '.vcf"');
echo $vcard->toString();
```

## Best Practices

### Error Handling

```php
try {
    $vcard = (new VCard())
        ->addName($user->first_name, $user->last_name)
        ->addEmail($user->email);

    return response($vcard->toString(), 200, [
        'Content-Type' => 'text/vcard',
        'Content-Disposition' => 'attachment; filename="contact.vcf"'
    ]);
} catch (Exception $e) {
    return response('Error generating vCard', 500);
}
```

### Input Validation

```php
$request->validate([
    'first_name' => 'required|string|max:255',
    'last_name' => 'required|string|max:255',
    'email' => 'required|email',
    'phone' => 'nullable|string|max:20',
]);

$vcard = (new VCard())
    ->addName($request->first_name, $request->last_name)
    ->addEmail($request->email);

if ($request->phone) {
    $vcard->addPhone($request->phone);
}
```

## Next Steps

- [Quick Examples](Quick-Examples) - More copy-paste examples
- [API Reference](API-Reference) - Complete method documentation
- [vCard Specification](VCard-Specification) - Understanding the format
