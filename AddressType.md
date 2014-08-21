# AddressType
## org.pesc.core.coremain

The **AddressType** is a container class for address information. Specifically, as a property of the **[ContactsType](ContactsType)** class.

* AddressType

  * `List<String> AddressLine (required, array limit=3, each array element: min=1, max=40)`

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
  * `String AttentionLine (min=1, max=45)`

    The individual or office name within the postal address where the delivery should be directed.
***
  * `List<String> NoteMessage`

## Database SQL
```sql
CREATE TABLE `stateprovincecodes` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT COMMENT 'Main identifier primary key for the stateprovincecodes table.',
  `code` enum('AA','AB','AE','AK','AL','AP','AR','AS','AZ','BC','CA','CO','CT','CZ','DC','DE','FL','FM','GA','GU','HI','IA','ID','IL','IN','KS','KY','LA','MA','MB','MD','ME','MH','MI','MN','MO','MP','MS','MT','NB','NC','ND','NE','NF','NH','NJ','NL','NM','NS','NT','NU','NV','NY','OH','OK','ON','OR','PA','PE','PR','PW','QC','RI','SC','SD','SK','TN','TX','UT','VA','VI','VT','WA','WI','WV','WY','YT') NOT NULL COMMENT 'Code for a US state or Canadian province.',
  `name` varchar(45) NOT NULL COMMENT 'descriptive name for the code',
  PRIMARY KEY (`id`),
  UNIQUE KEY `code_UNIQUE` (`code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='This table was derived from the StateProvinceCodeType simpleType in the CoreMain_v1.12.0.xsd schema file.\nIt should interconnect with the org.pesc.core.coremain.v1_12.StateProvinceCodeType enum.\nCode for US states, etc., and Canadian provinces';

INSERT INTO `stateprovincecodes` (`code`,`name`)
VALUES ('AA', 'Military-Americas'),('AB', 'Alberta '),('AE', 'Military-Europe'),('AK', 'Alaska '),
('AL', 'Alabama '),('AP', 'Military-Pacific'),('AR', 'Arkansas '),('AS', 'American Samoa '),
('AZ', 'Arizona'),('BC', 'British Columbia'),('CA', 'California'),('CO', 'Colorado'),
('CT', 'Connecticut'),('CZ', 'Canal Zone'),('DC', 'District Of Columbia'),('DE', 'Delaware'),
('FL', 'Florida'),('FM', 'Federated States Of Micronesia'),('GA', 'Georgia'),('GU', 'Guam'),
('HI', 'Hawaii'),('IA', 'Iowa'),('ID', 'Idaho'),('IL', 'Illinois'),('IN', 'Indiana'),
('KS', 'Kansas'),('KY', 'Kentucky'),('LA', 'Louisiana'),('MA', 'Massachusetts'),('MB', 'Manitoba'),
('MD', 'Maryland'),('ME', 'Maine'),('MH', 'Marshall Islands'),('MI', 'Michigan'),('MN', 'Minnesota'),
('MO', 'Missouri'),('MP', 'Northern Mariana Islands'),('MS', 'Mississippi'),('MT', 'Montana'),
('NB', 'New Brunswick'),('NC', 'North Carolina'),('ND', 'North Dakota'),('NE', 'Nebraska'),
('NF', 'Newfoundland'),('NH', 'New Hampshire'),('NJ', 'New Jersey'),('NL', 'Newfoundland And Labrador'),
('NM', 'New Mexico'),('NS', 'Nova Scotia'),('NT', 'Northwest Territories'),('NU', 'Nunavut'),
('NV', 'Nevada'),('NY', 'New York'),('OH', 'Ohio'),('OK', 'Oklahoma'),('ON', 'Ontario'),
('OR', 'Oregon'),('PA', 'Pennsylvania'),('PE', 'Prince Edward Island'),('PR', 'Puerto Rico'),
('PW', 'Republic Of Palau'),('QC', 'Quebec'),('RI', 'Rhode Island'),('SC', 'South Carolina'),
('SD', 'South Dakota'),('SK', 'Saskatchewan'),('TN', 'Tennessee'),('TX', 'Texas'),
('UT', 'Utah'),('VA', 'Virginia'),('VI', 'Virgin Islands'),('VT', 'Vermont'),('WA', 'Washington'),
('WI', 'Wisconsin'),('WV', 'West Virginia'),('WY', 'Wyoming'),('YT', 'Yukon');


CREATE TABLE `countrycodes` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT COMMENT 'Main identifier primary key for the countrycodes table.',
  `code` enum('AD','AE','AF','AG','AI','AL','AM','AN','AO','AQ','AR','AS','AT','AU','AW','AX','AZ','BA','BB','BD','BE','BF','BG','BH','BI','BJ','BL','BM','BN','BO','BR','BS','BT','BV','BW','BY','BZ','CA','CC','CD','CF','CG','CH','CI','CK','CL','CM','CN','CO','CR','CS','CU','CV','CX','CY','CZ','DE','DJ','DK','DM','DO','DZ','EC','EE','EG','EH','ER','ES','ET','FI','FJ','FK','FM','FO','FR','GA','GB','GD','GE','GF','GG','GH','GI','GL','GM','GN','GP','GQ','GR','GS','GT','GU','GW','GY','HK','HM','HN','HR','HT','HU','ID','IE','IL','IM','IN','IO','IQ','IR','IS','IT','JE','JM','JO','JP','KE','KG','KH','KI','KM','KN','KP','KR','KW','KY','KZ','LA','LB','LC','LI','LK','LR','LS','LT','LU','LV','LY','MA','MC','MD','ME','MF','MG','MH','MK','ML','MM','MN','MO','MP','MQ','MR','MS','MT','MU','MV','MW','MX','MY','MZ','NA','NC','NE','NF','NG','NI','NL','NO','NP','NR','NU','NZ','OM','PA','PE','PF','PG','PH','PK','PL','PM','PN','PR','PS','PT','PW','PY','QA','RE','RO','RS','RU','RW','SA','SB','SC','SD','SE','SG','SH','SI','SJ','SK','SL','SM','SN','SO','SR','ST','SV','SY','SZ','TC','TD','TF','TG','TH','TJ','TK','TL','TM','TN','TO','TR','TT','TV','TW','TZ','UA','UG','UM','US','UY','UZ','VA','VC','VE','VG','VI','VN','VU','WF','WS','YE','YT','ZA','ZM','ZW') NOT NULL COMMENT 'ISO 3166-1 alpha-2 standard code',
  `name` varchar(50) NOT NULL COMMENT 'descriptive name for the code',
  PRIMARY KEY (`id`),
  UNIQUE KEY `code_UNIQUE` (`code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='This table was derived from the CountryCodeType simpleType in the CoreMain_v1.12.0.xsd schema file.\nIt should interconnect with the org.pesc.core.coremain.v1_12.CountryCodeType enum.\nCodes indicaticating Country. Use ISO 3166-1 alpha-2 standard. The codes are available at http://www.iso.org';

INSERT INTO `countrycodes` (`code`,`name`)
VALUES ('AD', 'Andorra'),('AE', 'United Arab Emirates'),('AF', 'Afghanistan'),('AG', 'Antigua And Barbuda'),
('AI', 'Anguilla'),('AL', 'Albania'),('AM', 'Armenia'),('AN', 'Netherlands Antilles'),('AO', 'Angola'),
('AQ', 'Antarctica'),('AR', 'Argentina'),('AS', 'American Samoa'),('AT', 'Austria'),('AU', 'Australia'),
('AW', 'Aruba'),('AX', 'Aland Islands'),('AZ', 'Azerbaijan'),('BA', 'Bosnia And Herzegovina'),
('BB', 'Barbados'),('BD', 'Bangladesh'),('BE', 'Belgium'),('BF', 'Burkina Faso'),('BG', 'Bulgaria'),
('BH', 'Bahrain'),('BI', 'Burundi'),('BJ', 'Benin'),('BL', 'Saint Barthelemy'),('BM', 'Bermuda'),
('BN', 'Brunei Darussalam'),('BO', 'Bolivia'),('BR', 'Brazil'),('BS', 'Bahamas'),('BT', 'Bhutan'),
('BV', 'Bouvet Island'),('BW', 'Botswana'),('BY', 'Belarus'),('BZ', 'Belize'),('CA', 'Canada'),
('CC', 'Cocos (Keeling) Islands'),('CD', 'Congo, The Democratic Republic Of The'),('CF', 'Central African Republic'),
('CG', 'Congo'),('CH', 'Switzerland'),('CI', 'Cote D\'ivoire'),('CK', 'Cook Islands'),('CL', 'Chile'),
('CM', 'Cameroon'),('CN', 'China'),('CO', 'Colombia'),('CR', 'Costa Rica'),('CS', 'Serbia And Montenegro {REMOVE FROM FUTURE RELEASE}'),
('CU', 'Cuba'),('CV', 'Cape Verde'),('CX', 'Christmas Island'),('CY', 'Cyprus'),('CZ', 'Czech Republic'),
('DE', 'Germany'),('DJ', 'Djibouti'),('DK', 'Denmark'),('DM', 'Dominica'),('DO', 'Dominican Republic'),
('DZ', 'Algeria'),('EC', 'Ecuador'),('EE', 'Estonia'),('EG', 'Egypt'),('EH', 'Western Sahara'),
('ER', 'Eritrea'),('ES', 'Spain'),('ET', 'Ethiopia'),('FI', 'Finland'),('FJ', 'Fiji'),
('FK', 'Falkland Islands (Malvinas)'),('FM', 'Micronesia, Federated States Of'),('FO', 'Faroe Islands'),
('FR', 'France'),('GA', 'Gabon'),('GB', 'United Kingdom'),('GD', 'Grenada'),('GE', 'Georgia'),
('GF', 'French Guiana'),('GG', 'Guernsey'),('GH', 'Ghana'),('GI', 'Gibraltar'),('GL', 'Greenland'),
('GM', 'Gambia'),('GN', 'Guinea'),('GP', 'Guadeloupe'),('GQ', 'Equatorial Guinea'),('GR', 'Greece'),
('GS', 'South Georgia And The South Sandwich Islands'),('GT', 'Guatemala'),('GU', 'Guam'),
('GW', 'Guinea - Bissau'),('GY', 'Guyana'),('HK', 'Hong Kong'),('HM', 'Heard Island And Mcdonald Islands'),
('HN', 'Honduras'),('HR', 'Croatia'),('HT', 'Haiti'),('HU', 'Hungary'),('ID', 'Indonesia'),
('IE', 'Ireland'),('IL', 'Israel'),('IM', 'Isle of Man'),('IN', 'India'),('IO', 'British Indian Ocean Territory'),
('IQ', 'Iraq'),('IR', 'Iran, Islamic Republic Of'),('IS', 'Iceland'),('IT', 'Italy'),('JE', 'Jersey'),
('JM', 'Jamaica'),('JO', 'Jordan'),('JP', 'Japan'),('KE', 'Kenya'),('KG', 'Kyrgyzstan'),('KH', 'Cambodia'),
('KI', 'Kiribati'),('KM', 'Comoros'),('KN', 'Saint Kitts And Nevis'),('KP', 'Korea, Democratic People's Republic Of'),
('KR', 'Korea, Republic Of'),('KW', 'Kuwait'),('KY', 'Cayman Islands'),('KZ', 'Kazakhstan'),
('LA', 'Lao People\'s Democratic Republic'),('LB', 'Lebanon'),('LC', 'Saint Lucia'),('LI', 'Liechtenstein'),
('LK', 'Sri Lanka'),('LR', 'Liberia'),('LS', 'Lesotho'),('LT', 'Lithuania'),('LU', 'Luxembourg'),
('LV', 'Latvia'),('LY', 'Libyan Arab Jamahiriya'),('MA', 'Morocco'),('MC', 'Monaco'),
('MD', 'Moldova, Republic Of'),('ME', 'Montenegro'),('MF', 'Saint Martin'),('MG', 'Madagascar'),
('MH', 'Marshall Islands'),('MK', 'Macedonia, The Former Yugoslav Republic Of'),('ML', 'Mali'),
('MM', 'Myanmar'),('MN', 'Mongolia'),('MO', 'Macao'),('MP', 'Northern Mariana Islands'),('MQ', 'Martinique'),
('MR', 'Mauritania'),('MS', 'Montserrat'),('MT', 'Malta'),('MU', 'Mauritius'),('MV', 'Maldives'),
('MW', 'Malawi'),('MX', 'Mexico'),('MY', 'Malaysia'),('MZ', 'Mozambique'),('NA', 'Namibia'),
('NC', 'New Caledonia'),('NE', 'Niger'),('NF', 'Norfolk Island'),('NG', 'Nigeria'),('NI', 'Nicaragua'),
('NL', 'Netherlands'),('NO', 'Norway'),('NP', 'Nepal'),('NR', 'Nauru'),('NU', 'Niue'),('NZ', 'New Zealand'),
('OM', 'Oman'),('PA', 'Panama'),('PE', 'Peru'),('PF', 'French Polynesia'),('PG', 'Papua New Guinea'),
('PH', 'Philippines'),('PK', 'Pakistan'),('PL', 'Poland'),('PM', 'Saint Pierre And Miquelon'),
('PN', 'Pitcairn'),('PR', 'Puerto Rico'),('PS', 'Palestinian Territory, Occupied'),('PT', 'Portugal'),
('PW', 'Palau'),('PY', 'Paraguay'),('QA', 'Qatar'),('RE', 'Reunion'),('RO', 'Romania'),('RS', 'Serbia'),
('RU', 'Russian Federation'),('RW', 'Rwanda'),('SA', 'Saudi Arabia'),('SB', 'Solomon Islands'),
('SC', 'Seychelles'),('SD', 'Sudan'),('SE', 'Sweden'),('SG', 'Singapore'),('SH', 'Saint Helena'),
('SI', 'Slovenia'),('SJ', 'Svalbard And Jan Mayen'),('SK', 'Slovakia'),('SL', 'Sierra Leone'),
('SM', 'San Marino'),('SN', 'Senegal'),('SO', 'Somalia'),('SR', 'Suriname'),('ST', 'Sao Tome And Principe'),
('SV', 'El Salvador'),('SY', 'Syrian Arab Republic'),('SZ', 'Swaziland'),('TC', 'Turks And Caicos Islands'),
('TD', 'Chad'),('TF', 'French Southern Territories'),('TG', 'Togo'),('TH', 'Thailand'),
('TJ', 'Tajikistan'),('TK', 'Tokelau'),('TL', 'Timor - Leste'),('TM', 'Turkmenistan'),
('TN', 'Tunisia'),('TO', 'Tonga'),('TR', 'Turkey'),('TT', 'Trinidad And Tobago'),('TV', 'Tuvalu'),
('TW', 'Taiwan, Province Of China'),('TZ', 'Tanzania, United Republic Of'),('UA', 'Ukraine'),
('UG', 'Uganda'),('UM', 'United States Minor Outlying Islands'),('US', 'United States'),('UY', 'Uruguay'),
('UZ', 'Uzbekistan'),('VA', 'Holy See (Vatican City State)'),('VC', 'Saint Vincent And The Grenadines'),
('VE', 'Venezuela'),('VG', 'Virgin Islands, British'),('VI', 'Virgin Islands, U.S.'),('VN', 'Viet Nam'),
('VU', 'Vanuatu'),('WF', 'Wallis And Futuna'),('WS', 'Samoa'),('YE', 'Yemen'),('YT', 'Mayotte'),
('ZA', 'South Africa'),('ZM', 'Zambia'),('ZW', 'Zimbabwe');

CREATE TABLE `addresses` (
  `id` int(10) unsigned NOT NULL AUTO_INCREMENT COMMENT 'Main identifier primary key for the addresses table.',
  `addressLine` varchar(120) NOT NULL COMMENT 'Local delivery information such as street, building number, PO box, or apartment portion of a postal address.',
  `city` varchar(30) NOT NULL COMMENT 'The city portion of the Address.',
  `postalCode` varchar(17) NOT NULL COMMENT 'The postal code portion of the Address.',
  `stateProvinceCode` int(10) unsigned NOT NULL COMMENT 'Code for US states, etc., and Canadian provinces',
  `stateProvince` varchar(30) DEFAULT NULL COMMENT 'The literal name of the state, province or terriotory of a postal address. Use for addresses outside US or Canada.',
  `countryCode` int(10) unsigned NOT NULL COMMENT 'Code indicaticating Country. Use ISO 3166-1 alpha-2 standard. The codes are available at http://www.iso.org',
  `effectiveDate` timestamp NULL DEFAULT CURRENT_TIMESTAMP COMMENT 'The effective date of the Address',
  `expirationDate` timestamp NULL DEFAULT NULL COMMENT 'The expiration date of the address',
  `attentionLine` varchar(45) DEFAULT NULL COMMENT 'The individual or office name within the postal address where the delivery should be directed.',
  `contact` int(10) unsigned DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `addresses_stateprovincecodes_id_idx` (`stateProvinceCode`),
  KEY `addresses_countrycodees_id_idx` (`countryCode`),
  KEY `addresses_contacts_id_idx` (`contact`),
  CONSTRAINT `addresses_contacts_id` FOREIGN KEY (`contact`) REFERENCES `contacts` (`id`) ON DELETE SET NULL ON UPDATE NO ACTION,
  CONSTRAINT `addresses_countrycodees_id` FOREIGN KEY (`countryCode`) REFERENCES `countrycodes` (`id`) ON UPDATE NO ACTION,
  CONSTRAINT `addresses_stateprovincecodes_id` FOREIGN KEY (`stateProvinceCode`) REFERENCES `stateprovincecodes` (`id`) ON UPDATE NO ACTION
) ENGINE=InnoDB DEFAULT CHARSET=utf8 COMMENT='This table was derived from the AddressType complexType in the CoreMain_v1.12.0.xsd schema file.';

```