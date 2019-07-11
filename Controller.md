### Nette framework use Presenter class as Controller<br>
See [example](https://github.com/landrisek/php-masala/blob/master/examples/MyPresenter.php)<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function injectMyComponent(IMyComponentFactory $myComponentFactory): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->addComponent($myComponentFactory->clone()->setup(), 'myComponent');<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function renderDefault(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->template->props = json_encode([<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'myComponent' => $this['myComponent']->props(),<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'myProp' => 'myValue']);<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
### Html file<br>
<div id='MyPresenter' props={$props}></div><br>
<script src='/assets/js/MyPresenter.js' type='text/javascript'></script><br>
### SQL<br>
See [example](https://github.com/landrisek/masala/blob/master/examples/MySqlController.php)<br>