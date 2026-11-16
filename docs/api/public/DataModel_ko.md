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
- Writer: 김은정
- Date: 2026-11-16
- Version: v1.0.0

| Version | Date       | History   |
| ------- | ---------- | --------- |
| v1.0.0  | 2026-11-16 | 초기 작성 |

<div style="page-break-after: always;"></div>

# 목차
- [개요](#개요)
- [Engagement 와 전송](#engagement-와-전송)
    - [1. BleMode](#1-blemode)
    - [2. BleTransferMode](#2-bletransfermode)
    - [3. TransportMode](#3-transportmode)
    - [4. TransportPreference](#4-transportpreference)
    - [5. ModePreference](#5-modepreference)
    - [6. DeviceEngagement](#6-deviceengagement)
    - [7. EngagementCodec](#7-engagementcodec)
- [메시지와 검증 결과](#메시지와-검증-결과)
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


# 개요

홀더 API([MdocDeviceAPI](MdocDeviceAPI_ko.md))와 리더 API([MdocReaderAPI](MdocReaderAPI_ko.md))가 함께 쓰는
타입이다. 모두 `proximity-core` 에 있으며, 두 fused aar 에 모두 들어 있다.

| Package | Types |
| ------- | ----- |
| `org.omnione.did.proximity.sdk.core.engagement` | BleMode, BleTransferMode, TransportMode, TransportPreference, ModePreference, DeviceEngagement, EngagementCodec |
| `org.omnione.did.proximity.sdk.core.message` | Document, ItemsRequest, DeviceAuthResult, MsoCheck |
| `org.omnione.did.proximity.sdk.core.nfc` | HandoverMessages, BleCarrier, NfcHandoverResult, NfcHandoverResults, ApduChannel |

`HandoverMessages` · `BleCarrier` · `ApduChannel` 은 앱이 쓰는 멤버만 문서화했다. 그 밖의 공개 멤버는 NFC
handover 내부용이며 이 API 에 속하지 않는다.

> 여기의 `BleTransferMode` 는 `org.omnione.did.proximity.sdk.core.engagement.BleTransferMode` 다. 홀더 앱과
> 검증앱에는 설정용 `BleTransferMode` 가 따로 있으므로 import 를 확인한다.

<br>

# Engagement 와 전송

## 1. BleMode

### Description
`홀더 기준으로 이름 붙인 mdoc BLE 역할.`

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
| PERIPHERAL_SERVER | 홀더가 GATT 서버로 광고하고, 리더가 스캔해 연결 |
| CENTRAL_CLIENT    | 리더가 GATT 서버로 광고하고, 홀더가 스캔해 연결 |

<br>

## 2. BleTransferMode

### Description
`홀더가 광고하는 BLE 역할 집합.`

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
| BOTH              | 두 역할 모두 광고 |
| CENTRAL_CLIENT    | mdoc central client 만 |
| PERIPHERAL_SERVER | mdoc peripheral server 만 |

### Method

| Name  | Returns          | Description |
|-------|------------------|-------------|
| modes | Set&lt;BleMode&gt; | 이 집합의 역할 사본 |
| of    | BleTransferMode  | `mode` 하나만 담은 값 |

### Usage

```java
BleTransferMode mode = override != null ? BleTransferMode.of(override) : BleTransferMode.BOTH;
```

<br>

## 3. TransportMode

### Description
`데이터 전송 수단.`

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
| BLE_CENTRAL_CLIENT    | BLE, mdoc central client 모드 |
| BLE_PERIPHERAL_SERVER | BLE, mdoc peripheral server 모드 |
| WIFI_AWARE            | Wi-Fi Aware |
| NFC                   | NFC 데이터 전송 (NFC handover 이후에만) |

### Method

| Name | Returns       | Description |
|------|---------------|-------------|
| of   | TransportMode | `mode` 에 해당하는 BLE 전송 |
| ble  | BleMode       | BLE 역할. `WIFI_AWARE` · `NFC` 는 `null` |

### Usage

```java
if (handover.selected() == TransportMode.NFC) {
    startNfcTransfer(handover);
}
```

<br>

## 4. TransportPreference

### Description
`리더가 받아들이는 전송 목록. 앞쪽일수록 우선한다.`

불변이다. 중복은 제거한다. 빈 목록은 `ProximityException` 을 던진다.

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
| of      | TransportPreference       | 주어진 순서의 preference |
| from    | TransportPreference       | `preference` 순서의 BLE 전송 두 개 |
| order   | List&lt;TransportMode&gt; | 수정 불가 순서 |
| without | TransportPreference       | `mode` 를 뺀 사본. 남는 것이 없으면 `ProximityException` |

### Usage

```java
DeviceEngagement.parse(EngagementCodec.decode(engagement), TransportPreference.of(modes));
```

<br>

## 5. ModePreference

### Description
`BLE 전용 우선순위.`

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
| PERIPHERAL_SERVER_FIRST | peripheral server, 다음 central client |
| CENTRAL_CLIENT_FIRST    | central client, 다음 peripheral server. `ReaderSession.create(Context)` 기본값 |

### Method

| Name       | Returns                   | Description |
|------------|---------------------------|-------------|
| transports | List&lt;TransportMode&gt; | 이 순서를 BLE 전송으로 변환 |
| preferred  | BleMode                   | 이 순서에서 `available` 에 있는 첫 모드. 없으면 `ProximityException` |

### Usage

```java
BleMode mode = settingsRepository.getBleMode().holderModePreference()
        .preferred(selected.carrier.modes());
```

<br>

## 6. DeviceEngagement

### Description
`ISO/IEC 18013-5 DeviceEngagement 구조.`

검증앱은 세션을 시작하기 전에 스캔한 QR 을 `parse` 로 검사한다. `parse` 는 preference 에서 가장 앞선
전송 방법 하나만 남긴다. engagement 가 그중 하나도 제공하지 않으면 `UnsupportedTransportException` 을, 그
밖의 잘못된 입력에는 `ProximityException` 을 던진다.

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
| parse               | DeviceEngagement | QR engagement 파싱. 기본 preference `CENTRAL_CLIENT_FIRST` |
| parseNfc            | DeviceEngagement | NFC engagement 파싱 (전송 방법 없음) |
| forQr / forNfc      | DeviceEngagement | engagement 생성. `HolderSession` 이 사용 |
| hasRetrievalMethods | boolean          | 전송 방법이 있으면 `true` |
| retrievalMethods    | List&lt;DeviceRetrievalMethod&gt; | 모든 전송 방법 |
| retrievalMethod     | DeviceRetrievalMethod | 유일한 전송 방법. 정확히 하나가 아니면 예외 |
| serviceUuid         | UUID             | 전송 방법의 BLE 서비스 UUID |
| eDeviceKey          | ECPublicKey      | 홀더 임시 키 |
| eDeviceKeyBytes     | byte[]           | 임시 키의 태그된 COSE_Key 바이트 |
| mode                | BleMode          | 전송 방법의 BLE 역할 |
| encode              | byte[]           | CBOR 인코딩 |

`DeviceRetrievalMethod` 는 SDK 내부 타입이라 문서화하지 않는다.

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
`DeviceEngagement 바이트와 mdoc: QR 문자열을 상호 변환한다.`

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
| encode | String  | `"mdoc:"` + 패딩 없는 base64url |
| decode | byte[]  | `encode` 의 역. scheme 이 `mdoc:` 이 아니거나 base64url 이 아니면 `ProximityException` |

### Usage

```java
byte[] engagementBytes = EngagementCodec.decode(qr);
```

<br>

# 메시지와 검증 결과

## 8. Document

### Description
`DeviceResponse 의 문서 하나.`

SDK 가 생성한다. Map 은 수정 불가, byte 배열은 사본이다.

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
| docType      | String                                     | 문서 타입 | M | |
| nameSpaces   | Map&lt;String, Map&lt;String, Object&gt;&gt; | namespace → element → 값 | M | |
| issuerAuth   | byte[]                                     | `IssuerAuth` COSE_Sign1 | M | [IssuerAuthVerifier](MdocTrust_ko.md) 의 입력 |
| deviceSigned | byte[]                                     | `DeviceSigned` CBOR | O | |
| hasX5Chain   | boolean                                    | `IssuerAuth` 에 `x5chain` 헤더가 있음 | M | |
| validFrom    | String                                     | MSO `validityInfo.validFrom` | O | 받은 tdate 문자열 그대로, epoch 정수는 ISO-8601 로 변환 |
| validUntil   | String                                     | MSO `validityInfo.validUntil` | O | 받은 tdate 문자열 그대로, epoch 정수는 ISO-8601 로 변환 |

### Method

| Name       | Returns                     | Description |
|------------|-----------------------------|-------------|
| flatClaims | Map&lt;String, Object&gt;   | 모든 namespace 의 element 를 한 맵으로. 같은 이름이면 뒤 namespace 가 덮어쓴다 |

### Usage

```java
Document document = response.documents.get(i);
Map<String, Object> claims = document.flatClaims();
```

<br>

## 9. ItemsRequest

### Description
`리더가 한 docType 에 대해 요청하는 element.`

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
| of                | ItemsRequest | 리더 인증 없는 요청. Map 은 복사한다 |
| docType           | String  | 문서 타입 |
| requestedElements | Map&lt;String, Map&lt;String, Boolean&gt;&gt; | namespace → element → intentToRetain, 수정 불가 |
| readerAuth        | byte[]  | `of` 로 만든 요청은 항상 `null` |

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
`문서 하나의 DeviceAuth 검사 결과.`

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
| outcome | Outcome | `VERIFIED`, `INVALID`(검사 실패), `ABSENT`(`DeviceAuth` 없음) | M | |
| method  | Method  | `SIGNATURE`(deviceSignature), `MAC`(deviceMac), `NONE` | M | |
| detail  | String  | 실패 사유 | O | 검증 성공 시 `null` |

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
`문서 하나의 MSO value digest · 유효기간 검사 결과.`

digest 검사는 반환된 각 `IssuerSignedItem` 의 digest 를 MSO `digestAlgorithm`(`SHA-256`, `SHA-384`,
`SHA-512`)으로 다시 계산해 `valueDigests` 와 비교한다. 유효기간 검사는 현재 시각을
`validityInfo.validFrom` · `validUntil` 과 비교한다. 발급자 서명은 여기서 검사하지 않는다.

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
| outcome | Outcome | `PASSED`, `DIGEST_FAILED`, `VALIDITY_FAILED` | M | |
| detail  | String  | 실패 사유 | O | 통과 시 `null` |

### Method

| Name   | Returns              | Description |
|--------|----------------------|-------------|
| passed | boolean              | `outcome == PASSED` |
| verify | List&lt;MsoCheck&gt; | `DeviceResponse` 에 검사를 수행한다. `ReaderSession` 이 이미 수행해 `ProximityResponse.msoChecks` 에 담는다 |

### Usage

```java
MsoCheck check = response.msoChecks.get(i);
boolean ok = check.passed();
```

<br>

# NFC Handover

## 12. HandoverMessages

### Description
`NFC Forum handover 메시지 코덱. parseHandoverSelect 와 Selected 만 문서화한다.`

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
| parseHandoverSelect | Selected | Handover Select NDEF 메시지 파싱. BLE · NFC carrier 가 모두 없으면 `UnsupportedTransportException`, Handover Select 또는 DeviceEngagement 레코드가 없으면 `ProximityException` |

### Property (Selected)

| Name             | Type       | Description | **M/O** | **Note** |
|------------------|------------|-------------|---------|----------|
| carrier          | BleCarrier | 첫 BLE alternative carrier | O | [BleCarrier](#13-blecarrier) |
| nfcCarrier       | NfcCarrier | NFC alternative carrier | O | SDK 내부 타입 |
| deviceEngagement | byte[]     | DeviceEngagement 레코드 페이로드 | M | |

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
`handover 의 BLE alternative carrier. 검증앱이 읽는 멤버만 문서화한다.`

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
| serviceUuid | UUID             | BLE 서비스 UUID 또는 `null` |
| modes       | Set&lt;BleMode&gt; | carrier 가 제공하는 BLE 역할 |
| psm         | Integer          | L2CAP PSM 또는 `null` |

### Usage

```java
UUID serviceUuid = selected.carrier.serviceUuid();
BleMode mode = preference.preferred(selected.carrier.modes());
Integer psm = mode == BleMode.PERIPHERAL_SERVER ? selected.carrier.psm() : null;
```

<br>

## 14. NfcHandoverResult

### Description
`NFC handover 결과: engagement, 선택된 전송, handover 메시지.`

`NfcEngagementReader.Listener.onHandover` 가 반환하고 `ReaderSession.start` 에 넘긴다. `selected()` 가
`NFC` 이면 `channel()` 은 열린 태그 링크다. 결과를 쓰지 않으면
[NfcHandoverResults.closeQuietly](#15-nfchandoverresults) 로 닫는다.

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
| deviceEngagement  | byte[]        | NFC DeviceEngagement 바이트 |
| eDeviceKey        | ECPublicKey   | 홀더 임시 키 |
| eDeviceKeyBytes   | byte[]        | 태그된 COSE_Key 바이트 |
| selected          | TransportMode | handover 가 고른 전송 |
| mode              | BleMode       | BLE 역할. BLE 가 아니면 `null` |
| serviceUuid       | UUID          | BLE 서비스 UUID. BLE 가 아니면 `null` |
| nfcOptions        | NfcOptions    | NFC 데이터 전송 한도. NFC 가 아니면 `null`. SDK 내부 타입 |
| channel           | ApduChannel   | 열린 태그 링크. NFC 가 아니면 `null`. [ApduChannel](#16-apduchannel) |
| handoverSelect    | byte[]        | Handover Select 메시지 |
| psm               | Integer       | L2CAP PSM 또는 `null` |
| handoverRequest   | byte[]        | Handover Request 메시지. static handover 면 `null` |
| negotiated        | boolean       | negotiated handover 면 `true` |
| sessionTranscript | byte[]        | 주어진 리더 키에 대한 NFC 세션 transcript. `ReaderSession` 이 사용 |

### Usage

```java
Log.i(TAG, "handoverSelect=" + hex(result.handoverSelect()));
```

<br>

## 15. NfcHandoverResults

### Description
`NfcHandoverResult 생성과 정리.`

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
| of           | NfcHandoverResult | BLE handover 결과. `psm` 을 `PERIPHERAL_SERVER` 외 모드와 함께 주거나 engagement 에 전송 방법이 있으면 `ProximityException` |
| nfc          | NfcHandoverResult | NFC 데이터 전송 결과 |
| closeQuietly | void              | `result.channel()` 이 있으면 닫는다. `null` 허용. 닫기 오류는 로그만 남기고 무시 |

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
`NFC 데이터 전송을 위해 열어 둔 태그 링크. 검증앱이 쓰는 멤버만 문서화한다.`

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
| isLinkOpen | boolean | 태그 링크가 열려 있으면 `true` |
| close      | void    | 링크를 닫는다. `NfcHandoverResults.closeQuietly` 를 권장 |

### Usage

```java
boolean open = handover.channel() != null && handover.channel().isLinkOpen();
```

<br>
