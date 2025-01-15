

## No return type specified for function/method

Check the body of the function for `return` statements that return a variable or value.

* If it's a scalar value, add a return type hint to the signature:
  `function foo(string $in): string`
* Multiple types can be combined:
  `function foo(string $in): bool|string`
* If it returns a class, check if the class returns an interface. If it does, set the Interface as the return type hint, otherwise use the classname.
  `function foo(string $in): NodeInterface`
* If it returns an array, set the return type to `array`. You'll have to describe what kind of an array is returned via a docblock comment.
* If it doesn't return any values, like most preprocess hooks, set the return type to `void`
  `function foo(string $in): void`

## Variables always exist

If PHPSTan complains that "Variable $x on left side of ?? always exists and is not nullable", it's saying that based on the types `$x` will always have a nopn- value so the null coallesce operator will not do anything. Usually, it's an expressoin line like this:

```php
do_something($x ?? NULL),
```

It can be replaced with:

```php
do_something($x),
```
