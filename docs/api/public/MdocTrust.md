---
puppeteer:
    pdf:
        format: A4
        displayHeaderFooter: true
        landscape: false
        scale: 0.8
        margin:
            top: 1.2cm
            right: 1cm
            bottom: 1cm
            left: 1cm
    image:
        quality: 100
        fullPage: false
---

Android MdocTrust API
==

- Subject: MdocTrust
- Writer: Eunjeong Kim
- Date: 2026-11-16
- Version: v3.0.0

| Version | Date       | History |
| ------- | ---------- | ------- |
| v3.0.0  | 2026-11-16 | Initial |

<div style="page-break-after: always;"></div>

# Table of Contents
- [Overview](#overview)
- [APIs](#api-list)
    - [1. IssuerAuthVerifier](#1-issuerauthverifier)
        - [1.1. kid](#11-kid)
        - [1.2. msoDocType](#12-msodoctype)
        - [1.3. verify](#13-verify)
- [Trust Rules](#trust-rules)
    - [1. The SDK Does Not Decide Trust](#1-the-sdk-does-not-decide-trust)
    - [2. The kid Points to the Key](#2-the-kid-points-to-the-key)
    - [3. Check the docType](#3-check-the-doctype)
    - [4. Verifying After the Session](#4-verifying-after-the-session)


# Overview

The verifier app checks the issuer of each received document (issuer data authentication,
ISO/IEC 18013-5 9.1.2). The verification key is not carried in the response: `issuerAuth` carries a
`kid` that points to the key, and the verifier app supplies the issuer public key.

| Item     | Value |
| -------- | ----- |
| Class    | `org.omnione.did.proximity.sdk.core.message.IssuerAuthVerifier` |
| Import   | `implementation files('libs/proximity-reader-3.0.0.aar')` |
| Input    | `Document.issuerAuth` from [ProximityResponse](MdocReaderAPI.md#1-proximityresponse) |
| Related  | MSO digest and validity checks are in [MsoCheck](DataModel.md#11-msocheck); `DeviceAuth` in [DeviceAuthResult](DataModel.md#10-deviceauthresult) |

`IssuerAuthVerifier` is a set of static functions. It is not injected into `ReaderSession` and is not
called by it.

<br>

# API List

## 1. IssuerAuthVerifier

### Description
`Reads and verifies the IssuerAuth COSE_Sign1 of a document.`

None of the functions throws; malformed input returns `null` or `false`.

### Declaration

```java
public final class IssuerAuthVerifier
```

<br>

## 1.1. kid

### Description
`Returns the key identifier of issuerAuth.`

Reads `kid` (label 4) from the protected header, then from the unprotected header. A text value is
returned as is; a byte string is decoded as UTF-8.

### Declaration

```java
public static String kid(byte[] issuerAuth);
```

### Parameters

| Name       | Type   | Description             | **M/O** | **Note** |
|------------|--------|-------------------------|---------|----------|
| issuerAuth | byte[] | `IssuerAuth` COSE_Sign1 | M       | `Document.issuerAuth` |

### Returns

| Type   | Description          | **M/O** | **Note** |
|--------|----------------------|---------|----------|
| String | The `kid`            | O       | `null` if absent or malformed |

### Usage

```java
String kid = IssuerAuthVerifier.kid(issuerAuth);
```

<br>

## 1.2. msoDocType

### Description
`Returns the docType inside the signed MSO.`

### Declaration

```java
public static String msoDocType(byte[] issuerAuth);
```

### Parameters

| Name       | Type   | Description             | **M/O** | **Note** |
|------------|--------|-------------------------|---------|----------|
| issuerAuth | byte[] | `IssuerAuth` COSE_Sign1 | M       |          |

### Returns

| Type   | Description        | **M/O** | **Note** |
|--------|--------------------|---------|----------|
| String | MSO `docType`      | O       | `null` if absent or malformed |

### Usage

```java
String msoDocType = IssuerAuthVerifier.msoDocType(issuerAuth);
```

<br>

## 1.3. verify

### Description
`Verifies the issuerAuth signature with the given public key.`

Supported algorithms: ES256, ES384, ES512 (from the protected header `alg`). Only the signature is
checked; the key's origin, the `kid` and the MSO contents are not.

### Declaration

```java
public static boolean verify(byte[] issuerAuth, ECPublicKey key);
```

### Parameters

| Name       | Type        | Description             | **M/O** | **Note** |
|------------|-------------|-------------------------|---------|----------|
| issuerAuth | byte[]      | `IssuerAuth` COSE_Sign1 | M       |          |
| key        | ECPublicKey | Issuer public key       | M       | Resolved by the app from the `kid` |

### Returns

| Type    | Description                          | **M/O** | **Note** |
|---------|--------------------------------------|---------|----------|
| boolean | `true` if the signature verifies     | M       | `false` for any error |

### Usage

```java
if (key == null || !IssuerAuthVerifier.verify(issuerAuth, key)
        || !docType.equals(msoDocType)) {
    return IssuerVerdict.no(IssuerVerdict.Reason.signature, kid);
}
```

<br>

# Trust Rules

## 1. The SDK Does Not Decide Trust

| The app does | The SDK does |
|--------------|--------------|
| Keeps the list of trusted issuers | Nothing |
| Maps the `kid` to an issuer and a key (for example, a DID Document `assertionMethod` key) | Returns the `kid` |
| Decides what an unknown issuer means | Nothing |
| Nothing | Verifies the COSE_Sign1 signature with the key the app passes |

An issuer that is not in the app's list must be treated as not trusted. If the list is empty or
cannot be loaded, reject every issuer.

<br>

## 2. The kid Points to the Key

In OpenDID the `kid` is a DID URL, for example `did:omn:issuer?versionId=1#assert`: the DID
identifies the issuer, `versionId` the DID Document version, and the fragment the key. `kid()`
returns the string unchanged; splitting it is the app's job.

For offline readers, store the issuers' DID Documents in advance so the key can be found without a
network lookup.

<br>

## 3. Check the docType

`verify` does not compare the MSO `docType` with `Document.docType`. Compare
`IssuerAuthVerifier.msoDocType(issuerAuth)` with `document.docType` and reject a mismatch, so that a
validly signed MSO cannot be presented as a different document type.

<br>

## 4. Verifying After the Session

The functions take only `issuerAuth` bytes, so they can run after `onResponse`, after the session has
ended, or on another thread. Network lookups for keys do not count against the session timeouts.

```java
for (Document document : response.documents) {
    IssuerVerdict verdict = IssuerTrust.evaluate(document.issuerAuth, document.docType, trusted);
}
```

<br>
