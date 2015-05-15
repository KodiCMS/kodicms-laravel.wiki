# Интеграция WYSIWYG редактора
KodiCMS позволяет интегрировать в себя любой HTML редактор текста, кода и т.д. Процесс интеграции включает в себя неколько этапов:

1. Написание JavaScript скрипта отвечающего за подключение и отключение редактора
2. Регистрация JavaScript кода в системе
3. Для редакторов типа `Markdown` описание класса - фильтра отвечающего за преобразование текста

## JavaScript

Javascript файл можно размещать в любом модуле системы по пути `modulename/resources/js/filename.js`

Рассмотрим пример подключения редактора `ckeditor`

	CMS.ui.add('ckeditor', function() { // регистрация UI компонента
	
		var $ckeditor = {};
	
		CKEDITOR.disableAutoInline = true;
		CKEDITOR.config.extraPlugins = 'images-browser';
		CKEDITOR.config.simpleImageBrowserURL = '/api-media.images';
	
		// Метод вызываемый в момент активации редактора
		$ckeditor.switchOn_handler = function (textarea_id, params) {
			params = $.extend({
				skin: 'bootstrapck',
				filebrowserBrowseUrl: BASE_URL + '/filemanager.popup',
				height: 200
			}, params);
			var editor = CKEDITOR.replace(textarea_id, params);
			return editor;
		};
	
		// Метод вызываемый в момент деактивации редактора
		$ckeditor.switchOff_handler = function (editor, textarea_id){
			editor.destroy()
		}
	
		// Метод вызываемый в момент передачи параметров в редактор
		$ckeditor.exec_handler = function (editor, command, textarea_id, data){
			switch (command) {
				case 'insert':
					editor.insertText(data);
					break;
				case 'changeHeight':
					editor.resize('100%', data);
			}
		}
	
		// Регистрация филтра в системе на стороне JavaScript. На входе метод add ожидает 4 параметра
		CMS.filters.add('ckeditor', $ckeditor.switchOn_handler, $ckeditor.switchOff_handler, $ckeditor.exec_handler);
	});

`CMS.filters.add` - Регистрация филтра в системе на стороне JavaScript. На входе метод add ожидает 4 параметра

	1. Название фильтра по которому он будет доступен для подключения
	2. Callback при выборе фильтра (активация редактора)
	3. Callback при деактивации редактора
	4. Callback при передаче в редактор данных


## Регистрация JavaScript кода в системе

##### Пример:

`modulename/resources/packages.php`
<pre>
use KodiCMS\CMS\Assets\Package;
use WYSIWYG;

Package::add('ckeditor')
	->js('ckeditor-library', resources_url() . '/libs/ckeditor/ckeditor.js', 'jquery')
	->js(NULL, backend_resources_url() . '/js/ckeditor.js', 'ckeditor-library'); // Файл с нашим скриптом добавления фильтра, который был показан выше

/**
 * @param string $editorId [Идентификатор редактора, должен совпадать с тем, что указали в Javascript коде CMS.filters.add('ckeditor'....]
 * @param string|null $name [Название редактора для выпадающего списка]
 * @param string|null $filter [Класс фильтра, который будет использоваться для преобразования. Должен ]
 * @param string|null $package [Клю медиа пакета по которому на страницу он будет загружен, default: $editorId]
 * @param string $type [Тип редактора (html, code), default: self::TYPE_HTML]
 */
WYSIWYG::add('ckeditor', 'CKEditor');
</pre>

## Класс фильтра 

Единственное условие это реализация интерфейса `KodiCMS\CMS\Contracts\WysiwygFilterInterface`. В метод `apply` передается строка с текстом, там она преобразуется и возвращается преобразованная строка.

<pre>
use WYSIWYG;

$html = WYSIWYG::applyFilter('ckeditor', ....);
</pre>


----------

### Подключение HTML редактора в шаблоне для нужного поля.

Для подключение редактора, необходимо через контроллер инициализировать существующие редакторы

##### Контроллер

	use WYSIWYG;
	
	class PageController extends BackendController
	{
		...
	
		public function getEdit($id)
		{
			WYSIWYG::loadAll(self::TYPE_HTML);
		
			...
		
		}
	
		...
	}

##### Шаблон

	@section('scripts')
	<script>
	$(function() {
		// Если необходима передача параметров в редактор
		var params = $('#textareaId').data();
	
		CMS.filters.switchOn('textareaId', 'ckeditor', params);
	});
	</script>
	@stop