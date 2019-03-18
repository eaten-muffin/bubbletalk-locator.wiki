# Schema
All API access is over HTTPS, and accessed from `https://locator.api.bubbletalk.io`. All data is sent and received as JSON.

# Authentication
There is only a way to authenticate through Bubbletalk Locator API. Requests that require authentication will return `404 Not Found`, instead of `403 Forbidden`. It is for the security reasons.

## Basic authentication
```
curl -u "device-token" https://locator.api.bubbletalk.io
```