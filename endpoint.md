# endpoint 호출
클라이언트에서 API 서버의 엔드포인트를 호출로 실행을 처리할 수 있습니다.

## 언어 지원
실제 동작을 처리하는 컨트롤러는 다양한 언어로 실행을 할 수 있습니다.
* php
* node
* python

endpoint로 동작할 스크립트 언어를 선택합니다. 
먼저 `API/Controller` 안에 endpoint와 동일한 json 설정파일을 생성합니다.

예를들어 hello 엔드포인트로 동작할 행동이 node로 작성이 되어 있을 경우
설정파일: hello.json
```json
{
    "script":"node"
}
```

## header 지정
해더 속성 `Script`로 실행할 스크립트의 언어를 선택할 수 있습니다.

## message 바디
메시지 바디에 `Script` 항목을 통하여 스크립트의 언어를 선택할 수 있습니다.

