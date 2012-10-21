### Common errors
These are common error codes that could be returned for any API call. Some other operation-specific errors might be encountered too but those are described in their respective pages.

* 0 - ERROR_NONE: Successful API call, no error encountered
* 1 - ERROR_UNAUTHORIZED: Either the API key was not recognized, the API key is not allowed with the IP address you're using, or the API account is disabled.
* 2 - ERROR_INVALID_RESPONSE: An invalid response was received from Traffic. Check if the API call was correct and the HTTP request was well-formed.
* 3 - ERROR_EMPTY_RESPONSE: An empty response was received from Traffic. Check the same as above.
* 4 - ERROR_EMPTY_REQUEST: An empty request was received by Traffic. Most likely your HTTP request wasn't well-formed.
* 5 - ERROR_UNKNOWN_COMMAND: You've specified an unknown section or operation in the URL
* 7 - ERROR_REQUEST: Couldn't make request to Traffic at all. Most likely due to problems with internet connection or Premium system is down
* 8 - ERROR_CANNOT_MAKE_HTTP_REQUEST: This error is specific to our libraries to indicate that your system does not have any means to make a HTTP request that are necessary for it to work.
* 9 - ERROR_INSUFFICIENT_PARAMETERS: Request does not have required parameters.
* 10 - ERROR_FORBIDDEN: The attempted operation is not permitted for this API account.
* 11 - ERROR_INVALID_API_VERSION: The API version specified in the URL (for example, "1.0") doesn't exist
* 12 - ERROR_INVALID_DATA_FORMAT: The data format specified in the URL is invalid (currently the only possible values are XML or JSON)

In addition to these error codes, the HTTP status code will indicate an error as well, for example, `401` for unauthorized requests, `404` when no data was found, etc.