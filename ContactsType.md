# ContactsType
## org.pesc.core.coremain

The ContactsType class houses information such as address, email, and phone number. 

* `ContactsType`
  * `List<AddressType> Address`

    An array of [AddressType](AddressType) elements
***
  * `List<EmailType> Email`

    An array of [EmailType](EmailType) elements
***
  * `List<PhoneType> Phone`

    An array of [PhoneType](PhoneType) elements
***
  * `List<URLType> URL`

    An array of [URLType](URLType) elements
***
  * `String ContactName (max=60)`

    A person that may be reached at communication sources provided by the source person
***
  * `String ContactTitle (max=60)`

    The position held by a person that may be reached at communication sources provided by the source person
***
  * `OkToContactType OkToContact (Enum.NO = 'No', Enum.YES = 'Yes')`

    Indicates whether or not a specified person will allow others to communicate with him or her about the source person
***
  * `List<String> NoteMessage`