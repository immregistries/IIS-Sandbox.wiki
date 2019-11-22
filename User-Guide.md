The IIS Sandbox supports several testing modes and operations. 

# Operations Supported

## Send Now

Both update (VXU) and query (QBP) messages can be submitted at any time. 

## Status

Here you can search through messages you recently submitted. The last 500 you submitted are available to search. 

## CDC WSDL

This is the end point that you should point external systems to for testing. This menu option will also allow you to find the CDC WSDL.  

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

For testing purposes the IIS Sandbox can be induced to behave in different non-standard ways. This is determined by the name of the facility that you are submitting to:

* **Lime**: Responses will not include some non-critical required fields
* **Coconut**: Forecast never be returned, IIS doesn't support forecasting
* **Orange**: Z32 is always returned for query matches, even if it should be a Z42
* **Lemon**: Vaccinations are randomly not returned, this IIS appears to not reliably store information

So if you wanted a system that didn't support forecasting then you might submit to a facility named "Smith Coconut Family". As long as the word "Coconut" appears somewhere in the name then the IIS Sandbox will follow those rules. 

# Forcing a Multi Match

Any query that returns a match can be forced to return a multiple match. Simply indicate the middle name as "Multi" and if a match occurs it will return it as two patients that should be selected between. 