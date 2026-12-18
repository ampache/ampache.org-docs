---
title: "Errors"
metaTitle: "Errors"
description: "API documentation"
---

## API4 Errors

Ampache's API errors are loosely based around the HTTP status codes. API4 answers with HTTP status 200 and puts the error in the body (binary methods such as `stream` and `get_art` may use other statuses).
All errors are returned in the form of an XML/JSON Document however the string error message provided is translated into the language of the Ampache server in question. All services should only use the code value.

## Example Error messages

```xml
<root>
      <error code="501">Access Control Not Enabled</error>
</root>
```

```JSON
{
    "error": {
        "code": "404",
        "message": "share 107 was not found"
    }
}
```

## Current Error Codes

All error codes are accompanied by a string value for the error and derived from the [HTTP/1.1 Status Codes](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html)

* **501** Access Control not Enabled
  * The API is disabled. Enable 'access_control' in your config
* **400** Bad Request
  * Used when you have specified a valid method but the request cannot be done: a feature is disabled, the user does not have the access level the method requires or the action failed
  * You can check the error message for details, but do not re-attempt the exact same request
* **401** Received Invalid Handshake
  * This is a temporary error, this means no valid session was passed or the handshake failed
  * Also used for a missing mandatory parameter and for an incorrect object type or value
* **403** Access Denied
  * The request was blocked by the server's access list (ACL) for the calling address
  * You can check the error message for details
* **404** Not Found
  * The API could not find the requested object
* **405** Invalid Request
  * The `action` is not a method API4 implements
  * Also returned by `democratic`, `localplay` and `toggle_follow` for an invalid request or when the localplay controller cannot be reached

Code `412` (Failed Access Check) is not used by API4; an access level failure is reported as `400`.
