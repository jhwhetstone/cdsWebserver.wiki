# EmailType
## org.pesc.core.coremain

The EmailType class holds email address information properties.

* `EmailType`

  * `String EmailAddress (required, min=1, max=128)`

    The numbers, letters, and symbols used to identify an electronic mail (Email) user within a network.
***
  * `List<String> NoteMessage`

## Database SQL
```sql
CREATE TABLE `emails` (
  `id` INT UNSIGNED NOT NULL AUTO_INCREMENT COMMENT 'Main identifier primary key for the emails table',
  `emailAddress` VARCHAR(128) NOT NULL COMMENT 'The numbers, letters, and symbols used to identify an electronic mail (Email) user within a network.',
  `noteMessage` VARCHAR(80) NULL,
  `contact` INT UNSIGNED NULL COMMENT 'foreign key to a contact record in the contacts table',
  PRIMARY KEY (`id`),
  INDEX `emails_contacts_id_idx` (`contact` ASC),
  CONSTRAINT `emails_contacts_id`
    FOREIGN KEY (`contact`)
    REFERENCES `cdsdirectory`.`contacts` (`id`)
    ON DELETE NO ACTION
    ON UPDATE NO ACTION)
COMMENT = 'This table is derived from the EmailType complexType in the CoreMain_v1.12.0.xsd schema file.';


```