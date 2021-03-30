# Ajax
## Ajax integration

An instance of jQuery (phpMv-ui with semantic) is injected by default in the controllers (defined in **config.php**)
```php
"di"=>[
	"@exec"=>array("jquery"=>function ($controller){
				return \Ubiquity\core\Framework::diSemantic($controller);
			})
],
```

The $jquery property must be added in the javadoc of a controller to activate the code completion of your IDE on this injection:

```php
 /**
  * @property JsUtils $jquery
  */
class MyController extends ControllerBase{}
```
## Script generation in a view

The view is displayed on the jquery instance, with the renderView method. This allows the compilation of the scripts, and their passage to the view.

```php
	#[Route('_default',name:'home')]
	public function index(){
		$this->jquery->renderView("MyController/index.html");
	}
```

They are then integrated via the `script_foot` variable (the Twig `raw` filter removes the HtmlEntities protection and makes this script executable).

**MyController/index.html**
```html
{{ script_foot | raw }}
```
## Ajax sample

The `getHref` method transforms a tags with a `data-target` attribute into requests performed via ajax. The `listenerOn` attribute allows all future links in the `body` of the page to be transformed.

The `data-target` attribute defines the target of ajax requests. It defines the zone of the page in which the response will be displayed.

```php
public function initialize() {
	parent::initialize();
	$this->jquery->getHref('a[data-target]','',['listenerOn'=>'body']);
}
```

**MyController/index.html**
```html
<h1 class="ui inverted header">{{ title }}</h1>
<a class="ui inverted button" href="{{ path('ajax') }}" data-target="#ajax-content">Lien vers ajax</a>
<div class="ui text container" id="ajax-content">

</div>
{{ script_foot|raw }}
```


![image](https://user-images.githubusercontent.com/2511052/113032160-d3852000-918f-11eb-96ca-74eb9cd8ec7e.png)


Action requested by the ajax link in example:
```php
#[Route('ajax',name:'ajax')]
public function ajax(){
	$datas=['message'=>'This is an ajax message'];
	$this->loadDefaultView($datas);
}
```
The associated view:
**MyController/ajax.html**
```html
<div class="ui icon inverted message">
    <i class="ui circle info icon"></i>
    {{ message }}
</div>
```

![image](https://user-images.githubusercontent.com/2511052/113032320-07f8dc00-9190-11eb-9468-8da41118351e.png)

## Ajax and the page refresh issue

f the user refreshes the page, Ajax is no longer requested, and only the Ajax part of the page will be refreshed and displayed. 
This problem needs to be solved, so that the navigation with or without Ajax leads to the same result.
The solution is to modify the display of the Ajax action:
If Ajax is not requested, we call the previous action, which provided the context of the page, and we ask it to display the content of the Ajax action, returned in a string.


