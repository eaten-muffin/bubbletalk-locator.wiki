# 방법
모든 API는 HTTPS를 통해서만 접근이 가능하며, `https://api.bubbletalk.io/locator` 를 경로로 사용합니다. 모든 데이터는 JSON을 사용하여 전송합니다.

# 인증
Bubbletalk Locator API를 사용하기 위한 인증 방법은 단 하나 뿐입니다. 가장 간단한 기본 인증을 사용합니다. 인증이 되지 않았다면, `403 Forbidden` 을 보여줍니다.

## 기본 인증
```
curl -u "디바이스 식별자" https://locator.api.bubbletalk.io
```
디바이스 식별자를 사용하며, 별도의 비밀번호는 사용하지 않습니다.