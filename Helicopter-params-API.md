
Type | Parameter Name | Description
---- | ----| ---
All good, valid response + data | **200**
Invalid API end-point (bad url) | **404**
Invalid Arguments in the POST body | **400**
Invalid content-type | **415**
Unsupported media type | **415**
Invalid API version (through `Accept` header) | **406**
Backend error (backend API down, etc) | **500**
