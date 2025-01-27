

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
do_something($x);
```

## Describring arrays via docblocks

When you use the array type hint for an argument or return type, PHPStan will ask you to describe it via docblock

```
Function foo() has parameter $bar with no value type specified in iterable type array.
```

If it is an array of scalar values (ints, strings, etc), add square brackets after the type.

```php
/**
 * @param int[] $x
 * @return string[]
 */
function foo(array $x): array
```

Likewise, if its an array holding objects of a specific class:

```php
/**
 * @param NodeInterface[] $x
 */
function foo(array $x): bool
```

The syntax below can be used arrays with string indexes. If it's a simple list holding the same scalar types, you can indicate that in the docblock with angle brackets.

```php
$opt = [
   'title' => 'Foo',
   'author' => 'Jane Doe',
];


/**
 * @param array<string, string> $options
 */
function foo(array $options): void {

}
```

If the keys can be anything and values can be arbitrary types , including objects, use `mixed`. Arrays used by hooks and preprocess functions are like this.

```php
// caller can set whatever key and values they want
$opt = [
   'title' => 'Foo',
   'author' => $authorObject,
   'pubDate' => new \DateTime('March 3, 2012');

];


/**
 * @param array<string, mixed> $options
 */
function foo(array $options): void {

}
```

If you know the keys are limited to set of values, you should describe the [array shape](https://phpstan.org/writing-php-code/phpdoc-types#array-shapes) as specifically as possible.

```php
// array must have these 3 keys
$opt = [
   'title' => 'Foo',
   'author' => $authorObject,
   'pubDate' => new \DateTime('March 3, 2012');
];


/**
 * @param array{title: string, author: app\Author, pubDate: \Datetime> $options
 */
function foo(array $options): void {

}
```

## Form Alter Hooks

Drupal (still) sends `$form` as an array that could be anything. The best you can do in that case is typehint that it's an array, and add details in the docblock.

```php
/**
 * Implements hook_form_alter.
 *
 * @param array<string, mixed> $form
 **/

function usa_orphaned_entities_form_alter(array &$form, FormStateInterface &$form_state, string $form_id): void {
```

## Submit Form arrays

If you are documenting a form with a custom `submitForm()` method, PHPStan may complain about the form's shape after `parent::submitForm()`code is called. This is because Drupal core's typehint for the `$form` parameter is simply `array`. Until that is fixed, you can document that the shape could change with `@param-out`:

```php
  /**
   * {@inheritdoc}
   *
   * @param array<string, mixed> $form
   * @param-out array<mixed> $form
   */
  public function submitForm(array &$form, FormStateInterface $form_state): void {
    // Your custom form submission stuff here
    parent::submitForm($form, $form_state);
  }



