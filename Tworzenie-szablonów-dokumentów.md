# Dodanie Ajaxa do tworzenia dokumentu
Po wybraniu typu dokumentu i szablonu LMS pokaże nam zawartość pliku <i>plugin.html</i>.
Pozwala to na modyfikacje treści wygenerowanego dokumentu. Tak załadowany HTML ma jednak ograniczenia.

`<input type="text" value='' name="document[tekst]" onchange="alert(test)">`

Powyższy przykład zadziała, ale utworzenie funkcji już się nie sprawdzi

```
<input type="text" value='' name="document[tekst]" onchange="show()">
<script>
function show()
{
    alert("test");
}
</script>
```
Działąjace na tej stronie skrypty są dodane w pliku <i>lms/modules/document.inc.php</i>. Jest on dołączony na początku pliku <i>document.php</i>, można do niego dopisać skrypty, 
jednak przy aktualizacji LMS będą one stwarzały problem.
Skrypty w ramach dokumentu można dodawać w <i>plungins.php</i> korzystając z <B>$JSResponse</B>

```
$JSResponse->script('$(\'[id="test"]\').change(function() {'
        . ' alert("test")'
        . '}).trigger("change")');
```

Ograniczenia powyższych metod można ominąć wpisując skrypty do wtyczki.
Będą one jednak załączane zawsze do strony nowego dokumentu niezależnie od szablonu.
W istniejącej wtyczce tworzymy plik
<i>
lms/plugins/examplePlugin/templates/document/documentadd.html
</i>
Z dowolnymi funkcjami JS

```
{block name="module_content" append}
<SCRIPT type="text/javascript">
{literal}
function showalert()
{
    alert("test");
}
{/literal}
</SCRIPT>
{/block}
```
W bardziej użytecznym przypadku na bazie ustawianego pola z <i>plugins.html</i> możemy zmieniać kolejne dostępne dane

```
$(document).on('change', '#node', function (event) {
   var id=event.target.id;

   var link = '?m=node_document_ajax';
   $.ajax({
	type: "POST", 
        method: "POST",
	DataType: "json",
	url: link + '&ajax=1&mode=getnode',
        data: { id: document.getElementById(id).value}
      	}).done(function(data){		
	   var obj = JSON.parse(data);
	   document.getElementById("result").value = obj.result;
      	});
});
```
Powyższa metoda pozwala wykonać dowolną operację na polach dodanych przez <i>plugin.html</i>

## Podpis dokumentu na ekranie
Żeby uzyskać podpis dokumentu w <i>engine.php</i> musimy rozdzielić tworzenie dokumentu na dwa etapy.
W pierwszym otwieramy szablon <i>template.html</i> zawierający pole do podpisu, oraz wszystkie dane potrzebne z pierwszego kroku.
Warunek tworzący dwa etapy może wyglądać następująco
```
if(!$document['stop'])
{
...
	$SMARTY->display(DOC_DIR.'/templates/'.$document['templ'].'/template.html');
	exit();
}
else
{
...
}
```
Plik <i>template.html</i>
```
<FORM name="docdata" id="docdataadd" method="POST" action="?m=documentadd&cid={$document.customerid}" enctype="multipart/form-data">
<p style="display: none;">
<INPUT type="text" name="document[stop]" value="1">
	{foreach $document as $key => $val}
		{if $key=='fromdate' || $key=='todate' || $key=='confirmdate'}
			{if $val}
		<input type="hidden" name="document[{$key}]" value='{$val|date_format:"%Y/%m/%d"}'><BR>
			{/if}
		{else}
		<input type="hidden" name="document[{$key}]" value="{$val}"><BR>
		{/if}
	{/foreach}
```
Następnie pole do podpisu
```
<span id="wrapper">
	<span id="canvas" name="canvas">
		Canvas is not supported.
	</span>
      <script>
	 Signature.capture();
      </script>
   <br />
   <img id="saveSignature"/>
</span>
```
Funkcja capture jest niezbędna, można ja znaleźć w różnych wariantach.
Następnie zapisanie do pola tekstowego przy wysyłaniu i wysłanie
```
<INPUT type="hidden" name="docdata[img]" id="hidden_data">

<script>
   function uploadEx() {
   var canvas = document.getElementById("newSignature'.$i.'");
   var dataURL = canvas.toDataURL("image/png");
   document.getElementById("hidden_data").value = dataURL;
   document.getElementById("docdataadd").submit(); 
</script>
```
W drugiej części silnika dokumentu obraz musi zostać zapisany do finalnego pliku.