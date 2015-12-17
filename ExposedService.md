# **Exposed services**

## **User interface: UI**
* Allow the user to visualize and insert/modify data
* Connect to the PCS
* Receive reminders
* Visualize graph (e.g weight lose)
* User registration

## **Process Centric Services: PCS**
* Routing the data from UI to next service
* Send data to BLS in the case of data that should be processed and analyzed(GET/DELETE)
* Send data to SS in the case of data that don’t need to be processed (e.g POST and PUT)

## **Business Logic Services: BLS**
* Elaborate the incoming data from PCS
* Send request data to the SS
* Send response data to the PCS
* Elaborate the response data from SS
* Do all the computations (e.g. if the targets are reached...)

## **Storage Services: SS**
* Router layer that forwards requests and responses to the right layer
* If we are requesting an internal data source then go to LDS
* otherwise if the request is an external data then the request is forwarded to the AS
## **Local Database Services: LDS**
* Elaborates incoming requests from SS
* Manages and interacts with the local database
CRUD

## **Adapter Services: AS**
* Requests an external services
* Data external sources
* Service that provides
* motivation phrases
* pics from instagram
