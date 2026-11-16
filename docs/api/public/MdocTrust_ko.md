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
    - [1. IssuerAuthVerifier](#1-issuerauthverifier)
        - [1.1. kid](#11-kid)
        - [1.2. msoDocType](#12-msodoctype)
        - [1.3. verify](#13-verify)
- [신뢰 규칙](#신뢰-규칙)
    - [1. SDK 는 신뢰를 결정하지 않는다](#1-sdk-는-신뢰를-결정하지-않는다)
    - [2. kid 는 키를 가리킨다](#2-kid-는-키를-가리킨다)
    - [3. docType 을 확인한다](#3-doctype-을-확인한다)
    - [4. 세션 이후 검증](#4-세션-이후-검증)


# 개요

검증앱은 받은 문서마다 발급자를 확인한다(issuer data authentication, ISO/IEC 18013-5 9.1.2). 검증 키는
응답에 들어 있지 않다. `issuerAuth` 에는 키를 가리키는 `kid` 만 있고, 발급자 공개키는 검증앱이 준비한다.

| 항목     | 값 |
| -------- | -- |
| Class    | `org.omnione.did.proximity.sdk.core.message.IssuerAuthVerifier` |
| Import   | `implementation files('libs/proximity-reader-1.0.0.aar')` |
| 입력     | [ProximityResponse](MdocReaderAPI_ko.md#1-proximityresponse) 의 `Document.issuerAuth` |
| 관련     | MSO digest · 유효기간 검사는 [MsoCheck](DataModel_ko.md#11-msocheck), `DeviceAuth` 는 [DeviceAuthResult](DataModel_ko.md#10-deviceauthresult) |

`IssuerAuthVerifier` 는 정적 함수 모음이다. `ReaderSession` 에 주입하지 않으며 세션이 호출하지도 않는다.

<br>

# API 목록

## 1. IssuerAuthVerifier

### Description
`문서의 IssuerAuth COSE_Sign1 을 읽고 검증한다.`

어떤 함수도 예외를 던지지 않는다. 잘못된 입력에는 `null` 또는 `false` 를 반환한다.

### Declaration

```java
public final class IssuerAuthVerifier
```

<br>

## 1.1. kid

### Description
`issuerAuth 의 키 식별자를 반환한다.`

protected 헤더에서 먼저, 없으면 unprotected 헤더에서 `kid`(label 4)를 읽는다. 텍스트는 그대로, byte
string 은 UTF-8 로 디코딩해 반환한다.

### Declaration

```java
public static String kid(byte[] issuerAuth);
```

### Parameters

| Name       | Type   | Description             | **M/O** | **Note** |
|------------|--------|-------------------------|---------|----------|
| issuerAuth | byte[] | `IssuerAuth` COSE_Sign1 | M       | `Document.issuerAuth` |

### Returns

| Type   | Description | **M/O** | **Note** |
|--------|-------------|---------|----------|
| String | `kid`       | O       | 없거나 잘못된 경우 `null` |

### Usage

```java
String kid = IssuerAuthVerifier.kid(issuerAuth);
```

<br>

## 1.2. msoDocType

### Description
`서명된 MSO 안의 docType 을 반환한다.`

### Declaration

```java
public static String msoDocType(byte[] issuerAuth);
```

### Parameters

| Name       | Type   | Description             | **M/O** | **Note** |
|------------|--------|-------------------------|---------|----------|
| issuerAuth | byte[] | `IssuerAuth` COSE_Sign1 | M       |          |

### Returns

| Type   | Description    | **M/O** | **Note** |
|--------|----------------|---------|----------|
| String | MSO `docType`  | O       | 없거나 잘못된 경우 `null` |

### Usage

```java
String msoDocType = IssuerAuthVerifier.msoDocType(issuerAuth);
```

<br>

## 1.3. verify

### Description
`주어진 공개키로 issuerAuth 서명을 검증한다.`

지원 알고리즘: ES256, ES384, ES512 (protected 헤더 `alg`). 서명만 검사한다. 키의 출처, `kid`, MSO 내용은
검사하지 않는다.

### Declaration

```java
public static boolean verify(byte[] issuerAuth, ECPublicKey key);
```

### Parameters

| Name       | Type        | Description             | **M/O** | **Note** |
|------------|-------------|-------------------------|---------|----------|
| issuerAuth | byte[]      | `IssuerAuth` COSE_Sign1 | M       |          |
| key        | ECPublicKey | 발급자 공개키           | M       | 앱이 `kid` 로 찾은 키 |

### Returns

| Type    | Description            | **M/O** | **Note** |
|---------|------------------------|---------|----------|
| boolean | 서명이 맞으면 `true`   | M       | 오류 시 `false` |

### Usage

```java
if (key == null || !IssuerAuthVerifier.verify(issuerAuth, key)
        || !docType.equals(msoDocType)) {
    return IssuerVerdict.no(IssuerVerdict.Reason.signature, kid);
}
```

<br>

# 신뢰 규칙

## 1. SDK 는 신뢰를 결정하지 않는다

| 앱이 하는 일 | SDK 가 하는 일 |
|--------------|----------------|
| 신뢰하는 발급자 목록을 관리 | 없음 |
| `kid` 로 발급자와 키를 찾음 (예: DID Document 의 `assertionMethod` 키) | `kid` 반환 |
| 목록에 없는 발급자를 어떻게 처리할지 결정 | 없음 |
| 없음 | 앱이 넘긴 키로 COSE_Sign1 서명 검증 |

앱 목록에 없는 발급자는 신뢰하지 않는 것으로 처리한다. 목록이 비었거나 불러올 수 없으면 모든 발급자를
거부한다.

<br>

## 2. kid 는 키를 가리킨다

OpenDID 에서 `kid` 는 `did:omn:issuer?versionId=1#assert` 같은 DID URL 이다. DID 는 발급자, `versionId` 는 DID
Document 버전, fragment 는 키를 가리킨다. `kid()` 는 문자열을 그대로 반환하며, 분해는 앱의 몫이다.

오프라인 검증앱은 발급자 DID Document 를 미리 저장해 두어 네트워크 조회 없이 키를 찾게 한다.

<br>

## 3. docType 을 확인한다

`verify` 는 MSO `docType` 과 `Document.docType` 을 비교하지 않는다. `IssuerAuthVerifier.msoDocType(issuerAuth)`
와 `document.docType` 을 비교해 다르면 거부한다. 그래야 올바르게 서명된 MSO 를 다른 문서 타입으로 제시하는
것을 막을 수 있다.

<br>

## 4. 세션 이후 검증

함수는 `issuerAuth` 바이트만 받으므로 `onResponse` 이후, 세션 종료 후, 다른 스레드에서 실행할 수 있다. 키를
찾는 네트워크 조회는 세션 타임아웃에 영향을 주지 않는다.

```java
for (Document document : response.documents) {
    IssuerVerdict verdict = IssuerTrust.evaluate(document.issuerAuth, document.docType, trusted);
}
```

<br>
