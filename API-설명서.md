# 스키마
모든 API는 HTTPS를 통해서만 접근이 가능하며, `https://api.bubbletalk.io/locator` 를 경로로 사용합니다. 모든 데이터는 JSON을 사용하여 전송합니다.

# 인증
There is only a way to authenticate through Bubbletalk Locator API. Requests that require authentication will return `404 Not Found`, instead of `403 Forbidden`. It is for the security reasons.

## 기본 인증
```
curl -u "device-token" https://locator.api.bubbletalk.io
```