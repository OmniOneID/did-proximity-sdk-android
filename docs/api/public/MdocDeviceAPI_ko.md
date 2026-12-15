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
- Writer: 김은정
- Date: 2026-11-16
- Version: v3.0.0

| Version | Date       | History   |
| ------- | ---------- | --------- |
| v3.0.0  | 2026-11-16 | 초기 작성 |

<div style="page-break-after: always;"></div>

# 목차
- [개요](#개요)
- [APIs](#api-목록)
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


# 개요

이 문서의 API 는 **홀더 앱**(mdoc 앱)이 ISO/IEC 18013-5 에 따라 근접 거리의 리더에게 mdoc 을 제시할 때
사용한다.

| 항목     | 값 |
| -------- | -- |
| Package  | `org.omnione.did.proximity.sdk.holder`, `org.omnione.did.proximity.sdk.holder.nfc` |
| Import   | `implementation files('libs/proximity-holder-3.0.0.aar')` (fused aar 에 `proximity-core` 포함) |
| Min SDK  | 26 |
| 공통 타입 | [DataModel](DataModel_ko.md), 오류는 [MdocProximityError](MdocProximityError.md) |

SDK 는 device engagement 와 암호화 세션을 수행한다. 리더의 `DeviceRequest` 를 복호화·파싱하지만,
문서를 읽거나 저장하지 않고, 동의 화면을 띄우지 않으며, `DeviceResponse` 를 만들거나 서명하지 않는다.
앱은 요청을 지갑 SDK 에 넘기고, 지갑 SDK 가 만든 평문 `DeviceResponse` 를 세션에 돌려준다.

| 방향      | 값                                   | 생성 주체 | 규칙 |
| --------- | ------------------------------------ | --------- | ---- |
| SDK → 앱  | `ProximityRequest.deviceRequest`     | 리더      | 복호화된 `DeviceRequest` CBOR |
| SDK → 앱  | `ProximityRequest.sessionTranscript` | 이 SDK    | 태그된 `SessionTranscriptBytes`. 지갑 SDK 에 **그대로** 넘긴다 |
| 앱 → SDK  | `sendResponse(deviceResponseCbor)`   | 지갑 SDK  | **평문** `DeviceResponse`. SDK 가 암호화해 `SessionData` 로 보낸다 |

아래 모든 API 에 적용되는 규칙:

- **세션 1개 = 거래 1건.** `start` 는 한 번만 호출할 수 있다. 두 번째 호출은
  `ProximityException("the session is already started")` 를 던진다. 재시도는 새 세션으로 한다.
- SDK 는 `Listener` 메서드가 호출되는 스레드를 정하지 않는다. UI 를 다루기 전에 메인 스레드로 넘긴다.
- 화면을 떠날 때: 리더에게 알리려면 `terminate()`, 조용히 무선을 해제하려면 `closeWithoutNotifying()`.
- SDK 매니페스트가 BLE · Wi-Fi Aware · NFC 권한과 HCE 서비스(`MdocHostApduService`)를 선언한다.
  런타임 권한 요청은 앱이 한다.

<br>

# API 목록

## 1. HolderSession

### Description
`홀더 앱의 진입점. 인스턴스 하나가 근접 제시 한 건을 수행한다.`

### Declaration

```java
public final class HolderSession
```

<br>

## 1.1. create

### Description
`세션과 device engagement 를 만든다.`

세션마다 임시 device 키와 BLE 서비스 UUID 하나를 새로 만든다. `create(Context, TransferConfig)` 는
NFC engagement 도 준비해, 리더가 HCE 서비스에 탭하면 이 세션이 응답한다.

- Wi-Fi Aware 는 `config.wifiAware()` 가 `true` 이고 **동시에** `WifiAwareSupport.isAvailable(context)` 가
  `true` 일 때만 광고한다. 아니면 BLE 로만 engagement 한다.
- [isNfcEngagementAvailable](#12-isnfcengagementavailable) 이 `true` 이면 NFC 데이터 전송을 추가한다.
- 기기가 지원하면 BLE peripheral server 옵션에 L2CAP PSM 을 추가한다.

`create(Transport, Deadline, BleMode)` 오버로드는 전송 하나를 주입한다. `Transport` · `Deadline` 은
SDK 내부 타입이며, 앱은 `Context` 오버로드를 쓴다.

### Declaration

```java
public static HolderSession create(android.content.Context context);
public static HolderSession create(android.content.Context context, BleTransferMode transferMode);
public static HolderSession create(android.content.Context context, TransferConfig config);
public static HolderSession create(Transport transport, Deadline deadline, BleMode mode);
```

### Parameters

| Name         | Type            | Description                       | **M/O** | **Note** |
|--------------|-----------------|-----------------------------------|---------|----------|
| context      | Context         | Android context                   | M       |          |
| transferMode | BleTransferMode | 광고할 BLE 역할                   | O       | 기본값 `BOTH`. [BleTransferMode](DataModel_ko.md#2-bletransfermode) |
| config       | TransferConfig  | BLE 역할과 Wi-Fi Aware 사용 여부  | O       | [TransferConfig](#3-transferconfig) |

### Returns

| Type          | Description             | **M/O** | **Note** |
|---------------|-------------------------|---------|----------|
| HolderSession | 시작 전 상태의 새 세션  | M       |          |

### Usage

```java
boolean wifiAware = WifiAwareSupport.isAvailable(appContext);
HolderSession holder = HolderSession.create(appContext,
        TransferConfig.ble(mode).withWifiAware(wifiAware));
```

<br>

## 1.2. isNfcEngagementAvailable

### Description
`이 기기가 NFC engagement 를 제공할 수 있는지 반환한다.`

NFC 어댑터가 있고, 켜져 있고, `FEATURE_NFC_HOST_CARD_EMULATION` 을 지원하면 `true`.

### Declaration

```java
public static boolean isNfcEngagementAvailable(android.content.Context context);
```

### Parameters

| Name    | Type    | Description     | **M/O** | **Note** |
|---------|---------|-----------------|---------|----------|
| context | Context | Android context | M       |          |

### Returns

| Type    | Description                       | **M/O** | **Note** |
|---------|-----------------------------------|---------|----------|
| boolean | NFC engagement 사용 가능 시 `true` | M       |          |

### Usage

```java
boolean nfc = HolderSession.isNfcEngagementAvailable(this);
```

<br>

## 1.3. deviceEngagementQr

### Description
`device engagement 의 QR 페이로드를 반환한다.`

값은 `"mdoc:"` 뒤에 base64url(패딩 없음) `DeviceEngagement` 를 붙인 것이다. QR 코드로 표시한다.
[EngagementCodec](DataModel_ko.md#7-engagementcodec) 참고.

### Declaration

```java
public String deviceEngagementQr();
```

### Parameters

N/A

### Returns

| Type   | Description              | **M/O** | **Note** |
|--------|--------------------------|---------|----------|
| String | `mdoc:` engagement URI   | M       |          |

### Usage

```java
String qr = holder.deviceEngagementQr();
```

<br>

## 1.4. start

### Description
`광고를 시작하고 리더를 기다린다.`

engagement 의 모든 전송을 동시에 시작하며, 리더가 먼저 연결한 전송이 선택된다. engagement 타이머
([ENGAGEMENT_TIMEOUT_MS](#18-constants))가 여기서 시작된다. 시간 안에 세션이 수립되지 않으면 reason
`ENGAGEMENT_TIMEOUT` 으로 `onError` 가 호출된다.

### Declaration

```java
public void start(Listener listener);
```

### Parameters

| Name     | Type                   | Description   | **M/O** | **Note** |
|----------|------------------------|---------------|---------|----------|
| listener | HolderSession.Listener | 세션 콜백     | M       | [HolderSession.Listener](#2-holdersessionlistener) |

### Returns

N/A

### Throws

| Type               | Condition |
|--------------------|-----------|
| ProximityException | 이 세션에서 `start` 가 이미 호출됨 |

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
`DeviceResponse 를 암호화해 전송한다.`

`onRequest` 이후 [RESPONSE_TIMEOUT_MS](#18-constants) 안에 호출한다. 성공하면 `onResponseSent` 가
호출된다. 세션이 수립되지 않았거나 암호화·전송이 실패하면 예외를 던지지 않고 `onError` 를 호출한다.

### Declaration

```java
public void sendResponse(byte[] deviceResponseCbor);
```

### Parameters

| Name               | Type   | Description                  | **M/O** | **Note** |
|--------------------|--------|------------------------------|---------|----------|
| deviceResponseCbor | byte[] | 평문 `DeviceResponse` CBOR   | M       | 지갑 SDK 가 생성 |

### Returns

N/A

### Usage

```java
s.holder.sendResponse(s.deviceResponse);
```

<br>

## 1.6. terminate

### Description
`세션을 종료하고 리더에게 알린다.`

status 20(세션 종료)의 `SessionData` 를 보내고, 모든 전송을 멈추고, `onTerminated` 를 호출한다. 종료
메시지 전송 실패는 로그만 남기고 무시한다.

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
`세션을 조용히 종료한다.`

종료 메시지를 보내지 않고 `onTerminated` 도 호출하지 않은 채, 모든 전송을 멈추고 세션 키를 지운다.
시작 전에 버리는 세션이나 다른 세션으로 대체된 세션에 쓴다.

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
`세션 타임아웃과 NFC 데이터 전송 한도.`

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
| ENGAGEMENT_TIMEOUT_MS   | long | `start` 부터 세션 수립까지 | M | 90초. 만료 → `Reason.ENGAGEMENT_TIMEOUT` |
| RESPONSE_TIMEOUT_MS     | long | `onRequest` 부터 `sendResponse` 까지 | M | 60초. 만료 시 종료 메시지를 보낸 뒤 `Reason.RESPONSE_TIMEOUT` |
| NFC_MAX_COMMAND_LENGTH  | int  | NFC 데이터 전송에 광고하는 최대 command 길이 | M | |
| NFC_MAX_RESPONSE_LENGTH | int  | NFC 데이터 전송에 광고하는 최대 response 길이 | M | |

<br>

## 2. HolderSession.Listener

### Description
`홀더 세션 콜백.`

`onEngagementDelivered` 는 빈 기본 구현이 있고, 나머지는 반드시 구현한다. `onError` 또는
`onTerminated` 이후 세션은 종료된 상태다.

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
`리더가 전송 중 하나로 연결했다.`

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
`리더가 engagement 를 어떻게 받았는지 알린다.`

세션 수립 직후, `onRequest` 전에 호출된다. `NFC` 는 리더가 탭해 NFC handover 로 세션 transcript 를
만들었다는 뜻이고, `QR` 은 리더가 QR 코드를 스캔했다는 뜻이다.

### Declaration

```java
default void onEngagementDelivered(EngagementMethod method);
```

### Parameters

| Name   | Type             | Description          | **M/O** | **Note** |
|--------|------------------|----------------------|---------|----------|
| method | EngagementMethod | engagement 수단      | M       | [EngagementMethod](#1-engagementmethod) |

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
`리더의 DeviceRequest 가 도착했다.`

응답 타이머([RESPONSE_TIMEOUT_MS](#18-constants))가 이 호출 직전에 시작된다.

### Declaration

```java
void onRequest(ProximityRequest request);
```

### Parameters

| Name    | Type             | Description        | **M/O** | **Note** |
|---------|------------------|--------------------|---------|----------|
| request | ProximityRequest | 복호화된 요청      | M       | [ProximityRequest](#1-proximityrequest) |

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
`DeviceResponse 를 전송 계층에 넘겼다.`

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
`세션이 실패해 종료되었다.`

타임아웃과 다른 실패는 `error.reason()` 으로 구분한다. [MdocProximityError](MdocProximityError.md) 참고.

### Declaration

```java
void onError(ProximityException error);
```

### Parameters

| Name  | Type               | Description | **M/O** | **Note** |
|-------|--------------------|-------------|---------|----------|
| error | ProximityException | 실패 원인   | M       | [ProximityException](MdocProximityError.md#proximityexception) |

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
`세션이 정상 종료되었다.`

리더가 세션 종료(status 20)를 보냈거나, 전송이 끊겼거나, 앱이 `terminate()` 를 호출했을 때 호출된다.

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
`HolderSession.create 에 넘기는 불변 전송 옵션.`

### Declaration

```java
public final class TransferConfig
```

<br>

## 3.1. ble

### Description
`주어진 BLE 역할에 Wi-Fi Aware 를 끈 설정을 만든다.`

### Declaration

```java
public static TransferConfig ble(BleTransferMode bleMode);
```

### Parameters

| Name    | Type            | Description       | **M/O** | **Note** |
|---------|-----------------|-------------------|---------|----------|
| bleMode | BleTransferMode | 광고할 BLE 역할   | M       | [BleTransferMode](DataModel_ko.md#2-bletransfermode) |

### Returns

| Type           | Description | **M/O** | **Note** |
|----------------|-------------|---------|----------|
| TransferConfig | 새 설정     | M       |          |

### Usage

```java
TransferConfig config = TransferConfig.ble(BleTransferMode.BOTH);
```

<br>

## 3.2. withWifiAware

### Description
`Wi-Fi Aware 사용 여부만 바꾼 사본을 반환한다.`

### Declaration

```java
public TransferConfig withWifiAware(boolean enabled);
```

### Parameters

| Name    | Type    | Description            | **M/O** | **Note** |
|---------|---------|------------------------|---------|----------|
| enabled | boolean | Wi-Fi Aware 광고 여부  | M       | 기기가 지원하지 않으면 `create` 에서 무시 |

### Returns

| Type           | Description | **M/O** | **Note** |
|----------------|-------------|---------|----------|
| TransferConfig | 새 설정     | M       |          |

### Usage

```java
TransferConfig.ble(mode).withWifiAware(wifiAware);
```

<br>

## 3.3. bleMode

### Description
`BLE 역할을 반환한다.`

### Declaration

```java
public BleTransferMode bleMode();
```

### Parameters

N/A

### Returns

| Type            | Description | **M/O** | **Note** |
|-----------------|-------------|---------|----------|
| BleTransferMode | BLE 역할    | M       |          |

### Usage

```java
BleTransferMode mode = config.bleMode();
```

<br>

## 3.4. wifiAware

### Description
`Wi-Fi Aware 를 요청했는지 반환한다.`

### Declaration

```java
public boolean wifiAware();
```

### Parameters

N/A

### Returns

| Type    | Description                 | **M/O** | **Note** |
|---------|-----------------------------|---------|----------|
| boolean | Wi-Fi Aware 사용 시 `true`  | M       |          |

### Usage

```java
boolean wifiAware = config.wifiAware();
```

<br>

## 4. NfcEngagementPreference

### Description
`액티비티가 포그라운드인 동안 SDK 의 HCE 서비스를 우선 NFC 서비스로 지정한다.`

지정하지 않으면 기기에 설치된 다른 지갑이 리더의 탭에 응답할 수 있다.

### Declaration

```java
public final class NfcEngagementPreference
```

<br>

## 4.1. prefer

### Description
`HCE 서비스를 포그라운드 우선 서비스로 지정한다.`

`onResume` 에서 호출한다. 쓸 수 있는 NFC 어댑터나 HCE 가 없거나, 플랫폼이 `other` 카테고리의 포그라운드
우선 지정을 허용하지 않거나, 플랫폼이 요청을 거부하면 아무것도 바꾸지 않고 `false` 를 반환한다. 인자
하나짜리 오버로드는 SDK 의 `MdocHostApduService` 를 쓴다.

### Declaration

```java
public static boolean prefer(Activity activity);
public static boolean prefer(Activity activity, ComponentName service);
```

### Parameters

| Name     | Type          | Description             | **M/O** | **Note** |
|----------|---------------|-------------------------|---------|----------|
| activity | Activity      | resume 된 액티비티      | M       |          |
| service  | ComponentName | 우선 지정할 HCE 서비스  | O       | 기본값 `MdocHostApduService` |

### Returns

| Type    | Description              | **M/O** | **Note** |
|---------|--------------------------|---------|----------|
| boolean | 지정에 성공하면 `true`   | M       |          |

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
`포그라운드 우선 서비스 지정을 해제한다.`

`onPause` 에서 호출한다. NFC 데이터 전송 세션이 진행 중이면 전송이 끊기지 않도록 지정을 유지한다.

### Declaration

```java
public static void release(Activity activity);
```

### Parameters

| Name     | Type     | Description            | **M/O** | **Note** |
|----------|----------|------------------------|---------|----------|
| activity | Activity | pause 되는 액티비티    | M       |          |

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
`리더가 device engagement 를 받은 방법.`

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
| QR   | 리더가 `deviceEngagementQr()` 를 스캔함 |
| NFC  | 리더가 탭해 NFC handover 를 읽음 |

<br>

# Value Object

## 1. ProximityRequest

### Description
`onRequest 로 전달되는 리더의 요청.`

SDK 가 생성하며 앱은 필드를 읽기만 한다. byte 배열은 사본이다.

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
| deviceRequest     | byte[]                            | 복호화된 `DeviceRequest` CBOR | M | 지갑 SDK 에 전달 |
| docType           | String                            | **첫 번째** `docRequest` 의 docType | M | 나머지 `docRequests` 는 `deviceRequest` 에만 있다 |
| requestedElements | Map&lt;String, Map&lt;String, Boolean&gt;&gt; | 첫 번째 `docRequest` 의 namespace → element → intentToRetain | M | |
| sessionTranscript | byte[]                            | 태그된 `SessionTranscriptBytes` | M | 지갑 SDK 에 그대로 전달 |
| readerAuth        | byte[]                            | 첫 번째 `docRequest` 의 `ReaderAuth` COSE_Sign1 | O | 리더가 서명하지 않았으면 `null` |

<br>
