# Right to be Forgotten

## Introduction

To comply with the EU's right to be forgotten, SURFnet require that sensitive data acquired through the Sterke Authenticatie applications be removable from their systems. This includes information like one's name, e-mail, telephone number, identity document numbers, et cetera. The removal of said information is performed manually.
Before reading any further, it is advised to read about Event Sourcing in [Technical Design](Technical-Design).

## Dilemma and solution

As set out under Event Sourcing in Techinical Design, our application is event-sourced and all current state is derived from an immutable event stream that describes the history of all mutations of state in our application. Due to the event stream's immutable nature, sensitive data stored therein cannot be removed.

To address this problem, all sensitive data is stored in a separate stream. This sensitive data is separated from the event before appending (storing in the event stream) and is reset on the event on load. When a removal of sensitive data is performed, the sensitive data in this stream is removed, and sensitive data required in events loaded thereafter are initialised with placeholder values.

Not all data stored in sensitive data has to be sensitive. Currently, the second factor type is stored with the sensitive data if a second factor identifier is present. This is to enable the proper placeholder value (Yubikey, phone number or Tiqr placeholder) to be returned should the identifier have been forgotten.

## Illustration

### The lifecycle of a sensitive event

The tables below illustrate the storage and loading of a `SecondFactorVettedEvent`, which contains sensitive data.

**In-memory event, before appending to event stream**

| Field | Value |
| --- | --- |
| nameId| abcd-0192 |
| secondFactorId | bfed-43a2 |
| secondFactorType | sms |
| secondFactorIdentifier | +31 (0) 612345678 |
| documentNumber | NK-921 |
| commonName | Jan Modaal |
| email | jan@modaal.nl |
| preferredLocale | nl_NL |

**Serialised event, appended to event stream**

| Field | Value |
| --- | --- |
| nameId | abcd-0192
| secondFactorId | bfed-43a2 |
| secondFactorType | sms |
| preferredLocale | nl_NL |

**Serialised sensitive data, appended to sensitive data stream**

Note that the second factor type is present in both the serialised event and the serialised sensitive data, this is to enable the proper placeholder value (Yubikey, phone number or Tiqr placeholder) to be returned should the identifier have been forgotten.

| Field | Value |
| --- | --- |
| secondFactorType | sms |
| secondFactorIdentifier | +31 (0) 612345678 |
| documentNumber | NK-921 |
| commonName | Jan Modaal |
| email | jan@modaal.nl |

**In-memory event, after loading from event stream**

Note that the sensitive fields currently contain their respective placeholder values.

| Field | Value |
| --- | --- |
| nameId | abcd-0192 |
| secondFactorId | bfed-43a2 |
| secondFactorType | sms |
| secondFactorIdentifier | +0 (0) 000000000 |
| documentNumber | — |
| commonName | — |
| email | — |
| preferredLocale | nl_NL |

**In-memory event, after setting sensitive data**

Sensitive data that is present is set on the event, in this case returning it to its original state. Should sensitive data have been forgotten, the sensitive fields keep their placeholder values.

| Field | Value |
| --- | --- |
| nameId | abcd-0192 |
| secondFactorId | bfed-43a2 |
| secondFactorType | sms |
| secondFactorIdentifier | +31 (0) 612345678 |
| documentNumber | NK-921 |
| commonName | Jan Modaal |
| email | jan@modaal.nl |
| preferredLocale | nl_NL |

### Illustration of streams that reflect forgetting an identity

**Before Forgetting**

| Event Stream | ID | playhead | event | data | Sensitive data stream | ID | playhead | data |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | 10 | 0 | IdentityCreated | preferredLocale: en_GB | | 10 | 0 | commonName: Jan Modaal |
| | 10 | 1 | PreferredLocaleExpressed | preferredLocale: fi_FI | | | | |
| | 10 | 2 | SecondFactorVettedEvent | secondFactorType: sms | | 10 | 2 | secondFactorType: sms, secondFactorIdentifier: +31 (0) 612345678 |

**After forgetting**
| Event Stream | ID | playhead | event | data | Sensitive data stream | ID | playhead | data |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| | 10 | 0 | IdentityCreated | preferredLocale: en_GB | | 10 | 0 | commonName: - |
| | 10 | 1 | PreferredLocaleExpressed | preferredLocale: fi_FI | | | | |
| | 10 | 2 | SecondFactorVettedEvent | secondFactorType: sms | | 10 | 2 | secondFactorType: 'sms', secondFactorIdentifier: +00 (0) 000000000 |
| | 10 | 3 | IdentityForgottenEvent | — | | | | |

_Note: and empty row in the sensitive data stream fenotes a non-existent record and is merely for lining up matching records and stressing that sensitive data records only exist for sensitive events_

## Implementation
All implementation regarding sensitive data can be found in `Surfnet\StepupMiddleware\CommandHandlingBundle\SensitiveData`.

### Storing sensitive data

The event stores for aggregates supporting sensitive data (Identity) are wrapped with `SensitiveDataEventStoreDecorator`. This decorator extracts the sensitive data from events and appends new `SensitiveDataMessages` to the sensitive data stream in `append()`. Inversely, it loads and matches all relevant `SensitiveDataMessages` for loaded events in `load()`.

### Creating events that contain sensitive data

To store sensitive data contained in events, they must implement the `Forgettable` interface. This interfaces requires one to implement `getSensitiveData(): SensitiveData` and `setSensitiveData(SensitiveData $sensitiveData)`. Remove any sensitive data from the regular serialised representation.

```php
<?php
class SensitiveEvent implements Forgettable
{
    public function serialize()
    {
        return [
            // 'common_name' => $this->commonName->getCommonName(),
        ];
    }
    public static function deserialize(array $data)
    {
        return new self(
            // new CommonName($data['common_name'])
            CommonName::unknown()
        );
    }
    public function getSensitiveData()
    {
        return (new SensitiveData)
            ->withCommonName($this->commonName);
    }
    public function setSensitiveData(SensitiveData $sensitiveData)
    {
        $this->commonName = $sensitiveData->getCommonName();
    }
}
```

That's all there is to it; sensitive data is now stored and loaded automatically, all the while transparent to the domain.

## Execution

To forget an identity, you must invoke the Management API as described in the [API Design](API-Design).