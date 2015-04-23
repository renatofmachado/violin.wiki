# Violin > Rules

You can use Violin's default rules, or create your own custom rules.
Every rule provides a error message (in case if the validation fails) and if the rule is skippable.

If the rule isn't skippable, when the validation of the rule fails, there is no point on continuing the validation for that particular field.

A simple example:

```php
$violin->validate([
    'username' => [ '', 'required|max(20)']
]);
```

Since the `required` rule validation fails (because the username is empty), then we don't have to execute the `max` validation rule.

## Default Rules

Here's a list of all available validation rules and their functionality:

#### alnum

Checks if the value is alphanumeric.

#### alnumDash

Checks if the value is alphanumeric. Dashes and underscores are permitted.

#### alpha

Checks if the value is alphabetic letters only.

#### alphaDash

Checks if the value is alphabetic letters only. Dashes and underscores are permitted.

#### array

Checks if the value is an array.

#### between(int, int)

Checks if the value is within the intervals defined. This check is inclusive, so 5 is between 5 and 10.

#### bool

Checks if the value is a boolean.

#### checked

If a field has been 'checked' or not, meaning it contains one of the following values: `'yes'`, `'on'`, `"1"`, `1`, `true`, or `"true"`.
This can be used for determining if an HTML checkbox has been checked.

#### date

Checks if the given input is a valid date.

You can validate human readable dates like '25th October 1961' and instances of `DateTime`. For example:

```php
$twoDaysAgo = new DateTime('2 days ago');
$date = $twoDaysAgo->format('d M Y');

$violin->validate([
    'date' => [$date, 'required|date']
]);
```

#### email

Checks if the value is a valid email.

#### int

Checks if the value is an integer, including numbers within strings. `1` and `"1"` are both classed as integers.

#### ip

Checks if the value is a valid IP address.

#### matches(field)

Checks if one given input matches the other. For example, checking if `password` matches `password_confirm`.

#### max(int, [number])

Checks if string length is less than or equal to given int.
To check the size of a number, pass in the string `number` in the optional `number` option.

Example:

```php
$violin->validate([
    'username' => ['billy', 'required|min(3)|max(20)'],
    'age' => ['20', 'required|min(18, number)|max(100, number)']
]);
```

#### min

Checks if string length is greater than or equal to given int.
To check the size of a number, pass in the string `number` in the optional `number` option.

Example:

```php
$violin->validate([
    'username' => ['billy', 'required|min(3)|max(20)'],
    'age' => ['20', 'required|min(18, number)|max(100, number)']
]);
```

#### number

Checks if the value is a number, including numbers within strings.

> Numeric strings consist of optional sign, any number of digits, optional decimal part and optional exponential part. Thus +0123.45e6 is a valid numeric value. Hexadecimal (e.g. 0xf4c3b00c), Binary (e.g. 0b10100111001), Octal (e.g. 0777) notation is allowed too but only without sign, decimal and exponential part.

#### regex(expression)

Checks if the given input has a match for the regular expression given.

#### required

Checks if the value is present.

#### url

Checks if the value is formatted as a valid URL.


## Custom Rules

Violin allows the creation of custom rules by using the `addRule` method or by [extending](extending) Violin.

Example:
```php

$violin->addRule('isBanana', function($value, $input, $args) {
    return $value === 'banana';
});

$violin->validate([
    'fruit' => ['apple', 'isBanana']
]);
```

## Custom Error Messages

You can add (or overwrite) rule messages for total flexibility, using the `addRuleMessage`.

```php
    $violin->addRuleMessage('required', 'You better fill in the {field} field, or else.');
```

### Adding Custom Error Messages in bulk

```php
    $violin->addRuleMessages([
        'required' => 'You better fill in the {field} field, or else.',
        'int'      => 'The {field} needs to be an integer, but I found {value}.'
    ]);
```

If you are looking how to handle error messages, you can find it [here](errors).
