# Violin > Handling Errors

When a validation fails, errors are stored within Violin.
To access them you have to call the `errors()` which returns an instance of `MessageBag` which has a variety of methods that allow you to work with error messages.

## Determining if errors exist for a field

```php
if ($violin->errors()->has('field')) {
    // ...
}
```

## Returning the first error message for a field

```php
echo $violin->errors()->first('field');
```

## Retrieving all of the error messages

```php
foreach ($violin->errors()->all() as $message) {
    // ...
}
```

## Retrieving all of the error messages for a field

```php
foreach ($violin->errors()->get('field') as $message) {
    // ...
}
```
