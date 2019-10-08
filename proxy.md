## proxy
API 서비스는 매우 다양합니다. 수많은 유형의 API 서비스들과 연계를 하기 위해서는 기업마다 고유한 특징들을 같이 가지고 있게 됩니다.
다양한 특징을 쉽게 처리하기 우하여 extension proxy를 같이 제공합니다.

```php
// 기본 api프록시
$api = new \Core\API\Service($req, $res);
$api->setProxy()->execute();
```

### 사용자 프록시 등록
기본적으로 제공되는 proxy 말고 확장 proxy를 개발로 만들 수 있습니다. 사용자 프록시는 `setProxy()`메소드의 인자값으로 전달합니다.

```php
// nugu_AI proxy
$api = new \Core\API\Service($req, $res);
$api->setProxy("\Jiny\Nugu\Proxy")->execute();
```