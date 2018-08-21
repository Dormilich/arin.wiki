# Common methods of the `Group` class

`Group`s represent a list of XML nodes. A related object is the `MultiLine` element, which represents a list of string values.

## Interfaces
- ArrayAccess
  * also has reverse indexing, i.e. `$group[-1]` gets the last item
  * allows object handle lookup (if the group members have a handle to look up, only relevant in tickets)
- Countable
- Iterator
- JsonSerializable

## getName

Get the group element's (local XML) name.

```php
string public function Group::getName ()
```

## isValid

Check if the group contains at least one valid element.

```php
boolean public function Group::isValid ()
```

## getValue

Returns a list of the values of all group elements.

```php
array public function Group::getValue ()
```

## setValue

Sets the new value(s). The input can be an `Element` or `Payload` object, as well as any other value (or iterable thereof) when an appropriate transformer is defined.
Throws a `ValidationException` if the (transformed) input is not an element/payload or does not pass the set validation.
Usually, group validators do not check if the element itself is valid since validity is tied to payload submission.

```php
Group public function Group::setValue ( mixed $value )
```

example for automatic value transformation:
```php
$net['net'] = new Network('192.168.2.0/27');
```

When passing a text block to a `MultiLine` element, the text is automatically split at each line break.

## addValue

Appends a new element to the group. Input values have the same constraints as explained for `setValue()`.

```php
Group public function Group::addValue ( mixed $value )
```

example for automatic value transformation:
```php
$poc['email'][] = 'john.doe@example.com';
```

## apply

Set the group's element transformer. Responsible for converting text into `Element`s.

```php
Group public function Group::apply ( DataTransformerInterface $transformer )
```

This method is not defined on `MultiLine` elements.

## test

Set the group's validator. It must test if the object type matches the group requirement.

```php
Group public function Group::test ( callable $fn )
```

The validator receives the value to test and must return a boolean:
```php
boolean function $fn ( mixed $value )
```

This method is not defined on `MultiLine` elements.
