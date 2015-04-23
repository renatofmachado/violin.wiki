# Violin > Fields

# Field Messages

Any field messages you add are used before any default or custom rule messages.

```php
    $violin->addFieldMessage('username', 'required', 'You need to enter a username to sign up.');
```

### Adding Field Messages in bulk

```php
$violin->addFieldMessages([
    'username' => [
        'required' => 'You need to enter a username to sign up.'
    ],
    'age' => [
        'required' => 'I need your age.',
        'int'      => 'Your age needs to be an integer.',
    ]
]);
```

# Field Aliases

Field Aliases helps you format any error messages without showing weird form names or the need to create a custom error.

```php
$v->validate([
    'username_box|Username' => ['' => 'required']
]);

// required error message: "username_box is required."
// Final error output: "Username is required."
```
