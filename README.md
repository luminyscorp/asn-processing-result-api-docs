# ASN Upload and Processing Result API Documentation

The [integration guide](https://luminyscorp.github.io/asn-processing-result-api-docs/) covers the Business Central `asnValidationRequests` and `asnProcessingResults` endpoints.

Use the [PowerShell examples](https://luminyscorp.github.io/asn-processing-result-api-docs/#upload) to create a request with `POST`, upload an XLSX with `PATCH` and `If-Match`, and read the request back with `GET`.

The guide also covers the transition from file validation to ASN processing, how to use `asnValidationRequests.id` as `sourceRequestId`, and when SRM should continue polling or display a failure reason. All request and response examples use illustrative data.

The site is published automatically through GitHub Pages.
