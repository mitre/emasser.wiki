The instructions listed in this document are intended:
* For anyone requesting access to any Sponsoring Organization’s instance of the Enterprise Mission Assurance Support Service (eMASS).
* For a client application programming interface (API; e.g., emasser) that requires access to a Sponsoring Organization’s eMASS instance.

The eMASS is a government-owned, web-based application with a broad range of services for comprehensive and fully integrated cybersecurity management. Features include dashboard reporting, controls scorecard measurement, and generation of a system security authorization package.
A client eMASS API (e.g., emasser is one specific client) is any application that communicates with Sponsoring Organization’s eMASS instance via representational state transfer (REST) API .
Additional information and details on requesting access to eMASS can be found on the [DCSA Website](https://www.dcsa.mil/mc/ctp/tools/) eMASS tab.

**Note:** Most links on the DSCA website require CAC authentication.

If you already have an eMASS account proceed to [API Registration](##-api-registration)
## eMASS Account Access via Web Browser

## API Registration
Requirements:
* User registering an API client must have a valid CAC.
* If actionable requests (POST, PUT, or DELETE) are used, an account in the Sponsoring Organization eMASS instance is required.
For a cleared defense contractor to utilize the emasser API client, the Sponsoring Organization needs to register the emasser API client within their eMASS instance.
1. Sponsoring Organizations must provision a non-person entity (NPE) certificate to be used with their eMASS instance. The NPE certificate is:
  * Used on all API calls to eMASS instance.
  * Used with the [URL]/api/api-key endpoint to register the NPE certificate & obtain an API-key.
2. The API-key must be provided in the request header for all endpoint calls. 
3. To use the emasser API client for actionable requests, users must grant permissions for the client from their eMASS User Profile in the API Data Access section by selecting a checkbox for the applicable client and clicking [Save]



## Register External Application (emasser)
ew users will need to register an API key with the eMASS development team prior to accessing the site for the first time. The eMASS API requires a client certificate (SSL/TLS, PKI only) where {url}/api/api-key (POST) is used to register the client certificate.
Every call to the eMASS API will require the use of the agreed upon public key certificate and API key. The API key must be provided in the request header for all endpoint calls (api-key). If the service receives an untrusted certificate or API key, a 401-error response code will be returned along with an error message.
## Approve API Client for Actionable Requests
Actionable requests are:
  - PUT
  - POST
  - DELETE
Users are required to log-in to eMASS and grant permissions for a client to update data within eMASS on their behalf. This is only required for actionable requests (PUT, POST, DELETE). The Registration endpoint and all GET requests can be accessed without completing this process with the correct permissions. Please note that leaving a field parameter blank (for PUT/POST requests) has the potential to clear information in the active eMASS records.
Users can grant permissions for the client from their eMASS User Profile in the API Data Access section by selecting a checkbox for the applicable client and clicking [Save].