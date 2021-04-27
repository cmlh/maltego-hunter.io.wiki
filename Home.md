# Maltego integrated with hunter.io
## Supported API Endpoints
All hunter.io v2 endpoints are supported that integrate with [Maltego] entities and includes the following:
1. [Domain Search](https://hunter.io/api-documentation/v2#domain-search)
1. [Email Count](https://hunter.io/api-documentation/v2#email-count)
1. [Email Verifier](https://hunter.io/api-documentation/v2#email-verifier)


## Unsupported API Endpoint
1. [Email Finder](https://github.com/cmlh/maltego-hunter.io/issues/1)

### Transform Seed
The Maltego Transform Seed is hosted at [`https://cetas.paterva.com/TDS/runner/showseed/hunterio`](https://cetas.paterva.com/TDS/runner/showseed/hunterio)

### Transforms
All hunter.io API v2 endpoints are supported that are applicable to Maltego Entities and include the following:

1. From "_E-mail Address_" `maltego.EmailAddress` To [`Domain Search v2`](https://hunter.io/api-documentation/v2#domain-search)
1. From "_Company_" `maltego.Company` To [`Domain Search v2`](https://hunter.io/api-documentation/v2#domain-search)
1. From "_E-mail Address_" `maltego.EmailAddress` To [`Email Count v2`](https://hunter.io/api-documentation/v2#email-count)
1. From "_Company_" `maltego.Company` To [`Email Count v2`](https://hunter.io/api-documentation/v2#email-count)
1. From "_E-mail Address_" `maltego.EmailAddress` To [`Email Verifier`](https://hunter.io/api-documentation/v2#email-verifier)