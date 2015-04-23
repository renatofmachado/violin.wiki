# Violin > Usage

# Basic Usage

Violin is extremely easy to use. In order to perform a validation, you have to define the input and the rules.

In the following example, we are defining a validation for registering a user:

```php
$violin->validate([
    'username' => 'billy',
    'password' => 'secret',
], [
    'username' => 'required',
    'password' => 'required|min(6)'
]);
```

The first argument passed to the `validate` method is the input under validation.
The second argument are the validation rules that should be applied to the input.

To apply multiple rules for a single input field, separate the rules by using a "|" character (known as a pipe).

Violin also provides a short way to validate:

```php
$violin->validate([
    'username' => [ 'billy', 'required' ],
    'password' => [ 'secret', 'required|min(6)' ]
]);
```

In this case, there is only one argument passed to the `validate` method.
This argument is an associate array containing the field names as keys, and an array containing the input value and the validation rules as a value.

# Validation Result

Once the `validate` method has been used, the `passes` or `fails` methods are available to use to check the result of the validation.

```php
if ( $violin->passes() ) {
    // The given input passed the validation.
} else {
    // The given input did not pass validation.
}
```

# Validation Hooks

Violin allows you to attach callbacks to be run **before** or **after** any validation. This might be useful if you need to do some further validation, or maybe raise an event.
You can add as many **before** and **after** callbacks as you want, and you can also use the current Violin instance within them.

Examples:

```php
$violin->before(function($violin) {
    // This will happen before the validation..
});
```

```php
$violin->after(function($violin) {
    // This will happen after the validation..
});
```

# Examples

Violin offers some usage examples [here](https://github.com/alexgarrett/violin/tree/master/examples).
