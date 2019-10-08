## 비지니스 로직
`지니API`는 openAPI 서비스 동작을 처리하기 위한 환경을 제공합니다. 개발환경 위에서 사용자 비지니스 로직을 구현할 수 있습니다.

비지니스 로직을 작성하기 위해서는 `proxy`에 맞는 컨트롤러를 상속받아야 합니다.

다음은 기본 프록시의 컨트로러 예제 코드 입니다.
```php
<?php
namespace API\Controller;

class HelloPHP extends \Core\API\Controller
{
    public function __construct()
    {
        parent::__construct();
    }

    public function post()
    {
        return json_encode([
            "hello PHP 컨트롤러 입니다."
        ]);
    }

}
```

다음은 커스텀 proxy의 컨트롤러 생성 예제 입니다.

```php
<?php
namespace API\Nugu;
/**
 * nugu AI backendProxy
 */
class AnswerFouridiom extends \Jiny\Nugu\Controller
{
    public function POST()
    {
        echo json_encode(["idiom "]);
    }
}
```