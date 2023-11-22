[Full CDOGS API documentation](https://cdogs.api.gov.bc.ca/api/v2/docs)

A demo app with sample templates is available [here](https://dgrsc-prod-master.apps.silver.devops.gov.bc.ca/).

## A quick example

To create a document from a template, call [`POST /template/render`](https://cdogs.api.gov.bc.ca/api/v2/docs#tag/Template/operation/uploadTemplateAndRenderReport) with your `data`, `options` and `template` as a JSON body:
``` json
{
  "data": {
    "firstName": "Jane",
    "lastName": "Smith",
  },
  "options": {
    "reportName": "{d.firstName}-{d.lastName}.txt",
    "overwrite": "true"
  },
  "template": {
    "fileType": "txt",
    "encodingType": "base64",
    "content": "SGVsbG8ge2QuZmlyc3ROYW1lfSB7ZC5sYXN0TmFtZX0hCg=="
  }
}
```

**Template content (unencoded):**
```
Hello {d.firstName} {d.lastName}!
```
*Note:* the template must be encoded as either a `base64`, `binary`, or `hex` string.

**Result:**
```
Hello Jane Smith!
```

### Authentication

All CDOGS API calls require a valid JWT via the `Authorization` header (i.e. `Authorization: Bearer {JWT}`). 

JWTs can be be obtained by passing your client credentials to the Keycloak server you've setup CDOGS with, specifically to the [token endpoint](https://www.keycloak.org/docs/latest/securing_apps/#token-endpoint). They expire after 5 minutes.

For our hosted service, the token endpoint is https://loginproxy.gov.bc.ca/auth/realms/comsvcauth/protocol/openid-connect/token.

[See here](https://github.com/bcgov/common-document-generation-service/blob/master/examples/01-authenticated.sh) for an example with authentication.


## Pre-uploading templates

Frequently-used templates can be uploaded ahead of time. This avoids the need to include a copy of the template with every single document request.

To upload templates, call [`POST /template`](https://cdogs.api.gov.bc.ca/api/v2/docs#tag/Template/operation/uploadTemplate) with the template as a `base64`, `binary`, or `hex` string. 

The response header will contain a `X-Template-Hash` SHA256 hash; this is the UUID that identifies the uploaded template.

To use that template, call [`POST /template/{uuid}/render`](https://cdogs.api.gov.bc.ca/api/v2/docs#tag/Template/operation/renderReportFromTemplate) with your `data` and `options` as a JSON body. 

An additional property, `formatters`, is available if you want to dynamically manipulate your data:
```json
{
  "data": {
    "firstName": "Jane",
    "lastName": "Smith",
  },
  "formatters": {
    "{\"myFormatter\":\"_function_myFormatter|function(data) { return data.slice(1); }\",\"myOtherFormatter\":\"_function_myOtherFormatter|function(data) {return data.slice(2);}\"}"
  },
  "options": {
    "reportName": "{d.firstName}-{d.lastName}.txt",
    "overwrite": "true"
  }
}
```

`formatters` is a serialized list of functions to apply to the data. See [TeleJSON](https://www.npmjs.com/package/telejson) for more details on serialization.

For more details on formatters, see the [Carbone documentation on formatters](https://carbone.io/documentation.html#formatters).

**Note:** the hosted service has [limitations on how long it stores pre-uploaded templates](Hosted-Service#Template-caching).
## Creating templates

CDOGS uses the community version of [Carbone](https://carbone.io) to generate documents from templates. 

Please see the [Carbone documentation](https://carbone.io/documentation.html#building-a-template) for help on building templates. Enterprise features (marked with a ⭐️) are not available in CDOGS.
