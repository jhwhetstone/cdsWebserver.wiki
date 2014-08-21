# OrganizationType
## org.pesc.sector.academicrecord

The **OrganizationType** class is the parent class of an organization record in the directory server.

* `OrganizationType`
  * `String OPEID (min=3, max=8)`
  
    The unique identifier assigned by the Office of Postsecondary Education for each data exchange partner.

    ***
  * `String NCHELPID (min=3, max=8)`

    ***
  * `String IPEDS (min=6, max=6)`
  
     The unique identifier assigned by National Center for Education Statistics for each data exchange partner.

    ***
  * `String ATP (min=6, max=6)`
  
     The unique identifier assigned by the College Board for each data exchange partner.

    ***
  * `String FICE (min=6, max=6)`
  
     The unique identifier once maintained by the National Center for Education Statistics for each data exchange partner.

    ***
  * `String ACT (min=4, max=4)`
  
     The unique identifier assigned by American College Testing available at www.act.org

    ***
  * `String CCD (min=12, max=12)`
  
     The unique identifier assigned by National Center for Education Statistics as the Common Core of Data for each data exchange partner.

    ***
  * `String PSS (min=8, max=8)`

    ***
  * `String CEEBACT min=6, max=6)`
  
     The unique identifier assigned by the College Entrance Examining Board and ACT for each data exchange partner.

    ***
  * `String CSIS (min=6, max=6)`
  
     The unique identifier assigned by the Statistics Canada Canadian College Student Information System for each data exchange partner.  As of January 2009, this Type definition is marked as deprecated and will be removed in a future release

    ***
  * `String USIS (min=6, max=6)`
  
     The unique identifier assigned by the Statistics Canada University Student Information System for each data exchange partner.  As of January 2009, this Type definition is marked as deprecated and will be removed in a future release

    ***
  * `String ESIS (min=8, max=8)`
  
     The unique identifier assigned by the Statistics Canada Enhanced Student Information System for each data exchange partner.

    ***
  * `String PSIS (min=8, max=8)`
  
     The unique identifier assigned by the Statistics Canada Postsecondary Student Information System for each data exchange partner.

    ***
  * `String DUNS (min=9, max=9)`
  
     Data Universal Numbering System (DUNS), unique nine character company identification number issued by Dun and Bradstreet Corporation.

    ***
  * `String MutuallyDefined (min=1, max=60)`
  
     The unique identifier assigned by the trading organizations for institutions that have no defined ID

    ***
  * `LocalOrganizationIDType LocalOrganizationID `
    
    See [LocalOrganizationIDType](LocalOrganizationIDType)

    ***   
  * `String OrganizationName (min=1, max=60)`
    
    Name of Non-person entity such as Organization, Institution, Agency or Business.

    ***
  * `List<ContactsType> Contacts`
    
    See [ContactsType](ContactsType)

    ***
  * `AccreditationType Accreditation`
    
    See [AccreditationType](AccreditationType)

    *** 
  * `List<String> NoteMessage` (min=1, max=80, ws=preserve)

## Database SQL
```sql
CREATE TABLE `organizations` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT COMMENT 'Main identifier primary key for the organizations table.',
  `opeid` varchar(8) DEFAULT NULL COMMENT 'The unique identifier assigned by the Office of Postsecondary Education for each data exchange partner.',
  `nchelpid` varchar(8) DEFAULT NULL,
  `ipeds` varchar(6) DEFAULT NULL COMMENT 'The unique identifier assigned by National Center for Education Statistics for each data exchange partner.',
  `atp` varchar(6) DEFAULT NULL COMMENT 'The unique identifier assigned by the College Board for each data exchange partner.',
  `fice` varchar(6) DEFAULT NULL COMMENT 'The unique identifier once maintained by the National Center for Education Statistics for each data exchange partner.',
  `act` varchar(4) DEFAULT NULL COMMENT 'The unique identifier assigned by American College Testing available at www.act.org',
  `ccd` varchar(12) DEFAULT NULL COMMENT 'The unique identifier assigned by National Center for Education Statistics as the Common Core of Data for each data exchange partner.',
  `pss` varchar(8) DEFAULT NULL,
  `ceebact` varchar(6) DEFAULT NULL COMMENT 'The unique identifier assigned by the College Entrance Examining Board and ACT for each data exchange partner.',
  `csis` varchar(6) DEFAULT NULL COMMENT 'The unique identifier assigned by the Statistics Canada Canadian College Student Information System for each data exchange partner. As of January 2009, this Type definition is marked as deprecated and will be removed in a future release',
  `usis` varchar(6) DEFAULT NULL COMMENT 'The unique identifier assigned by the Statistics Canada University Student Information System for each data exchange partner. As of January 2009, this Type definition is marked as deprecated and will be removed in a future release',
  `esis` varchar(8) DEFAULT NULL COMMENT 'The unique identifier assigned by the Statistics Canada Enhanced Student Information System for each data exchange partner.',
  `psis` varchar(8) DEFAULT NULL COMMENT 'The unique identifier assigned by the Statistics Canada Postsecondary Student Information System for each data exchange partner.',
  `duns` varchar(9) DEFAULT NULL COMMENT 'Data Universal Numbering System (DUNS), unique nine character company identification number issued by Dun and Bradstreet Corporation.',
  `mutuallyDefined` varchar(60) DEFAULT NULL COMMENT 'The unique identifier assigned by the trading organizations for institutions that have no defined ID',
  `localOrganization` int(10) unsigned DEFAULT NULL COMMENT 'Foreign key to localorganizations table record.',
  `organizationName` varchar(60) DEFAULT NULL COMMENT 'Name of Non-person entity such as Organization, Institution, Agency or Business.',
  `accreditation` int(10) unsigned DEFAULT NULL COMMENT 'Foreign key to accreditation table record.',
  `noteMessage` varchar(80) DEFAULT NULL COMMENT 'Not sure if this column is needed (for any schema to db table?)',
  PRIMARY KEY (`id`),
  KEY `organizations_accreditations_id_idx` (`accreditation`),
  KEY `organizations_localorganizations_id_idx` (`localOrganization`),
  CONSTRAINT `organizations_localorganizations_id` FOREIGN KEY (`localOrganization`) REFERENCES `localorganizations` (`id`) ON DELETE SET NULL ON UPDATE NO ACTION,
  CONSTRAINT `organizations_accreditations_id` FOREIGN KEY (`accreditation`) REFERENCES `accreditations` (`id`) ON DELETE SET NULL ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='This table is derived from the OrganizationType schema complexType defined in AcademicRecord_v1.7.0.xsd';

```
