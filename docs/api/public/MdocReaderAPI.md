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

Android MdocReader API
==

- Subject: MdocReaderAPI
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
    - [1. ReaderSession](#1-readersession)
        - [1.1. create](#11-create)
        - [1.2. start](#12-start)
        - [1.3. terminate](#13-terminate)
        - [1.4. closeWithoutNotifying](#14-closewithoutnotifying)
        - [1.5. Constants](#15-constants)
    - [2. ReaderSession.Listener](#2-readersessionlistener)
        - [2.1. onMdocConnected](#21-onmdocconnected)
        - [2.2. onResponse](#22-onresponse)
        - [2.3. onError](#23-onerror)
        - [2.4. onTerminated](#24-onterminated)
    - [3. ReaderOptions](#3-readeroptions)
        - [3.1. defaults](#31-defaults)
        - [3.2. withL2cap](#32-withl2cap)
        - [3.3. l2cap](#33-l2cap)
    - [4. NfcEngagementReader](#4-nfcengagementreader)
        - [4.1. create](#41-create)
        - [4.2. isSupported](#42-issupported)
        - [4.3. isEnabled](#43-isenabled)
        - [4.4. start](#44-start)
        - [4.5. stop](#45-stop)
        - [4.6. close](#46-close)
        - [4.7. NfcEngagementReader.Listener](#47-nfcengagementreaderlistener)
    - [5. NfcTagDispatchGuard](#5-nfctagdispatchguard)
        - [5.1. create](#51-create)
        - [5.2. engage](#52-engage)
        - [5.3. release](#53-release)
    - [6. Capability](#6-capability)
        - [6.1. WifiAwareSupport.isAvailable](#61-wifiawaresupportisavailable)
        - [6.2. WifiAwareSupport.supportedBands](#62-wifiawaresupportsupportedbands)
        - [6.3. WifiAwareSupport.MIN_SDK](#63-wifiawaresupportmin_sdk)
- [Value Object](#value-object)
    - [1. ProximityResponse](#1-proximityresponse)
- [Usage](#usage)
    - [1. QR Verification Flow](#1-qr-verification-flow)
    - [2. NFC Tap Flow](#2-nfc-tap-flow)


# Overview

The APIs in this document are used by the **verifier app** (the mdoc reader) to request and receive
an mdoc from a holder in proximity, as specified by ISO/IEC 18013-5.

| Item     | Value |
| -------- | ----- |
| Package  | `org.omnione.did.proximity.sdk.reader`, `org.omnione.did.proximity.sdk.reader.nfc`, `org.omnione.did.proximity.sdk.core.transport.wifiaware` |
| Import   | `implementation files('libs/proximity-reader-3.0.0.aar')` (the fused aar also contains `proximity-core`) |
| Min SDK  | 26 (Wi-Fi Aware needs [MIN_SDK](#63-wifiawaresupportmin_sdk)) |
| Shared types | [DataModel](DataModel.md), issuer signature check in [MdocTrust](MdocTrust.md), errors in [MdocProximityError](MdocProximityError.md) |

The SDK builds the `DeviceRequest` from an [ItemsRequest](DataModel.md#9-itemsrequest), runs the
encrypted session, decrypts and parses the `DeviceResponse`, and checks `DeviceAuth` and the MSO
digests and validity period. It does **not** decide whether the issuer is trusted: the app does that
with [IssuerAuthVerifier](MdocTrust.md).

Rules that apply to every API below:

- **One session = one transaction.** `start` may be called once; a second call throws
  `ProximityException("the session is already started")`. Create a new session to retry.
- The SDK does not specify the thread a `ReaderSession.Listener` method is called on. Switch to the
  main thread before touching UI. `NfcEngagementReader.Listener` is called on the main thread.

<br>

# API List

## 1. ReaderSession

### Description
`Entry point of the verifier app. One instance runs one proximity read.`

### Declaration

```java
public final class ReaderSession
```

<br>

## 1.1. create

### Description
`Creates a session with a fresh ephemeral reader key.`

The `Context` overloads pick the transport from the holder's engagement in `preference` order. On
API levels below [WifiAwareSupport.MIN_SDK](#63-wifiawaresupportmin_sdk), `WIFI_AWARE` is dropped
from a preference that has other modes. L2CAP is used only when `options.l2cap()` is `true` and the
device supports it.

The `Transport` overloads inject a single transport. `Transport` and `Deadline` are SDK-internal
types; apps use the `Context` overloads.

### Declaration

```java
public static ReaderSession create(Context context);
public static ReaderSession create(Context context, ModePreference preference);
public static ReaderSession create(Context context, TransportPreference preference);
public static ReaderSession create(Context context, TransportPreference preference, ReaderOptions options);
public static ReaderSession create(Transport transport);
public static ReaderSession create(Transport transport, Deadline deadline);
public static ReaderSession create(Transport transport, Deadline deadline, TransportPreference preference);
```

### Parameters

| Name       | Type                | Description                    | **M/O** | **Note** |
|------------|---------------------|--------------------------------|---------|----------|
| context    | Context             | Android context                | M       | The application context is kept |
| preference | ModePreference / TransportPreference | Transport order | O | Default `CENTRAL_CLIENT_FIRST`. [ModePreference](DataModel.md#5-modepreference), [TransportPreference](DataModel.md#4-transportpreference) |
| options    | ReaderOptions       | Reader options                 | O       | Default `ReaderOptions.defaults()`. [ReaderOptions](#3-readeroptions) |

### Returns

| Type          | Description              | **M/O** | **Note** |
|---------------|--------------------------|---------|----------|
| ReaderSession | A new, unstarted session | M       |          |

### Usage

```java
session = ReaderSession.create(context, preference,
        ReaderOptions.defaults().withL2cap(l2cap));
```

<br>

## 1.2. start

### Description
`Starts a read from a QR engagement or an NFC handover.`

- **QR** — `engagementQr` is the `mdoc:` string the holder shows. `NFC` is removed from the
  preference for a QR engagement; a preference of `NFC` only fails with
  `UnsupportedTransportException`.
- **NFC** — `handover` comes from [NfcEngagementReader](#4-nfcengagementreader). When the handover
  selected `NFC`, data retrieval reuses the tapped tag's channel. When it selected BLE, the BLE mode
  and service UUID from the handover are used.

The session sends `SessionEstablishment` with the encrypted `DeviceRequest` once the holder
connects. Timers: [CONNECT_TIMEOUT_MS](#15-constants) until the holder connects,
[RESPONSE_TIMEOUT_MS](#15-constants) until the response arrives.

### Declaration

```java
public void start(String engagementQr, ItemsRequest request, Listener listener);
public void start(NfcHandoverResult handover, ItemsRequest request, Listener listener);
```

### Parameters

| Name         | Type                   | Description                 | **M/O** | **Note** |
|--------------|------------------------|-----------------------------|---------|----------|
| engagementQr | String                 | Holder's `mdoc:` QR string  | M       | QR overload |
| handover     | NfcHandoverResult      | Result of an NFC tap        | M       | NFC overload. [NfcHandoverResult](DataModel.md#14-nfchandoverresult) |
| request      | ItemsRequest           | Elements to request         | M       | [ItemsRequest](DataModel.md#9-itemsrequest) |
| listener     | ReaderSession.Listener | Session callbacks           | M       | [ReaderSession.Listener](#2-readersessionlistener) |

### Returns

N/A

### Throws

| Type               | Condition |
|--------------------|-----------|
| ProximityException | `start` was already called on this session |

### Usage

```java
session.start(engagement, request, listener());
```

```java
session.start(handover, request, listener());
```

<br>

## 1.3. terminate

### Description
`Ends the session and notifies the holder.`

For a session that was started and has not ended yet: sends `SessionData` with status 20 (session
termination), stops the transport after [TERMINATION_GRACE_MS](#15-constants) (at once if the send
fails), and calls `onTerminated` once. On a session that has already ended it only releases
resources and calls no listener method. On a session that was not started it calls no listener
method, and the session cannot be started afterwards.

### Declaration

```java
public void terminate();
```

### Parameters

N/A

### Returns

N/A

### Usage

```java
public void cancel() {
    if (session != null) {
        session.terminate();
    }
}
```

<br>

## 1.4. closeWithoutNotifying

### Description
`Ends the session silently.`

Stops the transport and clears the session keys without sending a termination message. It calls no
listener method itself; a callback already running on another thread may still complete.

### Declaration

```java
public void closeWithoutNotifying();
```

### Parameters

N/A

### Returns

N/A

### Usage

```java
@Override
protected void onCleared() {
    if (session != null) {
        session.closeWithoutNotifying();
    }
}
```

<br>

## 1.5. Constants

### Description
`Session timeouts.`

### Declaration

```java
public static final long CONNECT_TIMEOUT_MS = 30_000L;
public static final long RESPONSE_TIMEOUT_MS = 120_000L;
public static final long TERMINATION_GRACE_MS = 250L;
```

### Property

| Name                 | Type | Description | **M/O** | **Note** |
|----------------------|------|-------------|---------|----------|
| CONNECT_TIMEOUT_MS   | long | Time from `start` until the holder connects | M | 30 s. Expiry → `Reason.ENGAGEMENT_TIMEOUT` |
| RESPONSE_TIMEOUT_MS  | long | Time from sending the request until the response | M | 120 s. Expiry → `Reason.RESPONSE_TIMEOUT` |
| TERMINATION_GRACE_MS | long | Delay before the transport stops after a termination is sent | M | 250 ms |

<br>

## 2. ReaderSession.Listener

### Description
`Callbacks of a reader session.`

### Declaration

```java
public interface Listener {
    void onMdocConnected();
    void onResponse(ProximityResponse response);
    void onError(ProximityException error);
    void onTerminated();
}
```

<br>

## 2.1. onMdocConnected

### Description
`The holder connected; the request is about to be sent.`

### Declaration

```java
void onMdocConnected();
```

### Parameters

N/A

### Returns

N/A

### Usage

```java
@Override
public void onMdocConnected() {
    uiState.postValue(TransferStatusUiState.connected(rows));
}
```

<br>

## 2.2. onResponse

### Description
`The DeviceResponse arrived and was checked.`

`DeviceAuth` and the MSO checks have already run; their results are in the response. The issuer
signature is not checked here — see [MdocTrust](MdocTrust.md). After this call the SDK closes the
transport and calls `onTerminated`.

### Declaration

```java
void onResponse(ProximityResponse response);
```

### Parameters

| Name     | Type              | Description        | **M/O** | **Note** |
|----------|-------------------|--------------------|---------|----------|
| response | ProximityResponse | Parsed response    | M       | [ProximityResponse](#1-proximityresponse) |

### Returns

N/A

### Usage

```java
@Override
public void onResponse(@NonNull ProximityResponse response) {
    lastResponse = response;
    uiState.postValue(TransferStatusUiState.received(rows));
}
```

<br>

## 2.3. onError

### Description
`The session failed.`

Called for transport errors, timeouts, decryption or parsing failures, and an engagement that offers
no transport in the preference (`UnsupportedTransportException`). When the holder ends the session
with a status other than 20, `onError` is called and then `onTerminated`. See
[MdocProximityError](MdocProximityError.md).

### Declaration

```java
void onError(ProximityException error);
```

### Parameters

| Name  | Type               | Description    | **M/O** | **Note** |
|-------|--------------------|----------------|---------|----------|
| error | ProximityException | Failure cause  | M       | [ProximityException](MdocProximityError.md#proximityexception) |

### Returns

N/A

### Usage

```java
@Override
public void onError(@NonNull ProximityException error) {
    uiState.postValue(TransferStatusUiState.fromError(rows, error));
}
```

<br>

## 2.4. onTerminated

### Description
`The session ended.`

Called after `onResponse`, when the holder sent a termination or disconnected, and when
`terminate()` ends a started session.

### Declaration

```java
void onTerminated();
```

### Parameters

N/A

### Returns

N/A

### Usage

```java
@Override
public void onTerminated() {
    uiState.postValue(TransferStatusUiState.terminated(rows));
}
```

<br>

## 3. ReaderOptions

### Description
`Immutable reader options.`

### Declaration

```java
public final class ReaderOptions
```

<br>

## 3.1. defaults

### Description
`Returns the default options: L2CAP off.`

### Declaration

```java
public static ReaderOptions defaults();
```

### Parameters

N/A

### Returns

| Type          | Description     | **M/O** | **Note** |
|---------------|-----------------|---------|----------|
| ReaderOptions | Default options | M       |          |

### Usage

```java
ReaderOptions options = ReaderOptions.defaults();
```

<br>

## 3.2. withL2cap

### Description
`Returns a copy with BLE L2CAP switched on or off.`

### Declaration

```java
public ReaderOptions withL2cap(boolean enabled);
```

### Parameters

| Name    | Type    | Description   | **M/O** | **Note** |
|---------|---------|---------------|---------|----------|
| enabled | boolean | Use L2CAP     | M       | Falls back to GATT when the device does not support it |

### Returns

| Type          | Description  | **M/O** | **Note** |
|---------------|--------------|---------|----------|
| ReaderOptions | New options  | M       |          |

### Usage

```java
ReaderOptions.defaults().withL2cap(l2cap);
```

<br>

## 3.3. l2cap

### Description
`Returns whether L2CAP was requested.`

### Declaration

```java
public boolean l2cap();
```

### Parameters

N/A

### Returns

| Type    | Description             | **M/O** | **Note** |
|---------|-------------------------|---------|----------|
| boolean | `true` if L2CAP is on   | M       |          |

### Usage

```java
boolean l2cap = options.l2cap();
```

<br>

## 4. NfcEngagementReader

### Description
`Reads the holder's NFC handover with reader mode.`

The reader performs static or negotiated handover over ISO-DEP and returns an
[NfcHandoverResult](DataModel.md#14-nfchandoverresult). When the handover selected NFC data
retrieval, the tag link is kept open for `ReaderSession.start`.

### Declaration

```java
public final class NfcEngagementReader implements AutoCloseable
```

<br>

## 4.1. create

### Description
`Creates a reader bound to an activity.`

`preference` is the order offered in a negotiated handover request.

### Declaration

```java
public static NfcEngagementReader create(Activity activity, ModePreference preference);
public static NfcEngagementReader create(Activity activity, TransportPreference preference);
```

### Parameters

| Name       | Type                | Description            | **M/O** | **Note** |
|------------|---------------------|------------------------|---------|----------|
| activity   | Activity            | Foreground activity    | M       |          |
| preference | ModePreference / TransportPreference | Transport order | M | [TransportPreference](DataModel.md#4-transportpreference) |

### Returns

| Type                | Description | **M/O** | **Note** |
|---------------------|-------------|---------|----------|
| NfcEngagementReader | New reader  | M       |          |

### Throws

| Type               | Condition |
|--------------------|-----------|
| ProximityException | The device has no NFC adapter |

### Usage

```java
reader = NfcEngagementReader.create(this,
        settingsRepository.getTransportPreference(this, true));
```

<br>

## 4.2. isSupported

### Description
`Returns whether the device has an NFC adapter.`

### Declaration

```java
public static boolean isSupported(Context context);
```

### Parameters

| Name    | Type    | Description     | **M/O** | **Note** |
|---------|---------|-----------------|---------|----------|
| context | Context | Android context | M       |          |

### Returns

| Type    | Description                  | **M/O** | **Note** |
|---------|------------------------------|---------|----------|
| boolean | `true` if NFC hardware exists | M      |          |

### Usage

```java
if (!NfcEngagementReader.isSupported(this) || !NfcEngagementReader.isEnabled(this)) {
    viewModel.reportUnavailable(R.string.nfc_unavailable_message);
}
```

<br>

## 4.3. isEnabled

### Description
`Returns whether NFC is present and switched on.`

### Declaration

```java
public static boolean isEnabled(Context context);
```

### Parameters

| Name    | Type    | Description     | **M/O** | **Note** |
|---------|---------|-----------------|---------|----------|
| context | Context | Android context | M       |          |

### Returns

| Type    | Description          | **M/O** | **Note** |
|---------|----------------------|---------|----------|
| boolean | `true` if NFC is on  | M       |          |

### Usage

See [isSupported](#42-issupported).

<br>

## 4.4. start

### Description
`Enables reader mode and waits for a tap.`

One handover is delivered per `start`. A failed tap (not ISO-DEP, link lost, handover error) calls
`onError` and the reader keeps waiting for another tap. Callbacks run on the main thread.

### Declaration

```java
public void start(Listener listener);
```

### Parameters

| Name     | Type                         | Description | **M/O** | **Note** |
|----------|------------------------------|-------------|---------|----------|
| listener | NfcEngagementReader.Listener | Callbacks   | M       | [NfcEngagementReader.Listener](#47-nfcengagementreaderlistener) |

### Returns

N/A

### Usage

```java
active.start(new NfcEngagementReader.Listener() {
    @Override public void onHandover(@NonNull NfcHandoverResult result) {
        onTapped(result);
    }

    @Override public void onError(@NonNull ProximityException error) {
        viewModel.reportFailure(R.string.transfer_error_message);
    }
});
```

<br>

## 4.5. stop

### Description
`Disables reader mode and drops the listener.`

A handover that completes after `stop` is closed instead of delivered.

### Declaration

```java
public void stop();
```

### Parameters

N/A

### Returns

N/A

### Usage

```java
active.stop();
```

<br>

## 4.6. close

### Description
`Same as stop(). Allows try-with-resources.`

### Declaration

```java
public void close();
```

### Parameters

N/A

### Returns

N/A

### Usage

```java
@Override
protected void onDestroy() {
    super.onDestroy();
    if (reader != null) {
        reader.close();
    }
}
```

<br>

## 4.7. NfcEngagementReader.Listener

### Description
`Callbacks of NfcEngagementReader, called on the main thread.`

| Method     | Called when |
|------------|-------------|
| onHandover | A handover completed. Pass the result to `ReaderSession.start`, or close it with `NfcHandoverResults.closeQuietly` |
| onError    | A tap failed. The reader keeps waiting |

### Declaration

```java
public interface Listener {
    void onHandover(NfcHandoverResult result);
    void onError(ProximityException error);
}
```

### Parameters

| Name   | Type               | Description       | **M/O** | **Note** |
|--------|--------------------|-------------------|---------|----------|
| result | NfcHandoverResult  | Handover result   | M       | [NfcHandoverResult](DataModel.md#14-nfchandoverresult) |
| error  | ProximityException | Failure cause     | M       |          |

### Returns

N/A

### Usage

See [start](#44-start).

<br>

## 5. NfcTagDispatchGuard

### Description
`Keeps NFC tags from launching other apps while a screen is shown.`

It enables reader mode with a callback that ignores every tag. Use it on screens after the tap
(transfer status, result), where a second tap would otherwise be dispatched by the platform.

### Declaration

```java
public final class NfcTagDispatchGuard
```

<br>

## 5.1. create

### Description
`Creates a guard for an activity.`

On a device without NFC the guard does nothing.

### Declaration

```java
public static NfcTagDispatchGuard create(Activity activity);
```

### Parameters

| Name     | Type     | Description | **M/O** | **Note** |
|----------|----------|-------------|---------|----------|
| activity | Activity | Activity    | M       |          |

### Returns

| Type                | Description | **M/O** | **Note** |
|---------------------|-------------|---------|----------|
| NfcTagDispatchGuard | New guard   | M       |          |

### Usage

```java
tagDispatchGuard = NfcTagDispatchGuard.create(this);
```

<br>

## 5.2. engage

### Description
`Starts suppressing tag dispatch. Call it from onResume.`

### Declaration

```java
public void engage();
```

### Parameters

N/A

### Returns

N/A

### Usage

```java
tagDispatchGuard.engage();
```

<br>

## 5.3. release

### Description
`Stops suppressing tag dispatch. Call it from onPause.`

### Declaration

```java
public void release();
```

### Parameters

N/A

### Returns

N/A

### Usage

```java
tagDispatchGuard.release();
```

<br>

## 6. Capability

### Description
`Wi-Fi Aware support check, shared by the holder and the verifier app.`

`WifiAwareSupport` is in package `org.omnione.did.proximity.sdk.core.transport.wifiaware` and is in
both the holder and the reader aar.

### Declaration

```java
public final class WifiAwareSupport
```

<br>

## 6.1. WifiAwareSupport.isAvailable

### Description
`Returns whether Wi-Fi Aware can be used for mdoc transfer.`

`true` only when the API level is at least [MIN_SDK](#63-wifiawaresupportmin_sdk), the device has
`FEATURE_WIFI_AWARE`, Wi-Fi Aware is currently available, and (from API 30) the device supports
cipher suite `NCS-SK-128`.

### Declaration

```java
public static boolean isAvailable(Context context);
```

### Parameters

| Name    | Type    | Description     | **M/O** | **Note** |
|---------|---------|-----------------|---------|----------|
| context | Context | Android context | M       |          |

### Returns

| Type    | Description                  | **M/O** | **Note** |
|---------|------------------------------|---------|----------|
| boolean | `true` if Wi-Fi Aware is usable | M    |          |

### Usage

```java
public static boolean isSupported(@NonNull Context context) {
    return WifiAwareSupport.isAvailable(context);
}
```

<br>

## 6.2. WifiAwareSupport.supportedBands

### Description
`Returns the band bitmap advertised in the Wi-Fi Aware retrieval option.`

One byte: `0x04` (2.4 GHz) always, plus `0x10` (5 GHz) when the device supports 5 GHz.

### Declaration

```java
public static byte[] supportedBands(Context context);
```

### Parameters

| Name    | Type    | Description     | **M/O** | **Note** |
|---------|---------|-----------------|---------|----------|
| context | Context | Android context | M       |          |

### Returns

| Type   | Description        | **M/O** | **Note** |
|--------|--------------------|---------|----------|
| byte[] | One-byte band set  | M       |          |

### Usage

```java
byte[] bands = WifiAwareSupport.supportedBands(context);
```

<br>

## 6.3. WifiAwareSupport.MIN_SDK

### Description
`Lowest API level for Wi-Fi Aware transfer: Build.VERSION_CODES.Q (29).`

### Declaration

```java
public static final int MIN_SDK = Build.VERSION_CODES.Q;
```

### Parameters

N/A

### Returns

N/A

### Usage

```java
if (Build.VERSION.SDK_INT >= WifiAwareSupport.MIN_SDK) {
    return WifiAwareSupport.isAvailable(context);
}
```

<br>

# Value Object

## 1. ProximityResponse

### Description
`The holder's response, delivered by onResponse.`

The SDK creates it; apps only read it. The lists are unmodifiable and in document order:
`deviceAuth.get(i)` and `msoChecks.get(i)` belong to `documents.get(i)`.

### Declaration

```java
public final class ProximityResponse {
    public final List<Document> documents;
    public final int documentStatus;
    public final byte[] deviceResponse;
    public final byte[] sessionTranscript;
    public final List<DeviceAuthResult> deviceAuth;
    public final List<MsoCheck> msoChecks;

    public boolean deviceAuthVerified();
}
```

### Property

| Name              | Type                   | Description | **M/O** | **Note** |
|-------------------|------------------------|-------------|---------|----------|
| documents         | List&lt;Document&gt;         | Returned documents | M | [Document](DataModel.md#8-document) |
| documentStatus    | int                    | `DeviceResponse.status` | M | 0 = OK |
| deviceResponse    | byte[]                 | Decrypted `DeviceResponse` CBOR | M | |
| sessionTranscript | byte[]                 | Session transcript used | M | |
| deviceAuth        | List&lt;DeviceAuthResult&gt; | `DeviceAuth` result per document | M | [DeviceAuthResult](DataModel.md#10-deviceauthresult). Empty if the check could not run |
| msoChecks         | List&lt;MsoCheck&gt;         | MSO digest and validity result per document | M | [MsoCheck](DataModel.md#11-msocheck). A document whose MSO cannot be decoded is `DIGEST_FAILED`. The MSO is not signature-checked here |

### Method

| Name               | Returns | Description |
|--------------------|---------|-------------|
| deviceAuthVerified | boolean | `true` if there is one `DeviceAuthResult` per document and every one is `VERIFIED`. Also `true` when `documents` is empty — check `documents` first |

### Usage

```java
for (int i = 0; i < response.documents.size(); i++) {
    Document document = response.documents.get(i);
    DeviceAuthResult.Outcome auth = deviceAuthOf(response.deviceAuth, i);
}
String verdict = !response.documents.isEmpty() && response.deviceAuthVerified()
        ? "VERIFIED" : "NOT_VERIFIED";
```

<br>

# Usage

## 1. QR Verification Flow

1. Build the request: `ItemsRequest.of(docType, nameSpaces)`.
2. `ReaderSession.create(context, preference, ReaderOptions.defaults().withL2cap(l2cap))`.
3. Scan the holder's QR and call `start(engagementQr, request, listener)`.
4. `onMdocConnected` → `onResponse` → `onTerminated`.
5. For each `Document`, check `deviceAuth`, `msoChecks` and the issuer signature with
   [IssuerAuthVerifier](MdocTrust.md).

## 2. NFC Tap Flow

1. Check `NfcEngagementReader.isSupported` and `isEnabled`.
2. `NfcEngagementReader.create(activity, preference)` and `start(listener)`; `stop()` in `onPause`,
   `close()` in `onDestroy`.
3. In `onHandover`, pass the `NfcHandoverResult` to `ReaderSession.start(handover, request,
   listener)`. If it will not be used, call `NfcHandoverResults.closeQuietly(result)` so an open NFC
   link is released.
4. On the following screens, `NfcTagDispatchGuard.engage()` in `onResume` and `release()` in
   `onPause`.

<br>
