## 시작포인트
지니API의 시작포인트는 `/public` 폴더 입니다. 서버의 코드보완을 위하여 외부로 노출되는 코드는 `/public/index.php` 파일 하나 입니다.
그외에는 내부 숨겨진 폴더를 통하여 접근을 처리 합니다.

## 접속구분
지니API는 다양한 http 동작을 구별하여 동작을 분기 할 수 있습니다.

```php
/**
 * HTTP 접속
 */
list($req, $res) = http_init();
switch($req->contentType()){
    // application/json 접속처리
    // API 동작
    case "application/json":
        $api = new \Core\API\Service($req, $res);
        // 기본 api프록시
        // $api->setProxy()->execute();
    
        // nugu_AI proxy
        $api->setProxy("\Jiny\Nugu\Proxy")->execute();
        break;
    default:
        // 일반동작, text/html
        new \Core\App\Application($req, $res);
}

$res->send();
```

요청입력시 `http`의 `Request` 시작과 `Response`로 끝나게 됩니다. `Request`의 해더 요청값을 통하여 처리 동작 코드를 분기하게 됩니다.