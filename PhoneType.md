# PhoneType
## org.pesc.core.coremain

The **PhoneType** class is a container class for phone number information properties.

* `PhoneType`

 * `String CountryPrefixCode (min=1, max=3)`

   International dialing code.
***
 * `String AreaCityCode (min=1, max=5)`

    Regional dialing code.
***
 * `String PhoneNumber (required, min=1, max=11)`

    Telephone number.
***
 * `String PhoneNumberExtension (min=1, max=5)`

    The extended telephone addressing information used in addition to phone number such as a PBX extension, a pager  PIN, or FAX sub-address.
***
 * `Date EffectiveDate`

    The effective date
***
 * `Date ExpirationDate`

    The expiration date
***
 * `List<String> NoteMessage`
