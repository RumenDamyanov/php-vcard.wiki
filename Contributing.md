# Contributing

Thank you for considering contributing to php-vcard! This guide will help you get started.

## Getting Started

### Prerequisites

- PHP 8.3 or higher
- Composer
- Git

### Development Setup

1. **Fork and clone the repository:**

```bash
git clone https://github.com/yourusername/php-vcard.git
cd php-vcard
```

2. **Install dependencies:**

```bash
composer install
```

3. **Verify setup:**

```bash
composer test
composer analyse
```

## Development Workflow

### Making Changes

1. **Create a feature branch:**

```bash
git checkout -b feature/your-feature-name
```

2. **Make your changes** following the coding standards below

3. **Write or update tests** for your changes

4. **Run the test suite:**

```bash
composer test
composer test:coverage
composer analyse
composer format:check
```

5. **Commit your changes:**

```bash
git add .
git commit -m "Add feature: description of changes"
```

6. **Push and create a pull request:**

```bash
git push origin feature/your-feature-name
```

## Coding Standards

### PHP Standards

- **PSR-12** coding standard
- **PHPStan level 8** static analysis
- **100% test coverage** requirement
- **PHP 8.3+** type hints and features

### Code Style

We use **PHP-CS-Fixer** with a custom configuration:

```bash
# Check code style
composer format:check

# Fix code style
composer format
```

### Documentation

- All public methods must have **complete docblocks**
- Include **@param** and **@return** annotations
- Add **examples** in docblocks where helpful
- Update **README.md** for new features
- Create **wiki documentation** for complex features

Example:

```php
/**
 * Adds a phone number to the vCard.
 *
 * @param string $number The phone number in any format
 * @param string $type The phone type (VOICE, HOME, WORK, CELL, FAX)
 * @return self Returns the VCard instance for method chaining
 *
 * @example
 * $vcard->addPhone('+1-555-123-4567', 'WORK');
 * $vcard->addPhone('555.987.6543', 'CELL');
 */
public function addPhone(string $number, string $type = 'VOICE'): self
{
    // Implementation
}
```

## Testing Guidelines

### Test Coverage

- **100% coverage** is required for all new code
- Tests must cover **both success and failure scenarios**
- Include **edge cases** and **boundary conditions**

### Writing Tests

We use **Pest PHP** for testing:

```php
it('can add multiple phone numbers with different types', function () {
    $vcard = (new VCard())
        ->addName('John', 'Doe')
        ->addPhone('+1234567890', 'WORK')
        ->addPhone('+0987654321', 'CELL');

    $output = $vcard->toString();

    expect($output)->toContain('TEL;TYPE=WORK:+1234567890');
    expect($output)->toContain('TEL;TYPE=CELL:+0987654321');
});
```

### Test Organization

- **Unit tests** in `tests/Unit/`
- **Integration tests** for framework compatibility
- **Performance tests** for large datasets
- **Validation tests** for edge cases

## Types of Contributions

### Bug Fixes

1. **Create an issue** describing the bug
2. **Write a failing test** that reproduces the bug
3. **Fix the bug** and ensure the test passes
4. **Submit a pull request** with the fix

### New Features

1. **Create an issue** to discuss the feature
2. **Wait for approval** before starting work
3. **Implement the feature** with full test coverage
4. **Update documentation** including wiki pages
5. **Submit a pull request**

### Documentation

- Fix typos and improve clarity
- Add examples and use cases
- Create new wiki pages for advanced topics
- Improve code comments and docblocks

### Performance Improvements

- Profile your changes to show improvement
- Ensure no regression in functionality
- Add performance tests where appropriate

## Pull Request Guidelines

### Before Submitting

- [ ] All tests pass (`composer test`)
- [ ] Code analysis passes (`composer analyse`)
- [ ] Code style is correct (`composer format:check`)
- [ ] 100% test coverage maintained
- [ ] Documentation updated
- [ ] CHANGELOG.md updated (for features/fixes)

### PR Description

Include in your pull request:

1. **Clear description** of what the PR does
2. **Link to related issue** (if applicable)
3. **Testing notes** - how to test the changes
4. **Breaking changes** (if any)
5. **Screenshots/examples** (if relevant)

Example:

```markdown
## Description
Adds support for instant messaging addresses in vCard output.

## Related Issue
Fixes #123

## Changes
- Added `addIM()` method to VCard class
- Added support for IMPP field in vCard 3.0 format
- Added comprehensive tests for IM functionality
- Updated documentation and examples

## Testing
```bash
composer test
```

## Breaking Changes
None - this is a new feature only.
```

## Code Review Process

1. **Automated checks** must pass (GitHub Actions)
2. **Manual review** by maintainers
3. **Feedback addressed** and changes made if requested
4. **Approval and merge** by maintainer

## Release Process

### Version Numbers

We follow **Semantic Versioning** (SemVer):

- **Major** (1.0.0) - Breaking changes
- **Minor** (1.1.0) - New features, backwards compatible
- **Patch** (1.0.1) - Bug fixes, backwards compatible

### Changelog

Update `CHANGELOG.md` with:

- New features
- Bug fixes
- Breaking changes
- Deprecations

Format:

```markdown
## [1.2.0] - 2024-01-15

### Added
- New `addIM()` method for instant messaging addresses
- Support for custom X- fields in vCard output

### Fixed
- Fixed issue with special character escaping in notes
- Improved phone number validation

### Changed
- Updated minimum PHP version to 8.3
```

## Community Guidelines

### Code of Conduct

- Be **respectful** and **inclusive**
- **Help others** learn and grow
- **Give constructive feedback**
- **Be patient** with new contributors

### Communication

- **Use GitHub issues** for bug reports and feature requests
- **Be clear and detailed** in issue descriptions
- **Search existing issues** before creating new ones
- **Follow up** on your issues and PRs

## Getting Help

### Resources

- [API Reference](API-Reference.md) - Complete method documentation
- [Testing Guide](Testing-Guide.md) - How to write and run tests
- [vCard Specification](VCard-Specification.md) - Understanding the format

### Contact

- **GitHub Issues** - For bugs and feature requests
- **Discussions** - For questions and general discussion
- **Email** - For security issues only

## Recognition

Contributors will be:

- **Listed in CONTRIBUTORS.md**
- **Credited in release notes**
- **Thanked in the community**

Thank you for helping make php-vcard better! 🎉

## Next Steps

- [Testing Guide](Testing-Guide) - Learn how to write tests
- [API Reference](API-Reference) - Understand the codebase
- [Quick Examples](Quick-Examples) - See usage patterns
