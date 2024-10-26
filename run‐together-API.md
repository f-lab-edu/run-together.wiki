## 동네 인증
인증 받고자 하는 동네 범위 안에 현재 사용자가 있는지 확인합니다.

**메서드**: POST

**콘텐츠 유형**: application/json

### 엔드포인트
```
http://run-together.com/neighborhood/verification
```
### 요청 본문 페이로드
속성 이름 | 유형 | 설명
:-- |:--|:--
latitude | number | 사용자의 현재 위치 위도
longitude | number | 사용자의 현재 위치 경도
neighborhoodId | number | 인증을 원하는 동네 ID

### 요청 예시
```
curl 'http://run-together.com/neighborhood/{neighborhodID}/verification' \
-H 'Content-Type: application/json' \
--data'{"latitude": 37.5665, "longitude": 126.9780, "neighborhoodId": 3294}'
```

### 응답 페이로드
속성 이름 | 유형 | 설명
:-- |:--|:--
verifyId | string | 동네 인증 traceID
verified | boolean | 동네 범위 내에 있는지 여부
verificationTime | string | 인증을 수행한 시간

### 응답 예시
```JSON
{
  "message": "동네 인증에 성공했습니다."
  "data": {
    "verifyId": "tRcfmLH7o2...",
    "verified": true,
    "verificationTime": "2024-10-16T10:01:00Z"
  },
  "meta": {
    "requestId": "abc123",
    "timestamp": "2024-10-16T10:00:00Z"
  }
}
```
- data: 요청한 정보들을 담아 제공
- meta: 요청한 정보 외 추가 정보(요청 ID, 타임스탬프 등)를 제공

### 오류 코드

HTTP 상태 코드 | 에러 코드 | 에러 메시지
:--:|:--|:--
400 | INVALID_PARAMETERS | 요청 파라미터가 올바르지 않습니다.
401 | AUTHENTICATION_FAILED | 인증되지 않은 사용자입니다.
404 | USER_NOT_FOUND | 사용자를 찾을 수 없습니다.
404 | NEIGHBORHOOD_NOT_FOUND | 동네를 찾을 수 없습니다.
422 | VERIFICATION_FAILED | 제공된 위치가 동네 경계 내에 있지 않습니다.
500 | INTERNAL_SERVER_ERROR | 서버 내부 오류가 발생했습니다.
503 | SERVICE_UNAVAILABLE | 서비스를 일시적으로 사용할 수 없습니다.

### 오류 예시
```JSON
{
  "errorCode": "INVALID_PARAMETERS",
  "message": "요청 파라미터가 올바르지 않습니다.",
  "meta": {
    "requestId": "xzy789",
    "timestamp": "2024-10-16T10:00:00Z"
  }
}
```
```JSON
{
  "errorCode": "VERIFICATION_FAILED",
  "message": "제공된 위치가 동네 경계 내에 있지 않습니다.",
  "error": {
    "verifyId": "tRcfmLH7o2...",
    "verified": false,
    "verificationTime": "2024-10-16T10:01:00Z"
  }
  "meta": {
    "requestId": "xzy789",
    "timestamp": "2024-10-16T10:00:00Z"
  }
}
```
- errorCode: 오류를 구체적으로 나타내는 코드
- message: 사용자에게 전달할 오류 메시지를 제공
- errors: 각 필드나 항목에 대한 세부적인 오류 내용 제공
- meta: 요청한 정보 외 추가 정보(요청 ID, 타임스탬프 등)를 제공

## 동네 등록
사용자가 특정 동네를 자신의 동네로 등록합니다. 최대 2개의 동네만 등록할 수 있습니다.

**메서드**: POST

**콘텐츠 유형**: application/json

### 엔드포인트
```
http://run-together.com/myneighborhood/registration
```
### 요청 본문 페이로드
속성 이름 | 유형 | 설명
:-- |:--|:--
neighborhoodId | number | 등록을 원하는 동네 ID

### 요청 예시
```
curl 'http://run-together.com/myneighborhood/registration' \
-H 'Content-Type: application/json' \
--data'{"neighborhoodId": 3294}'
```
### 응답 페이로드
속성 이름 | 유형 | 설명
:-- |:--|:--
registrationId | string | 동네 등록 traceID
registered | boolean | 동네가 성공적으로 등록되었는지 여부
registrationTime | string | 동네 등록을 수행한 시간

### 응답 예시
```JSON
{
  "message": "동네 등록에 성공했습니다.",
  "data": {
    "registrationId": "abc123xyz...",
    "registered": true,
    "registrationTime": "2024-10-21T12:00:00Z"
  },
  "meta": {
    "requestId": "req456",
    "timestamp": "2024-10-21T12:00:00Z"
  }
}
```
- data: 요청한 정보들을 담아 제공
- meta: 요청한 정보 외 추가 정보 제공

### 오류 코드

HTTP 상태 코드 | 에러 코드 | 에러 메시지
:--:|:--|:--
400 | INVALID_PARAMETERS | 요청 파라미터가 올바르지 않습니다.
401 | AUTHENTICATION_FAILED | 인증되지 않은 사용자입니다.
403 | REGISTRATION_LIMIT_EXCEEDED | 최대 2개의 동네만 등록할 수 있습니다.
404 | USER_NOT_FOUND | 사용자를 찾을 수 없습니다.
404 | NEIGHBORHOOD_NOT_FOUND | 동네를 찾을 수 없습니다.
409 | DUPLICATE_REGISTRATION | 이미 등록된 동네입니다.
500 | INTERNAL_SERVER_ERROR | 서버 내부 오류가 발생했습니다.
503 | SERVICE_UNAVAILABLE | 서비스를 일시적으로 사용할 수 없습니다.

### 오류 예시
```JSON
{
  "errorCode": "INVALID_PARAMETERS",
  "message": "요청 파라미터가 올바르지 않습니다.",
  "meta": {
    "requestId": "req123",
    "timestamp": "2024-10-21T12:00:00Z"
  }
}
```
```JSON
{
  "errorCode": "REGISTRATION_LIMIT_EXCEEDED",
  "message": "최대 2개의 동네만 등록할 수 있습니다.",
  "meta": {
    "requestId": "req789",
    "timestamp": "2024-10-21T12:00:00Z"
  }
}
```
- errorCode: 오류를 구체적으로 나타내는 코드
- message: 사용자에게 전달할 요류 메시지 제공
- meta: 요청한 정보 외 추가 정보를 제공