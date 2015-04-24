# Модуль API

Модуль API используется для удобства работы с API запросами. На данный момент этот модуль предоставляет всего лишь контроллер, с набором методов, которые помогут организовать работу с AJAX запросами.

Для начала вам необходимо наследовать ваш контроллера от `KodiCMS\API\Http\Controllers\System\Controller`, после чего этот контроллер начнет возвращать все ответы, ошибки и т.д. исключительно в определенном `json` формате:

<pre>
{
	code: 200,
	content: '....',
	type: 'response',
	method: '...'
}
</pre>

**Коды ответов:**

 * `200` - ok
 * `110` - не передан обязательный параметр в запросе
 * `120` - ошибка валидации
 * `130` - неизвестная ошибка
 * `140` - ошибка токена
 * `220` - ошибка доступа
 * `404` - страница не найдена

**Тип ответа**

 * `error` - ошибка
 * `response` - ответ
 * `redirect` - редирект

**Форматы ответа**
<pre>
//200
{
	code: 200,
	content: '....',
	type: 'response',
	method: '...'
}

//200
{
	code: 200,
	targetUrl: '....',
	content: '....',
	type: 'redirect',
	method: '...'
}

//120
{
	code: 120,
	type: 'error',
	errors: {...}, // текст ошибок
	failed_rules: {...}
	...
}

//110
{
	code: 110,
	type: 'error',
	fields: {...}, // поля, которые не были переданы
	message: ... // текст ошибки
	...
}

//Другие ошибки
{
	type: 'error',
	message: ... // текст ошибки
	...
}
</pre>

----------

### Полезные методы

 * `getParameter($key, $default = NULL, $isRequired = FALSE)` - получение параметра переданного в запросе
 * `getRequiredParameter($key)` - получение обязательного параметра, если параметр не передан - ошибка 110
 * `setMessage($message)` - передача сообщения в ответ
 * `setErrors(array $errors)` - передача ошибок в ответ
 * `setContent($data)` - передача данных в ответ. Если передается `view`, то он будет преобразован в HTML


### Полезные параметры

 * `jsonResponse` - данные, которые будут переданы в ответ и преобразованы в JSON
 * `requiredFields` - ожидаемые поля в виде `['action' => ['param1, 'param2']]`
 * `authRequired` - только авторизованные пользователи

----------

**Пример контроллера с возвращением данных**

<pre>
use KodiCMS\API\Http\Controllers\System\Controller;
class PageController extends Controller
{
	public function getSearch()
	{
		$query = $this->getRequiredParameter('search');
		
		...

		$this->setContent(view('pages::pages.children'));
	}
}
</pre>

**Пример контроллера с возвратом данных в произвольной форме**
<pre>
use KodiCMS\API\Http\Controllers\System\Controller;
class MessageController extends Controller
{
	public function sendMessage()
	{
		$message = $this->getRequiredParameter('message');
		
		...

		$this->testParam = '...';
		// или
		$this->jsonResponse['testParam'] = '...';
	}
}
</pre>


**Пример контроллера с редиректом**
<pre>
use KodiCMS\API\Http\Controllers\System\Controller;
class MessageController extends Controller
{
	public function sendMessage()
	{
		$message = $this->getRequiredParameter('message');
		
		...

		return redirect('...');
	}
}
</pre>