## Directory Server
### Database
* table: organization directory
* table: delivery options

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

