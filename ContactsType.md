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

## Database SQL
```sql

CREATE TABLE `contacts` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT COMMENT 'Main identifier primary key for the contacts table.',
  `contactName` varchar(60) DEFAULT NULL COMMENT 'A person that may be reached at communication sources provided by the source person',
  `contactTitle` varchar(60) DEFAULT NULL COMMENT 'The position held by a person that may be reached at communication sources provided by the source person',
  `okToContact` enum('No','Yes') NOT NULL DEFAULT 'No' COMMENT 'Indicates whether or not a specified person will allow others to communicate with him or her about the source person',
  `noteMessage` varchar(80) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='This table was derived from the ContactsType complexType in the CoreMain_v1.12.0.xsd schema file.';

CREATE TABLE `organizations_contacts_map` (
  `organization` INT UNSIGNED NOT NULL COMMENT 'foreign key to the organization record in the organizations table',
  `contact` INT UNSIGNED NOT NULL COMMENT 'foreign key to the contact record in the contacts table',
  PRIMARY KEY (`organization`, `contact`),
  INDEX `org_contacts_contact_id_idx` (`contact` ASC),
  CONSTRAINT `org_contacts_org_id`
    FOREIGN KEY (`organization`)
    REFERENCES `cdsdirectory`.`organizations` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION,
  CONSTRAINT `org_contacts_contact_id`
    FOREIGN KEY (`contact`)
    REFERENCES `cdsdirectory`.`contacts` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
COMMENT = 'This table is used as a many-to-many mapping for the organization contacts.';

```
