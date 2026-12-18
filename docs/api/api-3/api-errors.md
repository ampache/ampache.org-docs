---
title: "Errors"
metaTitle: "Errors"
description: "API documentation"
---

## API3 Errors

Ampache's API errors are loosely based around the HTTP status codes.
All errors are returned in the form of an XML Document however the string error message provided is translated into the language of the Ampache server in question. All services should only use the code value.

## Example Error messages

```xml
<root>
      <error code="404"><![CDATA[Library item not found.]]></error>
</root>
```

## Current Error Codes

All error codes are accompanied by a string value for the error and derived from the [HTTP/1.1 Status Codes](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html)

* **400** Bad Request
  * Used when you have specified a valid method but something about the input is incorrect, invalid or missing
  * You can check the error message for details, but do not re-attempt the exact same request
* **401** Received Invalid Handshake
  * This is a temporary error, this means no valid session was passed (`Session Expired`) or the handshake failed
  * The handshake also fails if `timestamp` is more than 30 minutes from the server time (`Error Invalid Handshake - Login Failed: timestamp out of range`)
  * A wrong password, unknown or disabled user or non-matching API key returns `Error Invalid Handshake - Invalid Username/Password`
  * A handshake `version` below `350001` ("version too old") returns no error XML: the response body is empty
  * Used for `Access denied to this playlist.` and `Wrong library item type.` as well
* **404** Not Found
  * The API could not find the requested object
* **403** Access Denied
  * Your IP or user does not match the API access list (ACL)
* **405** Invalid Request
  * This is a fatal error, the service requested a method that the API does not implement
  * Also returned by `localplay` and `democratic` for an unknown command or when localplay is not available, and for a request that threw an unexpected error
* **501** Access Control not Enabled
  * `access_control` is turned off on the server, so the API cannot be used

Some methods (for example `album` and `artist`) report errors with the newer 47xx codes instead:

* **4704** Not Found
* **4710** Bad Request (a required parameter is missing)

Other failures are not errors at all. `followers`, `following`, `timeline`, `friends_timeline`, `last_shouts` and `toggle_follow` return an empty response when the `sociable` feature is disabled or the user cannot be found.
