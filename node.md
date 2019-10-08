# Node.js
`지니API`는 PHP로 개발이 되어 있으나, `자바스크립트` 언어로도 컨트롤러를 작성할 수 있습니다.

## 환경설정
`지니API`는 검출된 `endpoint`에 따라서 동작하는 실행 스크립트를 정의할 수 있습니다.

스크립트명과 동일한 이름으로 json 설정 파일을 생성합니다.
파일명: hello.json
```json
{
    "script":"node"
}
```

## 스크립트
환경설정에서 script 부분을 node로 설정해 놓으면, 노드를 이용하여 자바스크립트 실행 결과를 API 결과로 반환을 할 수 있습니다.

파일명: hello.js
```javascript
console.log("노드JS <br>");
console.log("hello world<br>");
console.log({
    aaa:"안녕"
});

for (var i=0;i<5;i++) {
    console.log("hello world<br>");
}
```
