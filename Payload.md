# Common methods of the `Payload` classes

`Payload`s represent XML nodes with (arbitrary) child nodes.

## Interfaces
- ArrayAccess
  * Getting an attribute returns the appropriate object.
  * Unsetting an attribute only unsets its value.
- Iterator
- JsonSerializable

## getName

Get the payload element's (local XML) name.

```php
string public function Payload::getName ()
```

## isValid

Check if the payload is valid for submission.

```php
boolean public function Payload::isValid ()
```

## has

Test if an attribute exists. The attribute name is either the shorthand name given in the payload setup or the XML (local) name.

```php
boolean public function Payload::has ( string $name )
```

## attr

Returns the `Element`/`Group`/`Payload` object by its attribute name. 
Throws a `NotFoundException` if the name does not exist in the payload.

```php
object public function Payload::attr ( string $name )
```

## get

Return the value of an `Element` or `Group` attribute. Cf. [Element::getValue()](https://github.com/Dormilich/arin/wiki/Element#getvalue) and [Group::getValue()](https://github.com/Dormilich/arin/wiki/Group#getvalue). 
For `Payload` attributes the behaviour is not defined.

```php
mixed public function Payload::get ( string $name )
```

## set

Sets the value of an attribute. For `Element` and `Group` attributes, the value is passed to that object. 
For `Payload` attributes you must pass the matching payload object to replace the current object, but usually there is no need to replace payload attributes.
Throws a `ValidationException` from the underlying attribute object, if value validation fails.

```php
self public function Payload::set ( string $name, mixed $value )
```

## add

Adds a value to a `Group` attribute.
Throws a `ValidationException` from the underlying attribute object, if value validation fails.

```php
self public function Payload::add ( string $name, mixed $value )
```

## Payload::fromXML

Read XML data and populate the object's attributes. The input may be an XML string or `SimpleXMLElement`/`DOMDocument` object thereof.
Throws an `ErrorException` if the XML is invalid or a `ParserException` if the XML root element name is not a valid payload name.
XML nodes not present in the object setup are ignored.

```php
Payload public static function Payload::fromXML ( mixed $xml )
```

## xmlSerialize

Convert a `Payload` into an XML string for submission.
Any elements or payloads that are not valid (including the root payload) are omitted from the XML.
If the root payload is not valid, an `E_USER_WARNING` is emitted.

```php
string public function Payload::xmlSerialize ()
```

This method is only defined for the following payloads:
- Customer
- Delegation
- Message
- Net
- Org
- Phone
- Poc
- Roa
- Ticket

## getHandle

Returns the primary key of a `Payload` that has been created in the ARIN database.

```php
string public function Payload::getHandle ()
```

This method is defined for the following payloads:
- Customer
- Delegation
- Message
- Net
- Org
- Poc
- Ticket
  * Message
  * MessageReference
  * AttachmentReference
