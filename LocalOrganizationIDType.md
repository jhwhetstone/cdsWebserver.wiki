# LocalOrganizationIDType
## org.pesc.core.coremain

The LocalOrganizationIDType class

* `LocalOrganizationIDType`

  * `String LocalOrganizationIDCode (required, min=1, max=35)`

    The unique identifier assigned at a local level, typically for use within a single state or province.

    ***
  * `LocalOrganizationIDCodeQualifierType LocalOrganizationIDQualifier (required Enum.<state code>)`

    Code for US states, etc., and Canadian provinces

## Database SQL
```sql
CREATE TABLE `localorganizationcodequalifier` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT,
  `code` enum('AA','AB','AE','AK','AL','AP','AR','AS','AZ','BC','CA','CO','CT','CZ','DC','DE','FL','FM','GA','GU','HI','IA','ID','IL','IN','KS','KY','LA','MA','MB','MD','ME','MH','MI','MN','MO','MP','MS','MT','NB','NC','ND','NE','NF','NH','NJ','NL','NM','NS','NT','NU','NV','NY','OH','OK','ON','OR','PA','PE','PR','PW','QC','RI','SC','SD','SK','TN','TX','UT','VA','VI','VT','WA','WI','WV','WY','YT','ZZ') NOT NULL COMMENT 'two character code for either a US state, or a Canadian province',
  `name` varchar(45) NOT NULL COMMENT 'descriptive label for the code',
  PRIMARY KEY (`id`),
  UNIQUE KEY `code_UNIQUE` (`code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='This table was derived from the LocalOrganizationIDCodeQualifierType simpleType in the CoreMain_v1.12.0.xsd schema file.\nCodes for US states, etc., and Canadian provinces';

INSERT INTO `localorganizationcodequalifier` (`code`,`name`)
VALUES ('AA', 'Military-Americas'), ('AB', 'Alberta'), ('AE', 'Military-Europe'),
('AK', 'Alaska'), ('AL', 'Alabama'), ('AP', 'Military-Pacific'), ('AR', 'Arkansas'),
('AS', 'American Samoa'), ('AZ', 'Arizona'), ('BC', 'British Columbia'),
('CA', 'California'), ('CO', 'Colorado'), ('CT', 'Connecticut'),
('CZ', 'Canal Zone'), ('DC', 'District Of Columbia'), ('DE', 'Delaware'),
('FL', 'Florida'), ('FM', 'Federated States Of Micronesia'), ('GA', 'Georgia'),
('GU', 'Guam'), ('HI', 'Hawaii'), ('IA', 'Iowa'), ('ID', 'Idaho'), ('IL', 'Illinois'),
('IN', 'Indiana'), ('KS', 'Kansas'), ('KY', 'Kentucky'), ('LA', 'Louisiana'),
('MA', 'Massachusetts'), ('MB', 'Manitoba'), ('MD', 'Maryland'), ('ME', 'Maine'),
('MH', 'Marshall Islands'), ('MI', 'Michigan'), ('MN', 'Minnesota'), ('MO', 'Missouri'),
('MP', 'Northern Mariana Islands'), ('MS', 'Mississippi'), ('MT', 'Montana'), ('NB', 'New Brunswick'),
('NC', 'North Carolina'), ('ND', 'North Dakota'), ('NE', 'Nebraska'), ('NF', 'Newfoundland'),
('NH', 'New Hampshire'), ('NJ', 'New Jersey'), ('NL', 'Newfoundland And Labrador'),
('NM', 'New Mexico'), ('NS', 'Nova Scotia'), ('NT', 'Northwest Territories'),
('NU', 'Nunavut'), ('NV', 'Nevada'), ('NY', 'New York'), ('OH', 'Ohio'), ('OK', 'Oklahoma'),
('ON', 'Ontario'), ('OR', 'Oregon'), ('PA', 'Pennsylvania'), ('PE', 'Prince Edward Island'),
('PR', 'Puerto Rico'), ('PW', 'Republic Of Palau'), ('QC', 'Quebec'), ('RI', 'Rhode Island'),
('SC', 'South Carolina'), ('SD', 'South Dakota'), ('SK', 'Saskatchewan'),
('TN', 'Tennessee'), ('TX', 'Texas'), ('UT', 'Utah'), ('VA', 'Virginia'),
('VI', 'Virgin Islands'), ('VT', 'Vermont'), ('WA', 'Washington'), ('WI', 'Wisconsin'),
('WV', 'West Virginia'), ('WY', 'Wyoming'), ('YT', 'Yukon'), ('ZZ', 'Mutually defined');

CREATE TABLE `localorganizations` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT COMMENT 'Main identifier primary key for the localorganizations table.',
  `localOrganizationIDCode` varchar(35) NOT NULL COMMENT 'The unique identifier assigned at a local level, typically for use within a single state or province.',
  `localOrganizationIDQualifier` int(10) unsigned NOT NULL COMMENT 'Code for US states, etc., and Canadian provinces',
  PRIMARY KEY (`id`),
  UNIQUE KEY `localOrganizationIDCode_UNIQUE` (`localOrganizationIDCode`),
  KEY `localorganizations_localorganizationcodequalifier_id_idx` (`localOrganizationIDQualifier`),
  CONSTRAINT `localorganizations_localorganizationcodequalifier_id` FOREIGN KEY (`localOrganizationIDQualifier`) REFERENCES `localorganizationcodequalifier` (`id`) ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='This table was derived from the LocalOrganizationIDType complexType in the CoreMain_v1.12.0.xsd schema file.';

```
