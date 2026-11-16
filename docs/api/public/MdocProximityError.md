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

Android MdocProximityError
==

- Topic: MdocProximityError
- Author: Eunjeong Kim
- Date: 2026-11-16
- Version: v1.0.0

| Version | Date       | Changes |
| ------- | ---------- | ------- |
| v1.0.0  | 2026-11-16 | Initial |

<div style="page-break-after: always;"></div>

# Table of Contents
- [ProximityException](#proximityexception)
    - [Description](#description)
    - [Declaration](#declaration)
    - [Property](#property)
- [UnsupportedTransportException](#unsupportedtransportexception)
- [How Errors Are Delivered](#how-errors-are-delivered)
- [Error Cases](#error-cases)
    - [1. Engagement Timeout](#1-engagement-timeout)
    - [2. Response Timeout](#2-response-timeout)
    - [3. Unsupported Transport](#3-unsupported-transport)
    - [4. Other Failures](#4-other-failures)
- [Not Errors: Verification Results](#not-errors-verification-results)


## ProximityException

### Description
```
Unchecked exception for every failure of the proximity SDK.
There are no numeric error codes. Timeouts are told apart by reason();
every other failure has reason OTHER and a diagnostic message.
Package: org.omnione.did.proximity.sdk.core
```

### Declaration
```java
public class ProximityException extends RuntimeException {
    public enum Reason {
        ENGAGEMENT_TIMEOUT,
        RESPONSE_TIMEOUT,
        OTHER
    }

    public ProximityException(String message);
    public ProximityException(String message, Throwable cause);
    public ProximityException(String message, Reason reason);
    public ProximityException(String message, Reason reason, Throwable cause);

    public Reason reason();
}
```

### Property

| Name    | Type      | Description | **M/O** | **Note** |
|---------|-----------|-------------|---------|----------|
| reason  | Reason    | Failure class | M | Never `null`; a `null` argument becomes `OTHER` |
| message | String    | Diagnostic text (`getMessage()`) | M | For logs only. Do not parse or show to users |
| cause   | Throwable | Underlying exception (`getCause()`) | O | |

<br>

## UnsupportedTransportException

### Description
```
The engagement, handover or preference leaves no transport this side can use.
Subclass of ProximityException; reason() is OTHER.
Package: org.omnione.did.proximity.sdk.core.engagement
```

### Declaration
```java
public class UnsupportedTransportException extends ProximityException {
    public UnsupportedTransportException(String message, Throwable cause);
}
```

<br>

## How Errors Are Delivered

| Role     | Path | When |
|----------|------|------|
| holder   | `throw` from `HolderSession.start` | `start` called twice |
| holder   | `throw` from `HolderSession.create` | Session setup failed (for example, the transports could not be created) |
| holder   | `HolderSession.Listener.onError` | Every failure after `start`: timeouts, transport errors, session decryption, a reader status other than 20, `sendResponse` failures. The session is ended |
| reader   | `throw` from `ReaderSession.start` | `start` called twice |
| reader   | `ReaderSession.Listener.onError` | Other failures, including a bad QR string and an engagement without a usable transport |
| reader   | `throw` from `NfcEngagementReader.create` | No NFC adapter |
| reader   | `NfcEngagementReader.Listener.onError` | A tap failed. The reader keeps waiting |
| either   | `throw` from `EngagementCodec`, `DeviceEngagement.parse`, `HandoverMessages.parseHandoverSelect`, `TransportPreference`, `ModePreference.preferred`, `NfcHandoverResults.of` | Synchronous; no session is involved |

<br>

# Error Cases

## 1. Engagement Timeout

| Item     | Holder | Reader |
|----------|--------|--------|
| Reason   | `ENGAGEMENT_TIMEOUT` | `ENGAGEMENT_TIMEOUT` |
| Limit    | `HolderSession.ENGAGEMENT_TIMEOUT_MS` (90 s) | `ReaderSession.CONNECT_TIMEOUT_MS` (30 s) |
| Measured | From `start` until session establishment | From `start` until the holder connects |
| Action   | Show a retry; create a new session | Show a retry; create a new session |

<br>

## 2. Response Timeout

| Item     | Holder | Reader |
|----------|--------|--------|
| Reason   | `RESPONSE_TIMEOUT` | `RESPONSE_TIMEOUT` |
| Limit    | `HolderSession.RESPONSE_TIMEOUT_MS` (60 s) | `ReaderSession.RESPONSE_TIMEOUT_MS` (120 s) |
| Measured | From `onRequest` until `sendResponse` | From sending the request until the response |
| Note     | The holder sends session termination before `onError` | |

<br>

## 3. Unsupported Transport

`UnsupportedTransportException`, `reason()` = `OTHER`. Typical causes:

| Cause | Where |
|-------|-------|
| The holder's engagement offers no transport in the reader's `TransportPreference` | `DeviceEngagement.parse`, `ReaderSession.start` |
| A QR engagement with a preference of `NFC` only | `ReaderSession.start(String, …)` |
| A Handover Select with neither a BLE nor an NFC carrier | `HandoverMessages.parseHandoverSelect` |
| An NFC handover without the data needed for the selected transport | `ReaderSession.start(NfcHandoverResult, …)` |
| Wi-Fi Aware below `WifiAwareSupport.MIN_SDK` | Session transport setup |

Action: check the transport settings on both devices, or ask the holder to change the BLE mode.

<br>

## 4. Other Failures

`ProximityException` with `reason()` = `OTHER`: transport errors (BLE, L2CAP, Wi-Fi Aware, NFC),
session encryption failures, malformed CBOR, a peer status other than 20, and usage errors such as a
second `start`. Read `getMessage()` and `getCause()` for logs. The message text is not a stable
interface.

<br>

# Not Errors: Verification Results

A `DeviceResponse` that decrypts and parses is delivered with `onResponse` even if a check fails.
The results are data, not exceptions:

| Check | Where |
|-------|-------|
| `DeviceAuth` | `ProximityResponse.deviceAuth`, `deviceAuthVerified()` — [DeviceAuthResult](DataModel.md#10-deviceauthresult) |
| MSO value digests and validity period | `ProximityResponse.msoChecks` — [MsoCheck](DataModel.md#11-msocheck) |
| `DeviceResponse.status` | `ProximityResponse.documentStatus` |
| Issuer signature | Not run by the session — [MdocTrust](MdocTrust.md) |

<br>
