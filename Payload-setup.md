
## Net

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| version | Element | integer | ✓ |
| comment | MultiLine | | |
| created | Generated | date | |
| org | ReadOnly | handle | |
| handle | Generated | string | |
| net | Group | `NetBlock` | |
| customer | ReadOnly | handle | |
| parentNet | ReadOnly | handle | |
| name | Element | string | |
| asn | Group | Element | |
| poc | Group | `PocLinkRef` | |

### NetBlock

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| type | ReadOnly | string | ✓ |
| description | ReadOnly | string | |
| start | ReadOnly | string | ✓ |
| end | ReadOnly | string | ✓ |
| length | ReadOnly | integer | ✓ |

## Customer

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| name | Element | string | |
| country | Payload | `Country` | |
| handle | Generated | string | |
| address | MultiLine | | |
| city | Element | string | |
| state | Element | string | ✓ |
| zip | Element | string | |
| comment | MultiLine | | |
| org | Element | handle | |
| created | Generated | date | |
| private | Element | boolean | |

## Org

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| country | Payload | `Country` | |
| address | MultiLine | | |
| city | Element | string | |
| state | Element | string | ✓ |
| zip | Element | string | |
| comment | MultiLine | | |
| created | Generated | date | |
| handle | Generated | string | |
| name | ReadOnly | string | |
| dbaName | ReadOnly | string | |
| taxId | Element | string | |
| orgUrl | Element | string | |
| poc | Group | `PocLinkRef` | |

## Poc

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| state | Element | string | ✓ |
| country | Payload | `Country` | |
| email | Group | Element | |
| address | MultiLine | | |
| city | Element | string | |
| zip | Element | string | |
| comment | MultiLine | | |
| created | Generated | date | |
| handle | Generated | string | |
| type | ReadOnly | string | ✓ |
| company | Element | string | |
| firstName | ReadOnly | string | |
| middleName | ReadOnly | string | |
| lastName | ReadOnly | string | |
| phone | Payload | `Phone` | |

### PocLinkRef

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| description | Element | string | |
| handle | Element | handle | |
| function | Element | string | ✓ |

### Country

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| name | Element | string | |
| code2 | Element | string | ✓ |
| code3 | Element | string | ✓ |
| e164 | Element | integer | ✓ |

### Phone

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| type | Payload | `PhoneType` | |
| number | Element | string | |
| extension | Element | string | |

### PhoneType

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| description | Element | string | (✓) |
| code | Element | string | ✓ |

## Delegation

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| name | Generated | string | |
| key | Group | `DelegationKey` | |
| nameservers | Group | Element | |

### DelegationKey

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| algorithm | Element | string | ✓ |
| digest | Element | hexadecimal | ✓ |
| ttl | Element | integer | ✓ |
| type | Element | string | ✓ |
| keyTag | Element | integer | ✓ |

Note: the underlying values for `algorithm` & `type` are integers, but they are mapped to more meaningful strings.

## Ticket

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| messages | Group | `Message` |
| references | Group | `MessageReference` |
| id | Generated | string | |
| shared | Element | boolean | |
| org | Element | handle | |
| created | Generated | date | |
| resolved | Generated | date | |
| closed | Generated | date | |
| updated | Generated | date | |
| type | Generated | string | |
| status | Element | string | |
| resolution | Generated | string | |

### Message

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| id | Generated | integer<sup>[1](#note-1)</sup> | |
| created | Generated | date | |
| subject | Element | string | |
| text | MultiLine | | |
| category | Element | string | ✓ |
| attachments | Group | `Attachment` | |

### MessageReference

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| id | Generated | integer<sup>[1](#note-1)</sup> | |
| references | Group | `AttachmentReference` | |

### Attachment

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| data | Element | string | |
| filename | Element | string | |

### AttachmentReference

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| id | Generated | integer<sup>[1](#note-1)</sup> | |
| filename | Generated | string | |

## Roa

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| signature | Element | string | ✓ |
| data | Payload | `RoaData` | |

### RoaData

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| version | Element | integer | ✓ |
| signed | Element | date | ✓ |
| name | Element | string | |
| asn | Element | string | ✓ |
| start | Element | date | ✓ |
| end | Element | date | ✓ |
| prefix | Group | `RoaPrefix` | |

Note: The underlying value for `asn` is an integer.

### RoaPrefix

| attribute name | attribute class | value type | validated |
| --- |:---:|:---:|:---:|
| cidr | Element | string | ✓ |
| maxLength | Element | integer | ✓ |

***

1. <a name="note-1"></a> The ID appears to be an integer, but there is no reliable source for that assumption so no conversion to an actual integer is done, i.e. the returned type is a numeric string.
