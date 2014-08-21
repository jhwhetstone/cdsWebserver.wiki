# URLType
## org.pesc.core.coremain

The URLType class contains a property for a URLAddress.

* `URLType`

 * `String URLAddress (required, min=0, max=512)`

   The Uniform Resource Locator (URL) address associated with a product, deliverable or contact.
***
 * `List<String> NoteMessage`

## Database SQL
```sql
CREATE TABLE `urllinks` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT 'Main identifier primary key for the urllinks table.',
  `urlAddress` TINYTEXT NOT NULL COMMENT 'The Uniform Resource Locator (URL) address associated with a product, deliverable or contact.',
  `noteMessage` VARCHAR(80) NULL,
  `contact` INT UNSIGNED NULL COMMENT 'foreign key to the contact record in the contacts table',
  PRIMARY KEY (`id`),
  INDEX `urllinks_contacts_id_idx` (`contact` ASC),
  CONSTRAINT `urllinks_contacts_id`
    FOREIGN KEY (`contact`)
    REFERENCES `cdsdirectory`.`contacts` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
COMMENT = 'This table is derived from the URLType complexType in the CoreMain_v1.12.9.xsd schema file.';

```
