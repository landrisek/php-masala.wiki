### Select query<br>
final class MyComponent extends Masala\SqlBuilder implements IMyComponentFactory {<br>
&nbsp;&nbsp;&nbsp;&nbsp;/** @var string */<br>
&nbsp;&nbsp;&nbsp;&nbsp;protected const DATE = 'Y-m-d H:i:s'; // **[format date](http://php.net/manual/en/function.date.php)**<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function setup(): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;...<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;return $this->table('myTable') // source **table**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->select('myColumn', 'myLabel') // **table column** and its **label**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column', 'value') // **is equal** statement<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column !=', 'value') // **is not equal** statement<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column >', 'value') // **is greater** statement<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column >=', 'value') // **is greater or equal** statement<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column <', 'value') // **is lower** statement<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column <=', 'value') // **is lower or equal** statement<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column', $myValue, !empty($this->myValue)) // optional **boolean** condition<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->where('column', $myValue, function($myvalue): bool { return is_numeric($myValue) }) // optional **callback**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->group(['column' => 'alias']) // group by<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->limit($myPagination) // **pagination**<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;->props(); // return props of myComponent for your controller<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
## Update query<br>
&nbsp;&nbsp;&nbsp;&nbsp;public function handleUpdate(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->state();<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if(isset($this->state->shouldbe) && !empty($this->state->shouldbe)) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->set('myColumn = ' . $this->state->myColumn . ' ');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;foreach($this->state->rows as $key => $row) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$row->myColumn = $this->state->myColumn;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->state->rows->$key = $row;<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->presenter->sendResponse(new JsonResponse($this->state));<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>