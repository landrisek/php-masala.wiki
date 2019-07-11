### Php ([IBuilderFactory](https://github.com/landrisek/masala/blob/master/interfaces/IBuilderFactory.php))<br>
public function props(): array {<br>
&nbsp;&nbsp;&nbsp;&nbsp;$props['myUpload'] = ['label' => $this->translatorRepository->translate('myUpload'),<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;'linḱ' => $this->link('upload')];<br>
&nbsp;&nbsp;&nbsp;&nbsp;return $props;<br>
}<br>
<br>
<br>
public function handleState(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;if(!empty($state = json_decode(file_get_contents('php://input'), true))) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$image = new \Imagick($this->tempDir . '/temporary');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$image->setImageFormat('jpg');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;header('Content-Type: image/jpg');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$image->resizeImage($width, $height);<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;file_put_contents($path, $image->getImageBlob());<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;unlink($this->tempDir . '/temporary');<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$this->presenter->sendResponse(new \Nette\Application\Responses\JsonResponse([]));<br>
&nbsp;&nbsp;&nbsp;&nbsp;}<br>
}<br>
public function handleUpload(): void {<br>
&nbsp;&nbsp;&nbsp;&nbsp;file_put_contents($this->tempDir . '/temporary'<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;base64_decode(preg_replace('#^data:image/\w+;base64,#i', '',<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;file_get_contents('php://input'))));<br>
&nbsp;&nbsp;&nbsp;&nbsp;$this->presenter->sendResponse(new \Nette\Application\Responses\JsonResponse([]));<br>
}<br>
### Javascript side implementation<br>
See [this](https://github.com/landrisek/npm-masala/blob/master/components/Upload.jsx)<br>