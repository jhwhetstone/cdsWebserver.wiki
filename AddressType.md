# AddressType
## org.pesc.core.coremain

The **AddressType** is a container class for address information. Specifically, as a property of the **[ContactsType](ContactsType)** class.

* AddressType

  * `List<String> AddressLine (required, each array element: min=1, max=40)`

    Local delivery information such as street, building number, PO box, or apartment  portion of a postal address.
***
  * `String City (required, min=2, max=30)`

    The city portion of the Address.
***
  * `String PostalCode (required, min=1, max=17)`

    The postal code portion of the Address.
***
  * `StateProvinceCodeType StateProvinceCode (required, Enum.<state/province code>)`

    Code for US states, etc., and Canadian provinces:
***
  * `String StateProvince (min=2, max=30)`

    The literal name of the state, province or terriotory of a postal address. Use for addresses outside US or Canada.
***
  * `CountryCodeType CountryCode (required, Enum.<country code>)`

    Code indicaticating Country. Use ISO 3166-1 alpha-2 standard. The codes are available at http://www.iso.org
***
  * `Date EffectiveDate`

    The effective date of the Address
***
  * `Date ExpirationDate`

    The expiration date of the address
***
  * `List<String> AttentionLine (each array element: min=1, max=45)`

    The individual or office name within the postal address where the delivery should be directed.
***
  * `List<String> NoteMessage`
