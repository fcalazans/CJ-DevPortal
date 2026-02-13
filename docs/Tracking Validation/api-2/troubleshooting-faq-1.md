---
title: Troubleshooting & FAQ
deprecated: false
hidden: false
icon: far fa-seal-exclamation
metadata:
  robots: index
---
Error Handling
Real-Time Validation Errors
You will receive an immediate response from the API for all errors that relate to the API schema, authentication, authorization, and certain field-level validation. The API follows typical graphQl validation rules and processes errors in this general order:

Authentication
Schema Validation
Authorization
Additional Field-Level Validation
If your request has multiple errors in it, you will see errors in the order listed above. That means that if you have an authentication error, you will not see schema errors until the authentication error is fixed. If you have schema errors, you will not see authorization or field-level errors until the schema errors are fixed, and so on.

<br />

Authentication
Error Description	Error Message
Missing authentication token	"Missing Token"
Invalid authentication token	"Invalid Token"
Authorization
Error Description	Error Message
Enterprise ID is not associated with authentication token provided	"Unauthorized"
Malformed request structure
Error Description	Error Message
Incorrectly formatted request	"Invalid Syntax"
Schema validations
Error Description	Error Message
Missing required fields	"Validation error of type WrongType: argument ... is missing required fields $FIELDS"
Incorrect data format/type	"Validation error of type WrongType: argument ... with value ... is not a valid $FIELD_TYPE"
Incorrect entry for value-restricted field	"Validation error of type WrongType: argument ... is not a valid $FIELD_Value"
Unsupported field names	"Validation error of type WrongType: argument ... with value ... contains a field not in $QUERY_TYPE"
Additional field-level validation
Error Description	Error Message
Too many items	"Order may not have more than 100 items"
Event Time or Update Time in the future	"Order may not have a eventTime/updateTime in the future"
Generic Errors
Error Description	Error Message
Excessive Load	504 error code
This is a generic error, but it may be caused by excessive load on the CJ system. Please reduce the number of records to 10,000 or less and resubmit.

Processing requests
When your Tracking API request is sent successfully, that request is sent to our order processing system that will validate whether your new order or order change can be processed. This system validates things like the following:

Does this order already exist in our system?
For new orders we will use the duplicate order ID logic that applies for the advertisers program
For order restatements and cancellations we must find the order and it must be a commissionable order
Can this order be restated or cancelled?
The order must not be locked or closed
Does the Action ID belong to the advertiser?
The Action ID must belong to same account as the Enterprise ID provided in the request
Are the requested changes valid?
restatements cannot change a commissionable order to be non-commissionable
restatements cannot change the publisher who earns a commission
If the order has an open-ended locking cycle, was a Status field passed in the restatement or cancellation request?
The Status field required for all orders with open-ended locking cycles
Processing orders can take up to an hour or longer, and you can see all successful requests in our Commission Detail report or API once processing is complete. If any requests you sent erred out, those changes or new orders will not show in the Commission Detail report or API.

If you need more information on requests that were sent successfully but erred during processing, meaning you are unable to see your changes in Commission Detail reporting, a CJ team member can work with you to provide more details.