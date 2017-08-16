Every API call is an HTTP request to a specific endpoint depending on the operation you want to do.

The structure of the request is that the URL will contain everything needed to determine the operation you want to make or data to retrieve, and the request body will contain any parameters necessary (if applicable). I.e., every operation (SMS or email sending, contact management, etc.) will have it's own URL.

The URL also contains the API version you want to use. Currently, the latest version (and the version specified in examples) is 2.0. The version number is incremented when any backwards-incompatible changes occur so you can still keep making calls to the version you've built your app against and they will be compatible

The basic URL structure is:

    https://traffic.sales.lv/API:[VERSION]/[SECTION]:[OPERATION]

* _VERSION_ is API version number to maintain compatibility when changes to the API are made. If not specified, it defaults to the latest version (currently 2.0). (Note: changes to the API may be made without increasing the version number, if those changes don't break compatibility).
* _SECTION_ is the general part of the data you want to operate on, for example, `Messaging`, `Email`, `Contacts`, etc.
* _OPERATION_ is the name of the command you're issuing (for example, `Send`, `Add`, `Delete` - it depends on the section). Detailed descriptions are given in the relevant sections' pages.

So, an example request URL could be `https://traffic.sales.lv/API:2.0/Messaging:Send`

The response to any correct API request should be a JSON-encoded object. If you're using JSON, the easiest way to operate with that is to parse it into an associative array.

### Authentication

To authenticate your requests you should use HTTP Basic authorization with your API account username as the username and the API key that is provided to you as the password.

### [[Request errors|Error codes]]

The resulting data will differ for any successful request, however, unsuccessful requests will contain these elements:
- `Error` with error number,
- `ErrorCode` with a textual error code,
- `ErrorDescription` with a human readable description of the error that has occurred.

Possible errors are listed [[here|Error codes]]

### JSON example

    {
         'Error': 1,
         'ErrorCode': 'ERROR_KEY_UNAUTHORIZED',
         'ErrorDescription': 'The API key you provided was not found'
    }

### About date and time values

Everywhere where dates and times figure in this API, it is recommended to use [ISO 8601 date and time formats](http://en.wikipedia.org/wiki/ISO_8601), e.g., `YYYY-MM-DD` and the like. We do try to parse different date and time formats but with other formats some values might be too ambiguous.  
In every place where dates and times are returned from Traffic, they are ISO-8601-formatted.