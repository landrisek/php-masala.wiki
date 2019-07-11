### PHP<br>
final class MyComponent extends \Masala\SqlBuilder implements IMyComponentFactory {<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function build(): IReordersCategoriesGridFactory {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $this->prop('myColumn', ['data' => [ 'myButton', 'mySubmit'],
'message' => 'MyColumn is invalid']);<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
<br>
### List of available validators in javascript template<br>
Look [here](https://github.com/landrisek/npm-masala/wiki/Validators)