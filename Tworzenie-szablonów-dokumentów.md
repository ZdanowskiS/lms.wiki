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