# OrganizationType
## org.pesc.sector.academicrecord

The **OrganizationType** class is the parent class of an organization record in the directory server.

* `OrganizationType`
  * `String OPEID`
  
    The unique identifier assigned by the Office of Postsecondary Education for each data exchange partner.

  * `String NCHELPID (min=3, max=8)`
  
  * `String IPEDS (min=6, max=6)`
  
     The unique identifier assigned by National Center for Education Statistics for each data exchange partner.

  * `String ATP (min=6, max=6)`
  
     The unique identifier assigned by the College Board for each data exchange partner.

  * `String FICE (min=6, max=6)`
  
     The unique identifier once maintained by the National Center for Education Statistics for each data exchange partner.

  * `String ACT (min=4, max=4)`
  
     The unique identifier assigned by American College Testing available at www.act.org
  * `String CCD (min=12, max=12)
  
     The unique identifier assigned by National Center for Education Statistics as the Common Core of Data for each data exchange partner.

  * `String PSS (min=8, max=8)`
  
  * `String CEEBACT min=6, max=6)`
  
     The unique identifier assigned by the College Entrance Examining Board and ACT for each data exchange partner.

  * `String CSIS (min=6, max=6)`
  
     The unique identifier assigned by the Statistics Canada Canadian College Student Information System for each data exchange partner.  As of January 2009, this Type definition is marked as deprecated and will be removed in a future release

  * `String USIS (min=6, max=6)`
  
     The unique identifier assigned by the Statistics Canada University Student Information System for each data exchange partner.  As of January 2009, this Type definition is marked as deprecated and will be removed in a future release

  * `String ESIS (min=8, max=8)`
  
     The unique identifier assigned by the Statistics Canada Enhanced Student Information System for each data exchange partner.

  * `String PSIS (min=8, max=8)`
  
     The unique identifier assigned by the Statistics Canada Postsecondary Student Information System for each data exchange partner.

  * `String DUNS (min=9, max=9)`
  
     Data Universal Numbering System (DUNS), unique nine character company identification number issued by Dun and Bradstreet Corporation.
  * `String MutuallyDefined (min=1, max=60)`
  
     The unique identifier assigned by the trading organizations for institutions that have no defined ID

  * `LocalOrganizationIDType LocalOrganizationID `
    
    See [LocalOrganizationIDType](LocalOrganizationIDType)
    
    * `String LocalOrganizationIDCode (min=1, max=35)`
      
      The unique identifier assigned at a local level, typically for use within a single state or province.
      
    * `LocalOrganizationIDCodeQualifierType LocalOrganizationIDQualifier (Enum)`
      
      Code for US states, etc., and Canadian provinces
      
  * `List<String> OrganizationName (min=1, max=60)`
    
    Name of Non-person entity such as Organization, Institution, Agency or Business.

  * `List<ContactsType> Contacts`
    
    See [ContactsType](ContactsType)

  * `AccreditationType Accreditation`
    
    See [AccreditationType](AccreditationType)
    
  * `List<String> NoteMessage` (min=1, max=80, ws=preserve)