Hace tiempo estuve en un problema asi que decidi buscar un poco en la under web jaja y me encontre con esto...

url: http://jorgeatgu.com/blog/input-ios-readonly/

DESHABILITANDO EL TECLADO EN IOS EN UN INPUT
El 11 de febrero de 2015
Archivado en: HTML iOS input UX

Hace un tiempo me estuve pegando con un input vinculado a un datepicker. El problema se reproducía en iPad/iPhone, y es que al pinchar en el input para seleccionar una fecha el teclado del iPhone/iPad aparecía ocupando buena parte de la pantalla, un gran problema de usabilidad sobre todo en iPhone. La solución es bastante sencilla gracias al atributo readonly=”readonly”. Si añadimos este atributo al input el teclado no aparece a la hora de seleccionar ese input.

Pero hoy estaba testeando un proyecto y me ha vuelto a pasar lo mismo. Esta vez el input con el atributo readonly=”readonly” no guardaba las fechas seleccionadas. Esto solamente me pasaba en un iPad 1 con iOS 5.1.1, al cual le tenemos que dar soporte. El problema no se reproducía ni en iOS7 ni en iOS8. El problema venía por culpa de un type=”datetime”, es más, con este atributo saca el calendario propio de iOS, por lo tanto si ese input esta vinculado a un datepicker el usuario se va a armar un lío al ver dos calendarios y un teclado. Así que prescindid del datetime que además tiene muy poco soporte.

bueno pues no me funciono, bucando mas encontre un codigo ...

url:http://jsfiddle.net/rniemeyer/7Jynf/

Make read-only? <input type="checkbox" data-bind="checked: locked" /> 
<hr/> 
<textarea readOnly="true" data-bind="value: text, readOnly: locked"  rows="5"  cols="20"></textarea> 


y lo que me sirvio fue
readOnly="true" data-bind="value: text, readOnly: locked"

espero les sirva a muchos igual que a mi, ya que fue mucha la documentation que consulte.
tenia que haber alguien que los salve!!.