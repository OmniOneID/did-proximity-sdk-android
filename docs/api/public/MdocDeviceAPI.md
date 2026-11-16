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

Android MdocDevice API
==

- Subject: MdocDeviceAPI
- Writer: Eunjeong Kim
- Date: 2026-11-16
- Version: v1.0.0

| Version | Date       | History |
| ------- | ---------- | ------- |
| v1.0.0  | 2026-11-16 | Initial |

<div style="page-break-after: always;"></div>

# Table of Contents
- [Overview](#overview)
- [APIs](#api-list)
    - [1. HolderSession](#1-holdersession)
        - [1.1. create](#11-create)
        - [1.2. isNfcEngagementAvailable](#12-isnfcengagementavailable)
        - [1.3. deviceEngagementQr](#13-deviceengagementqr)
        - [1.4. start](#14-start)
        - [1.5. sendResponse](#15-sendresponse)
        - [1.6. terminate](#16-terminate)
        - [1.7. closeWithoutNotifying](#17-closewithoutnotifying)
        - [1.8. Constants](#18-constants)
    - [2. HolderSession.Listener](#2-holdersessionlistener)
        - [2.1. onReaderConnected](#21-onreaderconnected)
        - [2.2. onEngagementDelivered](#22-onengagementdelivered)
        - [2.3. onRequest](#23-onrequest)
        - [2.4. onResponseSent](#24-onresponsesent)
        - [2.5. onError](#25-onerror)
        - [2.6. onTerminated](#26-onterminated)
    - [3. TransferConfig](#3-transferconfig)
        - [3.1. ble](#31-ble)
        - [3.2. withWifiAware](#32-withwifiaware)
        - [3.3. bleMode](#33-blemode)
        - [3.4. wifiAware](#34-wifiaware)
    - [4. NfcEngagementPreference](#4-nfcengagementpreference)
        - [4.1. prefer](#41-prefer)
        - [4.2. release](#42-release)
- [Enumerators](#enumerators)
    - [1. EngagementMethod](#1-engagementmethod)
- [Value Object](#value-object)
    - [1. ProximityRequest](#1-proximityrequest)


# Overview

The APIs in this document are used by the **holder app** (the mdoc app) to present an mdoc to a
reader in proximity, as specified by ISO/IEC 18013-5.

| Item     | Value |
| -------- | ----- |
| Package  | `org.omnione.did.proximity.sdk.holder`, `org.omnione.did.proximity.sdk.holder.nfc` |
| Import   | `implementation files('libs/proximity-holder-1.0.0.aar')` (the fused aar also contains `proximity-core`) |
| Min SDK  | 26 |
| Shared types | [DataModel](DataModel.md), errors in [MdocProximityError](MdocProximityError.md) |

The SDK runs the device engagement and the encrypted session. It decrypts and parses the
reader's `DeviceRequest`, but it does not read or store documents, does not show a consent screen
and does not build or sign the `DeviceResponse`. The app hands the request to the wallet SDK and
passes the wallet SDK's plaintext `DeviceResponse` back to the session.

| Direction | Value                                    | Produced by | Rule |
| --------- | ---------------------------------------- | ----------- | ---- |
| SDK → app | `ProximityRequest.deviceRequest`         | reader      | The decrypted `DeviceRequest` CBOR |
| SDK → app | `ProximityRequest.sessionTranscript`     | this SDK    | Tagged `SessionTranscriptBytes`. Pass it to the wallet SDK **as is** |
| app → SDK | `sendResponse(deviceResponseCbor)`       | wallet SDK  | **Plaintext** `DeviceResponse`. The SDK encrypts it and sends it as `SessionData` |

Rules that apply to every API below:

- **One session = one transaction.** `start` may be called once; a second call throws
  `ProximityException("the session is already started")`. Create a new session to retry.
- The SDK does not specify the thread a `Listener` method is called on. Switch to the main thread
  before touching UI.
- Leaving the screen: call `terminate()` to tell the reader, or `closeWithoutNotifying()` to release
  the radio silently.
- The SDK declares the BLE, Wi-Fi Aware and NFC permissions and the HCE service
  (`MdocHostApduService`) in its manifest. The app still requests runtime permissions.

<br>

# API List

## 1. HolderSession

### Description
`Entry point of the holder app. One instance runs one proximity presentation.`

### Declaration

```java
public final class HolderSession
```

<br>

## 1.1. create

### Description
`Creates a session and its device engagement.`

A fresh ephemeral device key and one BLE service UUID are generated per session.
`create(Context, TransferConfig)` also arms NFC engagement so that a reader tap on the HCE service
is served by this session.

- Wi-Fi Aware is advertised only when `config.wifiAware()` is `true` **and**
  `WifiAwareSupport.isAvailable(context)` is `true`. Otherwise the session engages over BLE only.
- NFC data retrieval is added when [isNfcEngagementAvailable](#12-isnfcengagementavailable) is `true`.
- An L2CAP PSM is added to the BLE peripheral server option when the device supports it.

The `create(Transport, Deadline, BleMode)` overload injects a single transport. `Transport` and
`Deadline` are SDK-internal types; apps use the `Context` overloads.

### Declaration

```java
public static HolderSession create(android.content.Context context);
public static HolderSession create(android.content.Context context, BleTransferMode transferMode);
public static HolderSession create(android.content.Context context, TransferConfig config);
public static HolderSession create(Transport transport, Deadline deadline, BleMode mode);
```

### Parameters

| Name         | Type            | Description                         | **M/O** | **Note** |
|--------------|-----------------|-------------------------------------|---------|----------|
| context      | Context         | Android context                     | M       |          |
| transferMode | BleTransferMode | BLE roles to advertise              | O       | Default `BOTH`. [BleTransferMode](DataModel.md#2-bletransfermode) |
| config       | TransferConfig  | BLE roles and Wi-Fi Aware switch    | O       | [TransferConfig](#3-transferconfig) |

### Returns

| Type          | Description           | **M/O** | **Note** |
|---------------|-----------------------|---------|----------|
| HolderSession | A new, unstarted session | M    |          |

### Usage

```java
boolean wifiAware = WifiAwareSupport.isAvailable(appContext);
HolderSession holder = HolderSession.create(appContext,
        TransferConfig.ble(mode).withWifiAware(wifiAware));
```

<br>

## 1.2. isNfcEngagementAvailable

### Description
`Reports whether this device can serve NFC engagement.`

`true` when the device has an NFC adapter, it is enabled, and the device has
`FEATURE_NFC_HOST_CARD_EMULATION`.

### Declaration

```java
public static boolean isNfcEngagementAvailable(android.content.Context context);
```

### Parameters

| Name    | Type    | Description     | **M/O** | **Note** |
|---------|---------|-----------------|---------|----------|
| context | Context | Android context | M       |          |

### Returns

| Type    | Description                         | **M/O** | **Note** |
|---------|-------------------------------------|---------|----------|
| boolean | `true` if NFC engagement is usable  | M       |          |

### Usage

```java
boolean nfc = HolderSession.isNfcEngagementAvailable(this);
```

<br>

## 1.3. deviceEngagementQr

### Description
`Returns the QR payload of the device engagement.`

The value is `"mdoc:"` followed by the base64url (no padding) `DeviceEngagement`. Render it as a QR
code. See [EngagementCodec](DataModel.md#7-engagementcodec).

### Declaration

```java
public String deviceEngagementQr();
```

### Parameters

N/A

### Returns

| Type   | Description            | **M/O** | **Note** |
|--------|------------------------|---------|----------|
| String | `mdoc:` engagement URI | M       |          |

### Usage

```java
String qr = holder.deviceEngagementQr();
```

<br>

## 1.4. start

### Description
`Starts advertising and waits for a reader.`

Starts every transport of the engagement at once; the first one the reader connects over wins.
The engagement timer ([ENGAGEMENT_TIMEOUT_MS](#18-constants)) starts here. If session establishment
does not complete in time, `onError` is called with reason `ENGAGEMENT_TIMEOUT`.

### Declaration

```java
public void start(Listener listener);
```

### Parameters

| Name     | Type                   | Description         | **M/O** | **Note** |
|----------|------------------------|---------------------|---------|----------|
| listener | HolderSession.Listener | Session callbacks   | M       | [HolderSession.Listener](#2-holdersessionlistener) |

### Returns

N/A

### Throws

| Type               | Condition |
|--------------------|-----------|
| ProximityException | `start` was already called on this session |

### Usage

```java
holder.start(new HolderSession.Listener() {
    @Override public void onReaderConnected() { }
    @Override public void onRequest(@NonNull ProximityRequest request) { }
    @Override public void onResponseSent() { }
    @Override public void onError(@NonNull ProximityException error) { }
    @Override public void onTerminated() { }
});
```

<br>

## 1.5. sendResponse

### Description
`Encrypts and sends the DeviceResponse.`

Call it after `onRequest`, within [RESPONSE_TIMEOUT_MS](#18-constants). On success `onResponseSent`
is called. If no session is established, or encryption or sending fails, `onError` is called
instead of throwing.

### Declaration

```java
public void sendResponse(byte[] deviceResponseCbor);
```

### Parameters

| Name               | Type   | Description                         | **M/O** | **Note** |
|--------------------|--------|-------------------------------------|---------|----------|
| deviceResponseCbor | byte[] | Plaintext `DeviceResponse` CBOR     | M       | Built by the wallet SDK |

### Returns

N/A

### Usage

```java
s.holder.sendResponse(s.deviceResponse);
```

<br>

## 1.6. terminate

### Description
`Ends the session and notifies the reader.`

Sends `SessionData` with status 20 (session termination), stops every transport and calls
`onTerminated`. A failure to send the termination is logged and ignored.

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
s.holder.terminate();
```

<br>

## 1.7. closeWithoutNotifying

### Description
`Ends the session silently.`

Stops every transport and clears the session keys without sending a termination message and
without calling `onTerminated`. Use it when the session is discarded before it was started or when
another session replaced it.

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
holder.closeWithoutNotifying();
```

<br>

## 1.8. Constants

### Description
`Session timeouts and NFC data retrieval limits.`

### Declaration

```java
public static final long ENGAGEMENT_TIMEOUT_MS = 90_000L;
public static final long RESPONSE_TIMEOUT_MS = 60_000L;
public static final int NFC_MAX_COMMAND_LENGTH = 0xFFFF;
public static final int NFC_MAX_RESPONSE_LENGTH = 0x10000;
```

### Property

| Name                    | Type | Description | **M/O** | **Note** |
|-------------------------|------|-------------|---------|----------|
| ENGAGEMENT_TIMEOUT_MS   | long | Time from `start` until session establishment | M | 90 s. Expiry → `Reason.ENGAGEMENT_TIMEOUT` |
| RESPONSE_TIMEOUT_MS     | long | Time from `onRequest` until `sendResponse` | M | 60 s. Expiry sends termination, then `Reason.RESPONSE_TIMEOUT` |
| NFC_MAX_COMMAND_LENGTH  | int  | Max command length advertised for NFC data retrieval | M | |
| NFC_MAX_RESPONSE_LENGTH | int  | Max response length advertised for NFC data retrieval | M | |

<br>

## 2. HolderSession.Listener

### Description
`Callbacks of a holder session.`

`onEngagementDelivered` has an empty default implementation; the other methods must be implemented.
After `onError` or `onTerminated` the session is ended.

### Declaration

```java
public interface Listener {
    void onReaderConnected();
    void onRequest(ProximityRequest request);
    void onResponseSent();
    void onError(ProximityException error);
    void onTerminated();
    default void onEngagementDelivered(EngagementMethod method);
}
```

<br>

## 2.1. onReaderConnected

### Description
`A reader connected over one of the transports.`

### Declaration

```java
void onReaderConnected();
```

### Parameters

N/A

### Returns

N/A

### Usage

```java
@Override
public void onReaderConnected() {
    StateListener l = stateListener;
    if (l != null) l.onReaderConnected();
}
```

<br>

## 2.2. onEngagementDelivered

### Description
`Reports how the reader received the engagement.`

Called once the session is established, before `onRequest`. `NFC` means the reader tapped and the
session transcript uses the NFC handover; `QR` means the reader scanned the QR code.

### Declaration

```java
default void onEngagementDelivered(EngagementMethod method);
```

### Parameters

| Name   | Type             | Description              | **M/O** | **Note** |
|--------|------------------|--------------------------|---------|----------|
| method | EngagementMethod | How engagement happened  | M       | [EngagementMethod](#1-engagementmethod) |

### Returns

N/A

### Usage

```java
@Override
public void onEngagementDelivered(@NonNull EngagementMethod method) {
    StateListener l = stateListener;
    if (l != null) l.onEngagementDelivered(method);
}
```

<br>

## 2.3. onRequest

### Description
`The reader's DeviceRequest arrived.`

The response timer ([RESPONSE_TIMEOUT_MS](#18-constants)) starts just before this call.

### Declaration

```java
void onRequest(ProximityRequest request);
```

### Parameters

| Name    | Type             | Description          | **M/O** | **Note** |
|---------|------------------|----------------------|---------|----------|
| request | ProximityRequest | The decrypted request | M      | [ProximityRequest](#1-proximityrequest) |

### Returns

N/A

### Usage

```java
@Override
public void onRequest(@NonNull ProximityRequest request) {
    s.request = request;
    s.requestFuture.complete(request);
}
```

<br>

## 2.4. onResponseSent

### Description
`The DeviceResponse was handed to the transport.`

### Declaration

```java
void onResponseSent();
```

### Parameters

N/A

### Returns

N/A

### Usage

```java
@Override
public void onResponseSent() {
    AppLog.d(TAG, "onResponseSent");
}
```

<br>

## 2.5. onError

### Description
`The session failed and has been ended.`

Check `error.reason()` to tell timeouts from other failures. See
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
    s.failure = error;
    s.requestFuture.completeExceptionally(error);
}
```

<br>

## 2.6. onTerminated

### Description
`The session ended normally.`

Called when the reader sent session termination (status 20), the transport disconnected, or the app
called `terminate()`.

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
    s.requestFuture.completeExceptionally(
            new ProximitySessionEndedException("the verifier ended the session"));
}
```

<br>

## 3. TransferConfig

### Description
`Immutable transfer options for HolderSession.create.`

### Declaration

```java
public final class TransferConfig
```

<br>

## 3.1. ble

### Description
`Creates a configuration with the given BLE roles and Wi-Fi Aware off.`

### Declaration

```java
public static TransferConfig ble(BleTransferMode bleMode);
```

### Parameters

| Name    | Type            | Description            | **M/O** | **Note** |
|---------|-----------------|------------------------|---------|----------|
| bleMode | BleTransferMode | BLE roles to advertise | M       | [BleTransferMode](DataModel.md#2-bletransfermode) |

### Returns

| Type           | Description        | **M/O** | **Note** |
|----------------|--------------------|---------|----------|
| TransferConfig | New configuration  | M       |          |

### Usage

```java
TransferConfig config = TransferConfig.ble(BleTransferMode.BOTH);
```

<br>

## 3.2. withWifiAware

### Description
`Returns a copy with Wi-Fi Aware switched on or off.`

### Declaration

```java
public TransferConfig withWifiAware(boolean enabled);
```

### Parameters

| Name    | Type    | Description             | **M/O** | **Note** |
|---------|---------|-------------------------|---------|----------|
| enabled | boolean | Advertise Wi-Fi Aware   | M       | Ignored at `create` when the device does not support it |

### Returns

| Type           | Description        | **M/O** | **Note** |
|----------------|--------------------|---------|----------|
| TransferConfig | New configuration  | M       |          |

### Usage

```java
TransferConfig.ble(mode).withWifiAware(wifiAware);
```

<br>

## 3.3. bleMode

### Description
`Returns the BLE roles.`

### Declaration

```java
public BleTransferMode bleMode();
```

### Parameters

N/A

### Returns

| Type            | Description | **M/O** | **Note** |
|-----------------|-------------|---------|----------|
| BleTransferMode | BLE roles   | M       |          |

### Usage

```java
BleTransferMode mode = config.bleMode();
```

<br>

## 3.4. wifiAware

### Description
`Returns whether Wi-Fi Aware was requested.`

### Declaration

```java
public boolean wifiAware();
```

### Parameters

N/A

### Returns

| Type    | Description                  | **M/O** | **Note** |
|---------|------------------------------|---------|----------|
| boolean | `true` if Wi-Fi Aware is on  | M       |          |

### Usage

```java
boolean wifiAware = config.wifiAware();
```

<br>

## 4. NfcEngagementPreference

### Description
`Makes the SDK's HCE service the preferred NFC service while an activity is in the foreground.`

Without it, another wallet installed on the device may answer the reader's tap.

### Declaration

```java
public final class NfcEngagementPreference
```

<br>

## 4.1. prefer

### Description
`Sets the HCE service as the foreground preferred service.`

Call it from `onResume`. Returns `false` and changes nothing when the device has no usable NFC
adapter or HCE, when the platform does not allow a foreground preference for category `other`, or
when the platform rejects the request. The one-argument overload uses the SDK's
`MdocHostApduService`.

### Declaration

```java
public static boolean prefer(Activity activity);
public static boolean prefer(Activity activity, ComponentName service);
```

### Parameters

| Name     | Type          | Description                 | **M/O** | **Note** |
|----------|---------------|-----------------------------|---------|----------|
| activity | Activity      | The resumed activity        | M       |          |
| service  | ComponentName | HCE service to prefer       | O       | Default `MdocHostApduService` |

### Returns

| Type    | Description                          | **M/O** | **Note** |
|---------|--------------------------------------|---------|----------|
| boolean | `true` if the preference was applied | M       |          |

### Usage

```java
@Override
protected void onResume() {
    super.onResume();
    NfcEngagementPreference.prefer(this);
}
```

<br>

## 4.2. release

### Description
`Clears the foreground preferred service.`

Call it from `onPause`. While an NFC data retrieval session is live, the preference is kept so the
transfer is not cut off.

### Declaration

```java
public static void release(Activity activity);
```

### Parameters

| Name     | Type     | Description            | **M/O** | **Note** |
|----------|----------|------------------------|---------|----------|
| activity | Activity | The pausing activity   | M       |          |

### Returns

N/A

### Usage

```java
@Override
protected void onPause() {
    NfcEngagementPreference.release(this);
    super.onPause();
}
```

<br>

# Enumerators

## 1. EngagementMethod

### Description
`How the reader received the device engagement.`

### Declaration

```java
public enum EngagementMethod {
    QR,
    NFC
}
```

### Property

| Name | Description |
|------|-------------|
| QR   | The reader scanned `deviceEngagementQr()` |
| NFC  | The reader tapped and read the NFC handover |

<br>

# Value Object

## 1. ProximityRequest

### Description
`The reader's request, delivered by onRequest.`

The SDK creates it; apps only read the fields. Byte arrays are copies.

### Declaration

```java
public final class ProximityRequest {
    public final byte[] deviceRequest;
    public final String docType;
    public final Map<String, Map<String, Boolean>> requestedElements;
    public final byte[] sessionTranscript;
    public final byte[] readerAuth;
}
```

### Property

| Name              | Type                              | Description | **M/O** | **Note** |
|-------------------|-----------------------------------|-------------|---------|----------|
| deviceRequest     | byte[]                            | Decrypted `DeviceRequest` CBOR | M | Pass to the wallet SDK |
| docType           | String                            | docType of the **first** `docRequest` | M | Later `docRequests` are only in `deviceRequest` |
| requestedElements | Map&lt;String, Map&lt;String, Boolean&gt;&gt; | namespace → element → intentToRetain of the first `docRequest` | M | |
| sessionTranscript | byte[]                            | Tagged `SessionTranscriptBytes` | M | Pass to the wallet SDK as is |
| readerAuth        | byte[]                            | `ReaderAuth` COSE_Sign1 of the first `docRequest` | O | `null` when the reader did not sign |

<br>
