# Changelog

## 0.5.2 (2026-12-31)

### Bug Fixes

* Let the API cap an address search limit over 100

## 0.5.1 (2026-12-15)

### Bug Fixes

* Keep the HTTPX exception as the cause of TransportError
* Raise RateLimitError for a 503 with no API code

## 0.5.0 (2026-12-14)

### Features

* Export C# code samples, SERP records and LicenseeUpdate
* Add the SERP Canada record and the serp key dataset flag

## 0.4.3 (2026-12-11)

### Miscellaneous

* Example updates only; no change to the library

## 0.4.2 (2026-12-08)

### Bug Fixes

* Read an absent aliased list as an empty list
* Read missing response fields as None or empty list
* Address the review of atlas#1224
* Close the standard 2 gaps in Python and TypeScript

## 0.4.1 (2026-12-04)

### Bug Fixes

* Export the SDK audit spec fixes

## 0.4.0 (2026-12-03)

### Features

* Accept True and False for on/off flags such as remove_firm

### Bug Fixes

* Python SDK findings from the 2026-12-02 SDK audit

## 0.3.0 (2026-11-30)

### Features

* Add remove_firm and take the licensee list starting_after as a string

## 0.2.2 (2026-11-20)

### Documentation

* Describe the Management Key config round trip in the SDK live suites

## 0.2.1 (2026-11-06)

### Bug Fixes

* Update dependencies

## 0.2.0 (2026-10-22)

### Features

* Type a verify match as a CASS verified US address or, outside the USA, an `Address`
* Return `match_information` on a verify no-match result

### Bug Fixes

* Type licensee fields and `daily.limit` as always present, matching what the API returns

## 0.1.1 (2026-10-14)

### Bug Fixes

* Update dependencies

## 0.1.0 (2026-10-12)

### Features

* Typed Python client for every AddressZen API operation, with pydantic response models
* Address lookup and key management clients
* Validate every input before sending a request
* Accept new enum values and datasets without an upgrade
* Include API error messages in exceptions and expose `ProtocolError.result`
* Identify the SDK in the `User-Agent` header
