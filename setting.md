# API 동작 세팅
`jinyAPI`는 다양한 Endpoint를 감지할 수 있습니다. 감지할 수 있는 endpoint는 총 3가지 입니다.
* uri resource
* header 정보
* message body

## URI Endpoint
URI는 전형적인 REST API를 구축하는데 적합합니다. 주소 입력창에 있는 uri 정보를 이용하여 실행될 컨트롤러를 선택할 수 있습니다.

api.json 동작설정을 변경합니다.

```json
{
    "version":"0.1",
    "endpoint":{
        "name": "uri"
    }
}
```

형식은 다음과 같습니다.

```
도메인/컨트롤러
```

첫번째 인자로 전달되는 경로명과 동일한 컨트롤러를 실행합니다.

## Header Endpoint
header 정보를 이용하여 endpoint를 설정할 수 있습니다. 단일 endpoint를 유지할 수 있어서 편리합니다.

api.json 동작설정을 변경합니다.
```json
{
    "version":"0.1",
    "endpoint":{
        "name": "header"
    }
}
```

해더를 이용한 endpoint를 설정하기 위해서는 HTTP Request 해더에 다음과 같이 정보를 추가하셔야 합니다.

```
Resource : 컨트롤러명
```
대소문자 구별합니다.

## message body
메시지 바디의 정보를 이용하여 endpoint를 설정할 수 있습니다.

api.json 동작설정을 변경합니다.
```json
{
    "version":"0.1",
    "endpoint":{
        "name": "message",
        "controller":"action"
    }
}
```

message body 전송 방식을 이용하기 위해서는 매소드를 post로 하셔야 합니다.
