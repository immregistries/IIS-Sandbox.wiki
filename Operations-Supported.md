The IIS Sandbox supports several testing modes and operations. 

# Basic Operations Supported

## Authentication

Creating an account is very simple. Just submit a request with a new Facility Id and an access account with be created using the given username and password as the access credentials. Then access to the data for that Facility is now only given to those requests that have the right username and password. Setting up additional accounts for this facility are not currently supported. The data that is submitted is not merged or matched with data sent by other facilities. Each facility acts as if it were its own IIS. 

## VXU & ACK

The vaccines and patient information is stored for later retrieval. 

## QBP & RSP

All RSP types are supported. Records that were previously submitted can be queried out. The query rules are as follows:

* Exact Match: The patient can be queried back out again using the original Medical Record Number (MR). There is also a check to verify that the other information on the patient mostly matches with what is on the record. 

* Possible Match: If no exact match is found then it looks for all records (for this facility) that have the same date of birth and either the same last name or same first name. 

* Force Possible Match: If the middle name in the query parameters is "Multi" and an exact match is found, the returned result will list two possible matches with the same record listed twice. This is to allow for testing of the multiple match scenario without having to setup a multiple records to match in the system. 

# Flavors of Response

# Forcing a Multi Match

Any query that returns a match can be forced to return a multiple match. Simply indicate the middle name as "Multi" and if a match occurs it will return it as two patients that should be selected between. 