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
- Writer: 김은정
- Date: 2026-11-16
- Version: v1.0.0

| Version | Date       | History   |
| ------- | ---------- | --------- |
| v1.0.0  | 2026-11-16 | 초기 작성 |

<div style="page-break-after: always;"></div>

# 목차
- [개요](#개요)
- [APIs](#api-목록)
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
- [사용 흐름](#사용-흐름)
    - [1. QR 검증 흐름](#1-qr-검증-흐름)
    - [2. NFC 탭 흐름](#2-nfc-탭-흐름)


# 개요

이 문서의 API 는 **검증앱**(mdoc 리더)이 ISO/IEC 18013-5 에 따라 근접 거리의 홀더에게 mdoc 을 요청하고
받을 때 사용한다.

| 항목     | 값 |
| -------- | -- |
| Package  | `org.omnione.did.proximity.sdk.reader`, `org.omnione.did.proximity.sdk.reader.nfc`, `org.omnione.did.proximity.sdk.core.transport.wifiaware` |
| Import   | `implementation files('libs/proximity-reader-1.0.0.aar')` (fused aar 에 `proximity-core` 포함) |
| Min SDK  | 26 (Wi-Fi Aware 는 [MIN_SDK](#63-wifiawaresupportmin_sdk) 이상) |
| 공통 타입 | [DataModel](DataModel_ko.md), 발급자 서명 확인은 [MdocTrust](MdocTrust_ko.md), 오류는 [MdocProximityError](MdocProximityError.md) |

SDK 는 [ItemsRequest](DataModel_ko.md#9-itemsrequest) 로 `DeviceRequest` 를 만들고, 암호화 세션을
수행하고, `DeviceResponse` 를 복호화·파싱하고, `DeviceAuth` 와 MSO digest · 유효기간을 검사한다. 발급자를
신뢰할지는 **결정하지 않는다** — 앱이 [IssuerAuthVerifier](MdocTrust_ko.md) 로 판단한다.

아래 모든 API 에 적용되는 규칙:

- **세션 1개 = 거래 1건.** `start` 는 한 번만 호출할 수 있다. 두 번째 호출은
  `ProximityException("the session is already started")` 를 던진다. 재시도는 새 세션으로 한다.
- SDK 는 `ReaderSession.Listener` 메서드가 호출되는 스레드를 정하지 않는다. UI 를 다루기 전에 메인
  스레드로 넘긴다. `NfcEngagementReader.Listener` 는 메인 스레드에서 호출된다.

<br>

# API 목록

## 1. ReaderSession

### Description
`검증앱의 진입점. 인스턴스 하나가 근접 조회 한 건을 수행한다.`

### Declaration

```java
public final class ReaderSession
```

<br>

## 1.1. create

### Description
`새 임시 리더 키로 세션을 만든다.`

`Context` 오버로드는 홀더의 engagement 에서 `preference` 순서로 전송을 고른다.
[WifiAwareSupport.MIN_SDK](#63-wifiawaresupportmin_sdk) 미만 API 에서는 다른 모드가 함께 있는 preference 에서
`WIFI_AWARE` 를 뺀다. L2CAP 은 `options.l2cap()` 이 `true` 이고 기기가 지원할 때만 쓴다.

`Transport` 오버로드는 전송 하나를 주입한다. `Transport` · `Deadline` 은 SDK 내부 타입이며, 앱은
`Context` 오버로드를 쓴다.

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

| Name       | Type                | Description       | **M/O** | **Note** |
|------------|---------------------|-------------------|---------|----------|
| context    | Context             | Android context   | M       | application context 를 보관 |
| preference | ModePreference / TransportPreference | 전송 우선순위 | O | 기본값 `CENTRAL_CLIENT_FIRST`. [ModePreference](DataModel_ko.md#5-modepreference), [TransportPreference](DataModel_ko.md#4-transportpreference) |
| options    | ReaderOptions       | 리더 옵션         | O       | 기본값 `ReaderOptions.defaults()`. [ReaderOptions](#3-readeroptions) |

### Returns

| Type          | Description             | **M/O** | **Note** |
|---------------|-------------------------|---------|----------|
| ReaderSession | 시작 전 상태의 새 세션  | M       |          |

### Usage

```java
session = ReaderSession.create(context, preference,
        ReaderOptions.defaults().withL2cap(l2cap));
```

<br>

## 1.2. start

### Description
`QR engagement 또는 NFC handover 로 조회를 시작한다.`

- **QR** — `engagementQr` 는 홀더가 보여 주는 `mdoc:` 문자열이다. QR engagement 에서는 preference 에서
  `NFC` 를 뺀다. preference 가 `NFC` 하나뿐이면 `UnsupportedTransportException` 으로 실패한다.
- **NFC** — `handover` 는 [NfcEngagementReader](#4-nfcengagementreader) 가 준 값이다. handover 가 `NFC` 를
  선택했으면 탭한 태그의 채널로 데이터를 주고받는다. BLE 를 선택했으면 handover 의 BLE 모드와 서비스
  UUID 를 쓴다.

홀더가 연결하면 암호화한 `DeviceRequest` 를 담은 `SessionEstablishment` 를 보낸다. 타이머: 홀더 연결까지
[CONNECT_TIMEOUT_MS](#15-constants), 응답 도착까지 [RESPONSE_TIMEOUT_MS](#15-constants).

### Declaration

```java
public void start(String engagementQr, ItemsRequest request, Listener listener);
public void start(NfcHandoverResult handover, ItemsRequest request, Listener listener);
```

### Parameters

| Name         | Type                   | Description              | **M/O** | **Note** |
|--------------|------------------------|--------------------------|---------|----------|
| engagementQr | String                 | 홀더의 `mdoc:` QR 문자열 | M       | QR 오버로드 |
| handover     | NfcHandoverResult      | NFC 탭 결과              | M       | NFC 오버로드. [NfcHandoverResult](DataModel_ko.md#14-nfchandoverresult) |
| request      | ItemsRequest           | 요청할 항목              | M       | [ItemsRequest](DataModel_ko.md#9-itemsrequest) |
| listener     | ReaderSession.Listener | 세션 콜백                | M       | [ReaderSession.Listener](#2-readersessionlistener) |

### Returns

N/A

### Throws

| Type               | Condition |
|--------------------|-----------|
| ProximityException | 이 세션에서 `start` 가 이미 호출됨 |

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
`세션을 종료하고 홀더에게 알린다.`

시작되었고 아직 끝나지 않은 세션이면 status 20(세션 종료)의 `SessionData` 를 보내고,
[TERMINATION_GRACE_MS](#15-constants) 뒤에(전송에 실패하면 즉시) 전송을 멈추고, `onTerminated` 를 한 번
호출한다. 이미 끝난 세션이면 자원만 정리하고 리스너 메서드를 호출하지 않는다. 시작하지 않은 세션이면
리스너 메서드를 호출하지 않으며, 이후 그 세션은 시작할 수 없다.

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
`세션을 조용히 종료한다.`

종료 메시지를 보내지 않고 전송을 멈추고 세션 키를 지운다. 이 메서드 자체는 리스너 메서드를 호출하지 않지만,
다른 스레드에서 이미 실행 중인 콜백은 끝까지 실행될 수 있다.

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
`세션 타임아웃.`

### Declaration

```java
public static final long CONNECT_TIMEOUT_MS = 30_000L;
public static final long RESPONSE_TIMEOUT_MS = 120_000L;
public static final long TERMINATION_GRACE_MS = 250L;
```

### Property

| Name                 | Type | Description | **M/O** | **Note** |
|----------------------|------|-------------|---------|----------|
| CONNECT_TIMEOUT_MS   | long | `start` 부터 홀더 연결까지 | M | 30초. 만료 → `Reason.ENGAGEMENT_TIMEOUT` |
| RESPONSE_TIMEOUT_MS  | long | 요청 전송부터 응답까지 | M | 120초. 만료 → `Reason.RESPONSE_TIMEOUT` |
| TERMINATION_GRACE_MS | long | 종료 메시지 전송 후 전송을 멈추기까지의 지연 | M | 250ms |

<br>

## 2. ReaderSession.Listener

### Description
`리더 세션 콜백.`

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
`홀더가 연결했다. 곧 요청을 보낸다.`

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
`DeviceResponse 가 도착해 검사를 마쳤다.`

`DeviceAuth` 와 MSO 검사는 이미 수행되었고 결과가 응답에 들어 있다. 발급자 서명은 여기서 검사하지
않는다 — [MdocTrust](MdocTrust_ko.md) 참고. 이 호출 뒤 SDK 가 전송을 닫고 `onTerminated` 를 호출한다.

### Declaration

```java
void onResponse(ProximityResponse response);
```

### Parameters

| Name     | Type              | Description     | **M/O** | **Note** |
|----------|-------------------|-----------------|---------|----------|
| response | ProximityResponse | 파싱된 응답     | M       | [ProximityResponse](#1-proximityresponse) |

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
`세션이 실패했다.`

전송 오류, 타임아웃, 복호화·파싱 실패, preference 안의 전송을 하나도 제공하지 않는 engagement
(`UnsupportedTransportException`)에서 호출된다. 홀더가 20 이외의 status 로 세션을 끝내면 `onError` 뒤에
`onTerminated` 가 호출된다. [MdocProximityError](MdocProximityError.md) 참고.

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
    uiState.postValue(TransferStatusUiState.fromError(rows, error));
}
```

<br>

## 2.4. onTerminated

### Description
`세션이 종료되었다.`

`onResponse` 뒤, 홀더가 종료 메시지를 보냈거나 연결을 끊었을 때, `terminate()` 가
시작된 세션을 끝냈을 때 호출된다.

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
`불변 리더 옵션.`

### Declaration

```java
public final class ReaderOptions
```

<br>

## 3.1. defaults

### Description
`기본 옵션(L2CAP 끔)을 반환한다.`

### Declaration

```java
public static ReaderOptions defaults();
```

### Parameters

N/A

### Returns

| Type          | Description | **M/O** | **Note** |
|---------------|-------------|---------|----------|
| ReaderOptions | 기본 옵션   | M       |          |

### Usage

```java
ReaderOptions options = ReaderOptions.defaults();
```

<br>

## 3.2. withL2cap

### Description
`BLE L2CAP 사용 여부만 바꾼 사본을 반환한다.`

### Declaration

```java
public ReaderOptions withL2cap(boolean enabled);
```

### Parameters

| Name    | Type    | Description     | **M/O** | **Note** |
|---------|---------|-----------------|---------|----------|
| enabled | boolean | L2CAP 사용 여부 | M       | 기기가 지원하지 않으면 GATT 로 대체 |

### Returns

| Type          | Description | **M/O** | **Note** |
|---------------|-------------|---------|----------|
| ReaderOptions | 새 옵션     | M       |          |

### Usage

```java
ReaderOptions.defaults().withL2cap(l2cap);
```

<br>

## 3.3. l2cap

### Description
`L2CAP 을 요청했는지 반환한다.`

### Declaration

```java
public boolean l2cap();
```

### Parameters

N/A

### Returns

| Type    | Description          | **M/O** | **Note** |
|---------|----------------------|---------|----------|
| boolean | L2CAP 사용 시 `true` | M       |          |

### Usage

```java
boolean l2cap = options.l2cap();
```

<br>

## 4. NfcEngagementReader

### Description
`reader mode 로 홀더의 NFC handover 를 읽는다.`

ISO-DEP 로 static 또는 negotiated handover 를 수행하고 [NfcHandoverResult](DataModel_ko.md#14-nfchandoverresult)
를 반환한다. handover 가 NFC 데이터 전송을 선택했으면 `ReaderSession.start` 에 쓰도록 태그 링크를 열어 둔다.

### Declaration

```java
public final class NfcEngagementReader implements AutoCloseable
```

<br>

## 4.1. create

### Description
`액티비티에 묶인 리더를 만든다.`

`preference` 는 negotiated handover request 에 제시하는 순서다.

### Declaration

```java
public static NfcEngagementReader create(Activity activity, ModePreference preference);
public static NfcEngagementReader create(Activity activity, TransportPreference preference);
```

### Parameters

| Name       | Type                | Description            | **M/O** | **Note** |
|------------|---------------------|------------------------|---------|----------|
| activity   | Activity            | 포그라운드 액티비티    | M       |          |
| preference | ModePreference / TransportPreference | 전송 우선순위 | M | [TransportPreference](DataModel_ko.md#4-transportpreference) |

### Returns

| Type                | Description | **M/O** | **Note** |
|---------------------|-------------|---------|----------|
| NfcEngagementReader | 새 리더     | M       |          |

### Throws

| Type               | Condition |
|--------------------|-----------|
| ProximityException | 기기에 NFC 어댑터가 없음 |

### Usage

```java
reader = NfcEngagementReader.create(this,
        settingsRepository.getTransportPreference(this, true));
```

<br>

## 4.2. isSupported

### Description
`기기에 NFC 어댑터가 있는지 반환한다.`

### Declaration

```java
public static boolean isSupported(Context context);
```

### Parameters

| Name    | Type    | Description     | **M/O** | **Note** |
|---------|---------|-----------------|---------|----------|
| context | Context | Android context | M       |          |

### Returns

| Type    | Description              | **M/O** | **Note** |
|---------|--------------------------|---------|----------|
| boolean | NFC 하드웨어가 있으면 `true` | M   |          |

### Usage

```java
if (!NfcEngagementReader.isSupported(this) || !NfcEngagementReader.isEnabled(this)) {
    viewModel.reportUnavailable(R.string.nfc_unavailable_message);
}
```

<br>

## 4.3. isEnabled

### Description
`NFC 가 있고 켜져 있는지 반환한다.`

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
| boolean | NFC 가 켜져 있으면 `true` | M  |          |

### Usage

[isSupported](#42-issupported) 참고.

<br>

## 4.4. start

### Description
`reader mode 를 켜고 탭을 기다린다.`

`start` 한 번에 handover 하나를 전달한다. 탭이 실패하면(ISO-DEP 아님, 링크 끊김, handover 오류) `onError`
를 호출하고 다음 탭을 계속 기다린다. 콜백은 메인 스레드에서 호출된다.

### Declaration

```java
public void start(Listener listener);
```

### Parameters

| Name     | Type                         | Description | **M/O** | **Note** |
|----------|------------------------------|-------------|---------|----------|
| listener | NfcEngagementReader.Listener | 콜백        | M       | [NfcEngagementReader.Listener](#47-nfcengagementreaderlistener) |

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
`reader mode 를 끄고 리스너를 해제한다.`

`stop` 이후 끝난 handover 는 전달하지 않고 닫는다.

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
`stop() 과 같다. try-with-resources 에 쓸 수 있다.`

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
`NfcEngagementReader 콜백. 메인 스레드에서 호출된다.`

| Method     | 호출 시점 |
|------------|-----------|
| onHandover | handover 완료. 결과를 `ReaderSession.start` 에 넘기거나 `NfcHandoverResults.closeQuietly` 로 닫는다 |
| onError    | 탭 실패. 리더는 계속 기다린다 |

### Declaration

```java
public interface Listener {
    void onHandover(NfcHandoverResult result);
    void onError(ProximityException error);
}
```

### Parameters

| Name   | Type               | Description     | **M/O** | **Note** |
|--------|--------------------|-----------------|---------|----------|
| result | NfcHandoverResult  | handover 결과   | M       | [NfcHandoverResult](DataModel_ko.md#14-nfchandoverresult) |
| error  | ProximityException | 실패 원인       | M       |          |

### Returns

N/A

### Usage

[start](#44-start) 참고.

<br>

## 5. NfcTagDispatchGuard

### Description
`화면이 떠 있는 동안 NFC 태그가 다른 앱을 실행하지 않도록 막는다.`

모든 태그를 무시하는 콜백으로 reader mode 를 켠다. 탭 이후 화면(전송 상태, 결과)에서 두 번째 탭이 플랫폼
태그 디스패치로 넘어가지 않게 할 때 쓴다.

### Declaration

```java
public final class NfcTagDispatchGuard
```

<br>

## 5.1. create

### Description
`액티비티용 가드를 만든다.`

NFC 가 없는 기기에서는 아무 일도 하지 않는다.

### Declaration

```java
public static NfcTagDispatchGuard create(Activity activity);
```

### Parameters

| Name     | Type     | Description | **M/O** | **Note** |
|----------|----------|-------------|---------|----------|
| activity | Activity | 액티비티    | M       |          |

### Returns

| Type                | Description | **M/O** | **Note** |
|---------------------|-------------|---------|----------|
| NfcTagDispatchGuard | 새 가드     | M       |          |

### Usage

```java
tagDispatchGuard = NfcTagDispatchGuard.create(this);
```

<br>

## 5.2. engage

### Description
`태그 디스패치 차단을 시작한다. onResume 에서 호출한다.`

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
`태그 디스패치 차단을 해제한다. onPause 에서 호출한다.`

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
`Wi-Fi Aware 지원 확인. 홀더 앱과 검증앱이 함께 쓴다.`

`WifiAwareSupport` 는 `org.omnione.did.proximity.sdk.core.transport.wifiaware` 패키지에 있으며 holder ·
reader aar 양쪽에 들어 있다.

### Declaration

```java
public final class WifiAwareSupport
```

<br>

## 6.1. WifiAwareSupport.isAvailable

### Description
`mdoc 전송에 Wi-Fi Aware 를 쓸 수 있는지 반환한다.`

API 레벨이 [MIN_SDK](#63-wifiawaresupportmin_sdk) 이상이고, 기기에 `FEATURE_WIFI_AWARE` 가 있고, 현재 Wi-Fi
Aware 를 쓸 수 있고, (API 30 부터) cipher suite `NCS-SK-128` 을 지원할 때만 `true`.

### Declaration

```java
public static boolean isAvailable(Context context);
```

### Parameters

| Name    | Type    | Description     | **M/O** | **Note** |
|---------|---------|-----------------|---------|----------|
| context | Context | Android context | M       |          |

### Returns

| Type    | Description                   | **M/O** | **Note** |
|---------|-------------------------------|---------|----------|
| boolean | Wi-Fi Aware 사용 가능 시 `true` | M     |          |

### Usage

```java
public static boolean isSupported(@NonNull Context context) {
    return WifiAwareSupport.isAvailable(context);
}
```

<br>

## 6.2. WifiAwareSupport.supportedBands

### Description
`Wi-Fi Aware 전송 옵션에 광고할 대역 비트맵을 반환한다.`

1바이트: `0x04`(2.4 GHz)는 항상, 기기가 5 GHz 를 지원하면 `0x10`(5 GHz)을 더한다.

### Declaration

```java
public static byte[] supportedBands(Context context);
```

### Parameters

| Name    | Type    | Description     | **M/O** | **Note** |
|---------|---------|-----------------|---------|----------|
| context | Context | Android context | M       |          |

### Returns

| Type   | Description       | **M/O** | **Note** |
|--------|-------------------|---------|----------|
| byte[] | 1바이트 대역 집합 | M       |          |

### Usage

```java
byte[] bands = WifiAwareSupport.supportedBands(context);
```

<br>

## 6.3. WifiAwareSupport.MIN_SDK

### Description
`Wi-Fi Aware 전송의 최소 API 레벨: Build.VERSION_CODES.Q (29).`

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
`onResponse 로 전달되는 홀더의 응답.`

SDK 가 생성하며 앱은 읽기만 한다. 리스트는 수정 불가이며 문서 순서를 따른다: `deviceAuth.get(i)` 와
`msoChecks.get(i)` 는 `documents.get(i)` 에 대응한다.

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
| documents         | List&lt;Document&gt;         | 반환된 문서 | M | [Document](DataModel_ko.md#8-document) |
| documentStatus    | int                    | `DeviceResponse.status` | M | 0 = OK |
| deviceResponse    | byte[]                 | 복호화된 `DeviceResponse` CBOR | M | |
| sessionTranscript | byte[]                 | 사용된 세션 transcript | M | |
| deviceAuth        | List&lt;DeviceAuthResult&gt; | 문서별 `DeviceAuth` 결과 | M | [DeviceAuthResult](DataModel_ko.md#10-deviceauthresult). 검사를 못 했으면 빈 리스트 |
| msoChecks         | List&lt;MsoCheck&gt;         | 문서별 MSO digest · 유효기간 결과 | M | [MsoCheck](DataModel_ko.md#11-msocheck). MSO 를 디코딩하지 못한 문서는 `DIGEST_FAILED`. 여기서는 MSO 서명을 검사하지 않는다 |

### Method

| Name               | Returns | Description |
|--------------------|---------|-------------|
| deviceAuthVerified | boolean | 문서마다 `DeviceAuthResult` 가 하나씩 있고 모두 `VERIFIED` 이면 `true`. `documents` 가 비어 있어도 `true` 이므로 `documents` 를 먼저 확인한다 |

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

# 사용 흐름

## 1. QR 검증 흐름

1. 요청을 만든다: `ItemsRequest.of(docType, nameSpaces)`.
2. `ReaderSession.create(context, preference, ReaderOptions.defaults().withL2cap(l2cap))`.
3. 홀더의 QR 을 스캔해 `start(engagementQr, request, listener)` 를 호출한다.
4. `onMdocConnected` → `onResponse` → `onTerminated`.
5. 각 `Document` 의 `deviceAuth` · `msoChecks` 를 확인하고, 발급자 서명은
   [IssuerAuthVerifier](MdocTrust_ko.md) 로 확인한다.

## 2. NFC 탭 흐름

1. `NfcEngagementReader.isSupported` · `isEnabled` 를 확인한다.
2. `NfcEngagementReader.create(activity, preference)` 후 `start(listener)`. `onPause` 에서 `stop()`,
   `onDestroy` 에서 `close()`.
3. `onHandover` 에서 `NfcHandoverResult` 를 `ReaderSession.start(handover, request, listener)` 에 넘긴다.
   쓰지 않을 결과는 `NfcHandoverResults.closeQuietly(result)` 로 닫아 열린 NFC 링크를 해제한다.
4. 이후 화면에서는 `onResume` 에 `NfcTagDispatchGuard.engage()`, `onPause` 에 `release()`.

<br>
