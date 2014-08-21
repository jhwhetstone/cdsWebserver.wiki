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

## Database SQL
```sql
CREATE TABLE `phonenumbers` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT 'Main identifier primary key for the phonenumbers table.',
  `countryPrefixCode` VARCHAR(3) NULL COMMENT 'International dialing code.',
  `areaCityCode` VARCHAR(5) NULL COMMENT 'Regional dialing code.',
  `phoneNumber` VARCHAR(11) NOT NULL COMMENT 'Telephone number.',
  `phoneNumberExtension` VARCHAR(5) NULL COMMENT 'The extended telephone addressing information used in addition to phone number such as a PBX extension, a pager PIN, or FAX sub-address.',
  `effectiveDate` TIMESTAMP NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'The effective date',
  `expirationDate` TIMESTAMP NULL COMMENT 'The expiration date',
  `noteMessage` VARCHAR(80) NULL,
  `contact` INT UNSIGNED NULL COMMENT 'foreign key to the contact record in the contacts table',
  PRIMARY KEY (`id`),
  INDEX `phonenumbers_contacts_id_idx` (`contact` ASC),
  CONSTRAINT `phonenumbers_contacts_id`
    FOREIGN KEY (`contact`)
    REFERENCES `cdsdirectory`.`contacts` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
COMMENT = 'This table is derived from the PhoneType complexType in the CoreMain_v1.12.0.xsd schema file.';

```
