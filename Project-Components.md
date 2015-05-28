## Directory Server
### Database
#### Entity Code Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
entity_code | tinyint(2) | Yes |  | 
description | text | Yes |  | 
created_time | timestamp | Yes | CURRENT_TIMESTAMP | 
modified_time | timestamp | Yes | CURRENT_TIMESTAMP | on update CURRENT_TIMESTAMP 

#### Document Format Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
format_name | varchar(18) | Yes |  | 
format_description | text | No | Null | 
format_inuse_count | tinyint(2) | Yes | 0 | 
created_time | timestamp | Yes | CURRENT_TIMESTAMP | 
modified_time | timestamp | Yes | CURRENT_TIMESTAMP | on update CURRENT_TIMESTAMP 

#### Delivery Methods Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
method | varchar(50) | Yes | | 

#### Organizations Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
directory_id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
organization_id | varchar(35) | Yes |  | 
organization_id_type | varchar(10) | Yes | | 
organization_name | varchar(60) | Yes | | 
organization_subcode | varchar(50) | No | Null | 
entity_id | int(11) unsigned | Yes | 1 | Foreign Key to Entities Table
organization_ein | varchar(11) | Yes | | 
organization_site_url | varchar(255) | Yes | | 
description | text | No | Null | 
terms_of_use | text | Yes | | 
privacy_policy | text | Yes | | 
created_time | timestamp | Yes | CURRENT_TIMESTAMP | 
modified_time | timestamp | Yes | CURRENT_TIMESTAMP | on update CURRENT_TIMESTAMP 

#### Contacts Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
contact_id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
contact_name | varchar(50) | Yes | | 
contact_title | varchar(50) | Yes | | 
contact_type | varchar(50) | Yes | | 
email | varchar(128) | Yes | | 
phone_1 | varchar(20) | Yes | | 
phone_2 | varchar(20) | No | Null | 
street_address_1 | varchar(100) | Yes | | 
street_address_2 | varchar(100) | Yes | | 
street_address_3 | varchar(100) | No | Null | 
street_address_4 | varchar(100) | No | Null | 
city | varchar(50) | Yes | | 
state | varchar(50) | Yes | | 
zip | carchar(20) | Yes | | 
county | varchar(50) | Yes | | 
directory_id | int(11) unsigned | Yes | | Foreign Key to Organizations table
created_time | timestamp | Yes | CURRENT_TIMESTAMP | 
modified_time | timestamp | Yes | CURRENT_TIMESTAMP | on update CURRENT_TIMESTAMP 

#### Delivery Options Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
member_id | int(11) unsigned | Yes | | Foreign Key to Organizations table 
format_id | int(11) unsigned | Yes | | Foreign Key to Document Formats table 
webservice_url | varchar(256) | No | Null | 
delivery_method_id | int(11) unsigned | Yes | | Foreign Key to Delivery Methods table 
delivery_confirm | bit(1) | No | Null | 
error | bit(1) | No | Null | 
operational_status | enum('INACTIVE','ACTIVE','OUTAGE') | Yes | | 

#### Credentials Table
Field | Type | Not Null | Default | Info 
--- | --- | --- | --- | --- 
authentication_id | int(11) unsigned | Yes |  | Primary Key, Auto Increment 
username | varchar(128) | Yes | | 
password | varchar(128) | Yes | | 
enabled | tinyint(1) | Yes | | 
public_key | varchar(1024) | Yes | | 
digital_signature | varchar(1024) | Yes | | 
authentication_type | varchar(56) | Yes | | 
directory_id | int(11) unsigned | Yes | | Foreign Key to the Organizations table
created_time | timestamp | Yes | CURRENT_TIMESTAMP | 
modified_time | timestamp | Yes | CURRENT_TIMESTAMP | on update CURRENT_TIMESTAMP 


### Web Services
Responds To (from Network Server):
* Get Organization List
* Get Delivery Location
* Get Delivery Options

Responds To (manager apps on Directory Server):
* Update Organization Directory
* Update Local Options

### Web App Front-Ends:
* System Manager
* CDS Server Manager


***

## Network Server
### Database
* table: transaction history

### Web Services
Network Server to Network Server:
* SEND

Request/Response:
* Get Transaction History
* Get Organizations
* Get Delivery Location
* Get Delivery Options

### Web App Front-Ends:
* Vendor
* Client
* Manager

