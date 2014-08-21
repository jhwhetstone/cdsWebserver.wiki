# AccreditationType
## org.pesc.core.coremain

Accreditation Organization: This will be used to house the Accrediting Body and the Accrediting Body Name if the Accrediting Body Acronym is not known, represented by "Other"

* `AccreditationType`

 * `AccreditationTypeType AccreditingBodyCode (Enum.<Accrediting Body Code>)`

    Acronym Enumerated List of values of the different Accrediting Bodies including "Other" for not known
***
 * `String AccreditingBodyName (min=1, max=80)`

    If AccreditingBody Acronym is Other, use this optional text field (max length = 80) to enter the Accrediting Body Name.
***
 * `List<String> NoteMessage`


## Database SQL
```sql
CREATE TABLE `accreditingbodycodes` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT COMMENT 'Main identifier primary key for the accreditingbodycodes table.',
  `code` enum('MSA','NCA-CASI','NCA-HLC','NEASC-CIHE','NEASC-CTCI','NWCCU','Other','SACS','WASC-ACCJC','WASC-ACSCU') NOT NULL COMMENT 'Code field for the accrediting body.',
  `name` varchar(256) NOT NULL COMMENT 'Descriptive name for accrediting body code.',
  PRIMARY KEY (`id`),
  UNIQUE KEY `code_UNIQUE` (`code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='This table was derived from the AccreditationTypeType simpleType in the CoreMain_v1.12.0.xsd schema file.\nMSA - Middle States Association of Colleges and Schools, Commission on Higher Education\nNWCCU - Northwest Commission on Colleges and Universities\nNCA-HLC - North Central Association of Colleges and Schools, Higher Learning Commission\nNCA-CASI - North Central Association of Colleges and Schools, Commission on Accreditation and School Improvement, Board of Trustees\nNEASC-CIHE - New England Association of Schools and Colleges, Inc., Commission on Institutions of Higher Education\nNEASC-CTCI - New England Association of Schools and Colleges, Inc., Commission on Technical and Career Institutions\nSACS - Southern Association of Colleges and Schools, Commission on Colleges\nWASC-ACCJC - Western Association of Schools and Colleges, Accrediting Commission for Community and Junior Colleges\nWASC-ACSCU - Western Association of Schools and Colleges, Accrediting Commission for Senior Colleges and Universities\nOTHER - Use AccreditationTypeName to enter Accrediting body other than listed.';

INSERT INTO `cdsdirectory`.`accreditingbodycodes` (`code`, `name`) VALUES ('MSA', 'Middle States Association of Colleges and Schools, Commission on Higher Education');
INSERT INTO `cdsdirectory`.`accreditingbodycodes` (`code`, `name`) VALUES ('NWCCU', 'Northwest Commission on Colleges and Universities');
INSERT INTO `cdsdirectory`.`accreditingbodycodes` (`code`, `name`) VALUES ('NCA-HLC', 'North Central Association of Colleges and Schools, Higher Learning Commission');
INSERT INTO `cdsdirectory`.`accreditingbodycodes` (`code`, `name`) VALUES ('NCA-CASI', 'North Central Association of Colleges and Schools, Commission on Accreditation and School Improvement, Board of Trustees');
INSERT INTO `cdsdirectory`.`accreditingbodycodes` (`code`, `name`) VALUES ('NEASC-CIHE', 'New England Association of Schools and Colleges, Inc., Commission on Institutions of Higher Education');
INSERT INTO `cdsdirectory`.`accreditingbodycodes` (`code`, `name`) VALUES ('NEASC-CTCI', 'New England Association of Schools and Colleges, Inc., Commission on Technical and Career Institutions');
INSERT INTO `cdsdirectory`.`accreditingbodycodes` (`code`, `name`) VALUES ('SACS', 'Southern Association of Colleges and Schools, Commission on Colleges');
INSERT INTO `cdsdirectory`.`accreditingbodycodes` (`code`, `name`) VALUES ('WASC-ACCJC', 'Western Association of Schools and Colleges, Accrediting Commission for Community and Junior Colleges');
INSERT INTO `cdsdirectory`.`accreditingbodycodes` (`code`, `name`) VALUES ('WASC-ACSCU', 'Western Association of Schools and Colleges, Accrediting Commission for Senior Colleges and Universities');
INSERT INTO `cdsdirectory`.`accreditingbodycodes` (`code`, `name`) VALUES ('OTHER', 'Use AccreditationTypeName to enter Accrediting body other than listed.');

CREATE TABLE `accreditations` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT COMMENT 'Main identifier primary key fot the accreditations table.',
  `accreditingBodyCode` int(10) unsigned NOT NULL COMMENT 'Acronym Enumerated List of values of the different Accrediting Bodies including "Other" for not known',
  `accreditingBodyName` varchar(80) DEFAULT NULL COMMENT 'If AccreditingBody Acronym is Other, use this optional text field (max length = 80) to enter the Accrediting Body Name.',
  `noteMessage` varchar(80) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `accreditations_accreditingbodycodes_id_idx` (`accreditingBodyCode`),
  CONSTRAINT `accreditations_accreditingbodycodes_id` FOREIGN KEY (`accreditingBodyCode`) REFERENCES `accreditingbodycodes` (`id`) ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='This table was derived from the AccreditationType complextType in the CoreMain_v1.12.0.xsd schema file.\nAccreditation Organization: This will be used to house the Accrediting Body and the Accrediting Body Name if the Accrediting Body Acronym is not known, represented by "Other"';
```