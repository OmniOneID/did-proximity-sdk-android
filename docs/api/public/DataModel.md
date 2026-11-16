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

Android DataModel
==

- Subject: DataModel
- Writer: Eunjeong Kim
- Date: 2026-11-16
- Version: v1.0.0

| Version | Date       | History |
| ------- | ---------- | ------- |
| v1.0.0  | 2026-11-16 | Initial |

<div style="page-break-after: always;"></div>

# Table of Contents
- [Overview](#overview)
- [Engagement and Transport](#engagement-and-transport)
    - [1. BleMode](#1-blemode)
    - [2. BleTransferMode](#2-bletransfermode)
    - [3. TransportMode](#3-transportmode)
    - [4. TransportPreference](#4-transportpreference)
    - [5. ModePreference](#5-modepreference)
    - [6. DeviceEngagement](#6-deviceengagement)
    - [7. EngagementCodec](#7-engagementcodec)
- [Messages and Verification Results](#messages-and-verification-results)
    - [8. Document](#8-document)
    - [9. ItemsRequest](#9-itemsrequest)
    - [10. DeviceAuthResult](#10-deviceauthresult)
    - [11. MsoCheck](#11-msocheck)
- [NFC Handover](#nfc-handover)
    - [12. HandoverMessages](#12-handovermessages)
    - [13. BleCarrier](#13-blecarrier)
    - [14. NfcHandoverResult](#14-nfchandoverresult)
    - [15. NfcHandoverResults](#15-nfchandoverresults)
    - [16. ApduChannel](#16-apduchannel)


# Overview

Types shared by the holder API ([MdocDeviceAPI](MdocDeviceAPI.md)) and the reader API
([MdocReaderAPI](MdocReaderAPI.md)). All of them are in `proximity-core`, which both fused aars
contain.

| Package | Types |
| ------- | ----- |
| `org.omnione.did.proximity.sdk.core.engagement` | BleMode, BleTransferMode, TransportMode, TransportPreference, ModePreference, DeviceEngagement, EngagementCodec |
| `org.omnione.did.proximity.sdk.core.message` | Document, ItemsRequest, DeviceAuthResult, MsoCheck |
| `org.omnione.did.proximity.sdk.core.nfc` | HandoverMessages, BleCarrier, NfcHandoverResult, NfcHandoverResults, ApduChannel |

Only the members the apps use are documented for `HandoverMessages`, `BleCarrier` and
`ApduChannel`. The other public members of those types are internal to the NFC handover and are not
part of this API.

> `BleTransferMode` here is `org.omnione.did.proximity.sdk.core.engagement.BleTransferMode`. The
> holder and verifier apps each have their own `BleTransferMode` for settings; check the import.

<br>

# Engagement and Transport

## 1. BleMode

### Description
`mdoc BLE role, named from the holder's side.`

### Declaration

```java
public enum BleMode {
    PERIPHERAL_SERVER,
    CENTRAL_CLIENT
}
```

### Property

| Name              | Description |
|-------------------|-------------|
| PERIPHERAL_SERVER | The holder advertises as GATT server; the reader scans and connects |
| CENTRAL_CLIENT    | The reader advertises as GATT server; the holder scans and connects |

<br>

## 2. BleTransferMode

### Description
`Set of BLE roles a holder advertises.`

### Declaration

```java
public enum BleTransferMode {
    BOTH(BleMode.CENTRAL_CLIENT, BleMode.PERIPHERAL_SERVER),
    CENTRAL_CLIENT(BleMode.CENTRAL_CLIENT),
    PERIPHERAL_SERVER(BleMode.PERIPHERAL_SERVER);

    public Set<BleMode> modes();
    public static BleTransferMode of(BleMode mode);
}
```

### Property

| Name              | Description |
|-------------------|-------------|
| BOTH              | Advertise both roles |
| CENTRAL_CLIENT    | mdoc central client only |
| PERIPHERAL_SERVER | mdoc peripheral server only |

### Method

| Name  | Returns          | Description |
|-------|------------------|-------------|
| modes | Set&lt;BleMode&gt; | A copy of the roles in this set |
| of    | BleTransferMode  | The single-role value for `mode` |

### Usage

```java
BleTransferMode mode = override != null ? BleTransferMode.of(override) : BleTransferMode.BOTH;
```

<br>

## 3. TransportMode

### Description
`Data retrieval transport.`

### Declaration

```java
public enum TransportMode {
    BLE_CENTRAL_CLIENT(BleMode.CENTRAL_CLIENT),
    BLE_PERIPHERAL_SERVER(BleMode.PERIPHERAL_SERVER),
    WIFI_AWARE(null),
    NFC(null);

    public static TransportMode of(BleMode mode);
    public BleMode ble();
}
```

### Property

| Name                  | Description |
|-----------------------|-------------|
| BLE_CENTRAL_CLIENT    | BLE, mdoc central client mode |
| BLE_PERIPHERAL_SERVER | BLE, mdoc peripheral server mode |
| WIFI_AWARE            | Wi-Fi Aware |
| NFC                   | NFC data retrieval (only after an NFC handover) |

### Method

| Name | Returns       | Description |
|------|---------------|-------------|
| of   | TransportMode | The BLE transport for `mode` |
| ble  | BleMode       | The BLE role, or `null` for `WIFI_AWARE` and `NFC` |

### Usage

```java
if (handover.selected() == TransportMode.NFC) {
    startNfcTransfer(handover);
}
```

<br>

## 4. TransportPreference

### Description
`Ordered list of transports a reader accepts, most preferred first.`

Immutable. Duplicates are dropped. An empty list throws `ProximityException`.

### Declaration

```java
public final class TransportPreference {
    public static TransportPreference of(TransportMode... order);
    public static TransportPreference of(List<TransportMode> order);
    public static TransportPreference from(ModePreference preference);
    public List<TransportMode> order();
    public TransportPreference without(TransportMode mode);
}
```

### Method

| Name    | Returns                   | Description |
|---------|---------------------------|-------------|
| of      | TransportPreference       | Preference in the given order |
| from    | TransportPreference       | The two BLE transports in `preference` order |
| order   | List&lt;TransportMode&gt; | Unmodifiable order |
| without | TransportPreference       | A copy without `mode`. Throws `ProximityException` if nothing is left |

### Usage

```java
DeviceEngagement.parse(EngagementCodec.decode(engagement), TransportPreference.of(modes));
```

<br>

## 5. ModePreference

### Description
`BLE-only preference order.`

### Declaration

```java
public enum ModePreference {
    PERIPHERAL_SERVER_FIRST(BleMode.PERIPHERAL_SERVER, BleMode.CENTRAL_CLIENT),
    CENTRAL_CLIENT_FIRST(BleMode.CENTRAL_CLIENT, BleMode.PERIPHERAL_SERVER);

    public List<TransportMode> transports();
    public BleMode preferred(Set<BleMode> available);
}
```

### Property

| Name                    | Description |
|-------------------------|-------------|
| PERIPHERAL_SERVER_FIRST | Peripheral server, then central client |
| CENTRAL_CLIENT_FIRST    | Central client, then peripheral server. Default of `ReaderSession.create(Context)` |

### Method

| Name       | Returns                   | Description |
|------------|---------------------------|-------------|
| transports | List&lt;TransportMode&gt; | The order as BLE transports |
| preferred  | BleMode                   | The first mode in this order that `available` contains. Throws `ProximityException` if none |

### Usage

```java
BleMode mode = settingsRepository.getBleMode().holderModePreference()
        .preferred(selected.carrier.modes());
```

<br>

## 6. DeviceEngagement

### Description
`ISO/IEC 18013-5 DeviceEngagement structure.`

The verifier app uses `parse` to validate a scanned QR before starting a session. `parse` keeps the
one retrieval method that comes first in the preference; if the engagement offers none of them it
throws `UnsupportedTransportException`. Other malformed input throws `ProximityException`.

### Declaration

```java
public final class DeviceEngagement {
    public static DeviceEngagement parse(byte[] encoded);
    public static DeviceEngagement parse(byte[] encoded, ModePreference preference);
    public static DeviceEngagement parse(byte[] encoded, TransportPreference preference);
    public static DeviceEngagement parseNfc(byte[] encoded);
    public static DeviceEngagement forQr(ECPublicKey eDeviceKey, UUID serviceUuid);
    public static DeviceEngagement forQr(ECPublicKey eDeviceKey, UUID serviceUuid, BleMode mode);
    public static DeviceEngagement forQr(ECPublicKey eDeviceKey, Map<BleMode, UUID> uuids);
    public static DeviceEngagement forQr(ECPublicKey eDeviceKey, List<DeviceRetrievalMethod> methods);
    public static DeviceEngagement forNfc(ECPublicKey eDeviceKey);
    public boolean hasRetrievalMethods();
    public List<DeviceRetrievalMethod> retrievalMethods();
    public DeviceRetrievalMethod retrievalMethod();
    public UUID serviceUuid();
    public ECPublicKey eDeviceKey();
    public byte[] eDeviceKeyBytes();
    public BleMode mode();
    public byte[] encode();
}
```

### Method

| Name                | Returns          | Description |
|---------------------|------------------|-------------|
| parse               | DeviceEngagement | Parses a QR engagement. Default preference `CENTRAL_CLIENT_FIRST` |
| parseNfc            | DeviceEngagement | Parses an NFC engagement (no retrieval methods) |
| forQr / forNfc      | DeviceEngagement | Builds an engagement. Used by `HolderSession` |
| hasRetrievalMethods | boolean          | `true` if retrieval methods are present |
| retrievalMethods    | List&lt;DeviceRetrievalMethod&gt; | All retrieval methods |
| retrievalMethod     | DeviceRetrievalMethod | The single retrieval method. Throws if there is not exactly one |
| serviceUuid         | UUID             | BLE service UUID of the retrieval method |
| eDeviceKey          | ECPublicKey      | Holder's ephemeral key |
| eDeviceKeyBytes     | byte[]           | Tagged COSE_Key bytes of the ephemeral key |
| mode                | BleMode          | BLE role of the retrieval method |
| encode              | byte[]           | CBOR encoding |

`DeviceRetrievalMethod` is an SDK-internal type and is not documented.

### Usage

```java
try {
    DeviceEngagement.parse(EngagementCodec.decode(engagement));
    return true;
} catch (UnsupportedTransportException e) {
    return true;
} catch (RuntimeException e) {
    return false;
}
```

<br>

## 7. EngagementCodec

### Description
`Converts between DeviceEngagement bytes and the mdoc: QR string.`

### Declaration

```java
public final class EngagementCodec {
    public static String encode(byte[] deviceEngagement);
    public static byte[] decode(String qr);
}
```

### Method

| Name   | Returns | Description |
|--------|---------|-------------|
| encode | String  | `"mdoc:"` + base64url without padding |
| decode | byte[]  | Reverse of `encode`. Throws `ProximityException` if the scheme is not `mdoc:` or the payload is not base64url |

### Usage

```java
byte[] engagementBytes = EngagementCodec.decode(qr);
```

<br>

# Messages and Verification Results

## 8. Document

### Description
`One document of a DeviceResponse.`

Created by the SDK. Maps are unmodifiable; byte arrays are copies.

### Declaration

```java
public final class Document {
    public final String docType;
    public final Map<String, Map<String, Object>> nameSpaces;
    public final byte[] issuerAuth;
    public final byte[] deviceSigned;
    public final boolean hasX5Chain;
    public final String validFrom;
    public final String validUntil;

    public Map<String, Object> flatClaims();
}
```

### Property

| Name         | Type                                       | Description | **M/O** | **Note** |
|--------------|--------------------------------------------|-------------|---------|----------|
| docType      | String                                     | Document type | M | |
| nameSpaces   | Map&lt;String, Map&lt;String, Object&gt;&gt; | namespace → element → value | M | |
| issuerAuth   | byte[]                                     | `IssuerAuth` COSE_Sign1 | M | Input to [IssuerAuthVerifier](MdocTrust.md) |
| deviceSigned | byte[]                                     | `DeviceSigned` CBOR | O | |
| hasX5Chain   | boolean                                    | `IssuerAuth` carries an `x5chain` header | M | |
| validFrom    | String                                     | MSO `validityInfo.validFrom` | O | tdate text as sent; an epoch integer becomes ISO-8601 |
| validUntil   | String                                     | MSO `validityInfo.validUntil` | O | tdate text as sent; an epoch integer becomes ISO-8601 |

### Method

| Name       | Returns                     | Description |
|------------|-----------------------------|-------------|
| flatClaims | Map&lt;String, Object&gt;   | All elements of all namespaces in one map. A later namespace overwrites an equal element name |

### Usage

```java
Document document = response.documents.get(i);
Map<String, Object> claims = document.flatClaims();
```

<br>

## 9. ItemsRequest

### Description
`The elements a reader requests for one docType.`

### Declaration

```java
public final class ItemsRequest {
    public static ItemsRequest of(String docType, Map<String, Map<String, Boolean>> requestedElements);
    public String docType();
    public Map<String, Map<String, Boolean>> requestedElements();
    public byte[] readerAuth();
}
```

### Method

| Name              | Returns | Description |
|-------------------|---------|-------------|
| of                | ItemsRequest | Request without reader authentication. The map is copied |
| docType           | String  | Document type |
| requestedElements | Map&lt;String, Map&lt;String, Boolean&gt;&gt; | namespace → element → intentToRetain, unmodifiable |
| readerAuth        | byte[]  | Always `null` for a request built with `of` |

### Usage

```java
Map<String, Boolean> elements = new LinkedHashMap<>();
elements.put("family_name", false);
Map<String, Map<String, Boolean>> nameSpaces = new LinkedHashMap<>();
nameSpaces.put(group.nameSpace, elements);
ItemsRequest request = ItemsRequest.of(group.docType, nameSpaces);
```

<br>

## 10. DeviceAuthResult

### Description
`Result of the DeviceAuth check for one document.`

### Declaration

```java
public final class DeviceAuthResult {
    public enum Outcome { VERIFIED, INVALID, ABSENT }
    public enum Method { SIGNATURE, MAC, NONE }

    public final Outcome outcome;
    public final Method method;
    public final String detail;

    public boolean verified();
}
```

### Property

| Name    | Type    | Description | **M/O** | **Note** |
|---------|---------|-------------|---------|----------|
| outcome | Outcome | `VERIFIED`, `INVALID` (check failed) or `ABSENT` (no `DeviceAuth`) | M | |
| method  | Method  | `SIGNATURE` (deviceSignature), `MAC` (deviceMac) or `NONE` | M | |
| detail  | String  | Failure reason | O | `null` when verified |

### Method

| Name     | Returns | Description |
|----------|---------|-------------|
| verified | boolean | `outcome == VERIFIED` |

### Usage

```java
return outcome == DeviceAuthResult.Outcome.VERIFIED ? "Yes" : "No";
```

<br>

## 11. MsoCheck

### Description
`Result of the MSO value digest and validity period check for one document.`

The digest check recomputes each returned `IssuerSignedItem` digest with the MSO `digestAlgorithm`
(`SHA-256`, `SHA-384` or `SHA-512`) and compares it with `valueDigests`. The validity check compares
the current time with `validityInfo.validFrom` and `validUntil`. The issuer signature is not checked
here.

### Declaration

```java
public final class MsoCheck {
    public enum Outcome { PASSED, DIGEST_FAILED, VALIDITY_FAILED }

    public final Outcome outcome;
    public final String detail;

    public boolean passed();
    public static List<MsoCheck> verify(byte[] deviceResponse, Instant now);
}
```

### Property

| Name    | Type    | Description | **M/O** | **Note** |
|---------|---------|-------------|---------|----------|
| outcome | Outcome | `PASSED`, `DIGEST_FAILED` or `VALIDITY_FAILED` | M | |
| detail  | String  | Failure reason | O | `null` when passed |

### Method

| Name   | Returns              | Description |
|--------|----------------------|-------------|
| passed | boolean              | `outcome == PASSED` |
| verify | List&lt;MsoCheck&gt; | Runs the checks on a `DeviceResponse`. `ReaderSession` already does this and puts the result in `ProximityResponse.msoChecks` |

### Usage

```java
MsoCheck check = response.msoChecks.get(i);
boolean ok = check.passed();
```

<br>

# NFC Handover

## 12. HandoverMessages

### Description
`NFC Forum handover message codec. Only parseHandoverSelect and Selected are documented.`

### Declaration

```java
public final class HandoverMessages {
    public static Selected parseHandoverSelect(byte[] ndefMessage);

    public static final class Selected {
        public final BleCarrier carrier;
        public final NfcCarrier nfcCarrier;
        public final byte[] deviceEngagement;
    }
}
```

### Method

| Name                | Returns  | Description |
|---------------------|----------|-------------|
| parseHandoverSelect | Selected | Parses a Handover Select NDEF message. Throws `UnsupportedTransportException` if it carries neither a BLE nor an NFC carrier, `ProximityException` if the Handover Select or DeviceEngagement record is missing |

### Property (Selected)

| Name             | Type       | Description | **M/O** | **Note** |
|------------------|------------|-------------|---------|----------|
| carrier          | BleCarrier | First BLE alternative carrier | O | [BleCarrier](#13-blecarrier) |
| nfcCarrier       | NfcCarrier | NFC alternative carrier | O | SDK-internal type |
| deviceEngagement | byte[]     | DeviceEngagement record payload | M | |

### Usage

```java
HandoverMessages.Selected selected = HandoverMessages.parseHandoverSelect(handoverSelect);
if (selected.carrier == null) {
    throw new ProximityException("the injected Handover Select carries no BLE carrier");
}
```

<br>

## 13. BleCarrier

### Description
`BLE alternative carrier of a handover. Only the members the verifier app reads are documented.`

### Declaration

```java
public final class BleCarrier {
    public UUID serviceUuid();
    public Set<BleMode> modes();
    public Integer psm();
}
```

### Method

| Name        | Returns          | Description |
|-------------|------------------|-------------|
| serviceUuid | UUID             | BLE service UUID, or `null` |
| modes       | Set&lt;BleMode&gt; | BLE roles the carrier offers |
| psm         | Integer          | L2CAP PSM, or `null` |

### Usage

```java
UUID serviceUuid = selected.carrier.serviceUuid();
BleMode mode = preference.preferred(selected.carrier.modes());
Integer psm = mode == BleMode.PERIPHERAL_SERVER ? selected.carrier.psm() : null;
```

<br>

## 14. NfcHandoverResult

### Description
`Outcome of an NFC handover: the engagement, the selected transport and the handover messages.`

Returned by `NfcEngagementReader.Listener.onHandover` and passed to `ReaderSession.start`. When
`selected()` is `NFC`, `channel()` is the open tag link; close it with
[NfcHandoverResults.closeQuietly](#15-nfchandoverresults) if the result is not used.

### Declaration

```java
public final class NfcHandoverResult {
    public byte[] deviceEngagement();
    public ECPublicKey eDeviceKey();
    public byte[] eDeviceKeyBytes();
    public TransportMode selected();
    public BleMode mode();
    public UUID serviceUuid();
    public NfcOptions nfcOptions();
    public ApduChannel channel();
    public byte[] handoverSelect();
    public Integer psm();
    public byte[] handoverRequest();
    public boolean negotiated();
    public byte[] sessionTranscript(byte[] eReaderKeyCoseKey);
}
```

### Method

| Name              | Returns       | Description |
|-------------------|---------------|-------------|
| deviceEngagement  | byte[]        | NFC DeviceEngagement bytes |
| eDeviceKey        | ECPublicKey   | Holder's ephemeral key |
| eDeviceKeyBytes   | byte[]        | Tagged COSE_Key bytes |
| selected          | TransportMode | Transport chosen by the handover |
| mode              | BleMode       | BLE role, `null` unless BLE was selected |
| serviceUuid       | UUID          | BLE service UUID, `null` unless BLE was selected |
| nfcOptions        | NfcOptions    | NFC data retrieval limits, `null` unless NFC was selected. SDK-internal type |
| channel           | ApduChannel   | Open tag link, `null` unless NFC was selected. [ApduChannel](#16-apduchannel) |
| handoverSelect    | byte[]        | Handover Select message |
| psm               | Integer       | L2CAP PSM, or `null` |
| handoverRequest   | byte[]        | Handover Request message, `null` for static handover |
| negotiated        | boolean       | `true` for negotiated handover |
| sessionTranscript | byte[]        | NFC session transcript for the given reader key. Used by `ReaderSession` |

### Usage

```java
Log.i(TAG, "handoverSelect=" + hex(result.handoverSelect()));
```

<br>

## 15. NfcHandoverResults

### Description
`Factory and cleanup for NfcHandoverResult.`

### Declaration

```java
public final class NfcHandoverResults {
    public static NfcHandoverResult of(byte[] deviceEngagement, BleMode mode, UUID serviceUuid,
                                       byte[] handoverSelect, byte[] handoverRequest);
    public static NfcHandoverResult of(byte[] deviceEngagement, BleMode mode, UUID serviceUuid,
                                       byte[] handoverSelect, byte[] handoverRequest, Integer psm);
    public static NfcHandoverResult nfc(byte[] deviceEngagement, NfcOptions nfcOptions,
                                        byte[] handoverSelect, byte[] handoverRequest,
                                        ApduChannel channel);
    public static void closeQuietly(NfcHandoverResult result);
}
```

### Method

| Name         | Returns           | Description |
|--------------|-------------------|-------------|
| of           | NfcHandoverResult | Result for a BLE handover. Throws `ProximityException` if `psm` is set with a mode other than `PERIPHERAL_SERVER`, or if the engagement carries retrieval methods |
| nfc          | NfcHandoverResult | Result for NFC data retrieval |
| closeQuietly | void              | Closes `result.channel()` if there is one. `null` is allowed. Close errors are logged and ignored |

### Usage

```java
onTapped(NfcHandoverResults.of(selected.deviceEngagement, mode, serviceUuid,
        handoverSelect, handoverRequest, psm));
```

```java
NfcHandoverResults.closeQuietly(handover);
```

<br>

## 16. ApduChannel

### Description
`The tag link kept open for NFC data retrieval. Only the members the verifier app uses are documented.`

### Declaration

```java
public interface ApduChannel {
    default boolean isLinkOpen();
    default void close();
}
```

### Method

| Name       | Returns | Description |
|------------|---------|-------------|
| isLinkOpen | boolean | `true` while the tag link is open |
| close      | void    | Closes the link. Prefer `NfcHandoverResults.closeQuietly` |

### Usage

```java
boolean open = handover.channel() != null && handover.channel().isLinkOpen();
```

<br>
