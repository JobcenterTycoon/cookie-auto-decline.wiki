Das Addon besteht aus 2 Teilen.

- Dem "setterscript" welches Cookies und LocalStorage Items möglichst schnell nach dem öffnen der Webseite platziert.
- Dem "script" welches globale und spezifische klick Regeln enthält aber auch Cookies und LocalStorage Items platzieren kann.

Die spezifischen Regeln befinden sich in der Konstante "regeln" je eine in beiden Dateien. Jede Regel ist ein Objekt in einem Array. Beispiel einer Regel:

```
{
seite: 't3n.de',
setcookieakzeptieren: 'consentUUID=a7f00152-3ceb-4694-a759-422cb7b302ad_26_35_38_40_43_44_46;'
}
```

Folgende Attribute lassen sich setzen:

## setterscript & script:

### seite

`seite` beinhaltet die Seite auf die die Regel zutrifft. Mehrere Seiten werden mit einem `,` separiert. Beispiel: `example.com,beispiel.de,subdomain.test.de`.

Subdomains sowie Sub Subdomains werden automatisch mit abgedeckt. `google.com` trifft also auch auf `subdomain.google.com` zu.

Hat man mehrere Regeln für die gleiche Domain muss die Regel für die darunterliegenden Domain **vor** der Hauptdomain stehen, also die Regel für `sub.example.com` vor `example.com`.

**Beispiel**: `seite: 'example.com,google.com,subdomain.wordpress.com'`

<hr>

### setcookieakzeptieren & setcookieablehnen

`setcookieakzeptieren` & `setcookieablehnen` setzen Cookies. Dazu reicht es den Namen und den Wert anzugeben und mit einem `;` abzuschließen (Siehe Beispiel). Mehrere Cookies werden mit `_,_` abgetrennt (_ steht für ein Leerzeichen). Je nach Einstellung des Nutzers wird bevorzugt entweder `setcookieakzeptieren` (Alle akzeptieren) oder `setcookieablehnen` (Alle ablehnen) gesetzt.

**Beispiel**: `setcookieakzeptieren: 'consent=true; , tracking=false;'`

<hr>

### setstorageakzeptieren & setstorageablehnen

`setstorageakzeptieren` & `setstorageablehnen` setzen LocalStorage Items. Dazu wird der Name und der Inhalt gesetzt (Siehe Beispiel). Mehrere LocalStorage Items werden mit `_,,_` abgetrennt (_ steht für ein Leerzeichen). Je nach Einstellung des Nutzers wird bevorzugt entweder `setstorageakzeptieren` (Alle akzeptieren) oder `setstorageablehnen` (Alle ablehnen) gesetzt.

**Beispiele**: 


`setstorageablehnen: 'cookie-consent=refuse'`

`setstorageakzeptieren: 'vdk-matomo-enabled=true ,, vdk-required-enabled=true ,, vdk-status=acceptAll ,, vdk-youtube-enabled=true'`


<hr>

### reload

`reload` lädt die Seite nach dem Setzen von Cookies oder LocalStorage Items 1x neu sofern der Wert auf `true` gesetzt ist. Ist kein Neuladen gewünscht `reload` weglassen.

**Beispiel**: `reload: true`

<hr>

### noframe

`noframe` legt fest das die Regel nicht auf iFrames angewendet wird sofern der Wert auf `true` gesetzt ist.

Beispiel: `noframe: true`

<hr>

### checkcookie

legt fest welcher Cookie oder deren Inhalt auf vorhandensein geprüft werden soll. Ist der Cookie bereits vorhanden wird die Regel nicht angewendet. Damit wird verhindert das z.b. bereits von vorherigen Besuchen gesetzte Cookie Banner Einstellungen überschrieben werden. Wird `checkcookie` nicht gesetzt wird das Vorhandensein des Namens des ersten Cookies von `setcookieakzeptieren` bzw. `setcookieablehnen` geprüft.

**Beispiel**: `checkcookie: 'consentgotset'`

## script:

### selectorakzeptieren, selectorablehnen, selectormobileakzeptieren, selectormobileablehnen

`selectorakzeptieren` bzw. `selectorablehnen` legt den Selektor fest mit der nach Cookie Bannern und deren Knöpfen gesucht wird. Je nach Einstellung des Nutzers wird entweder `selectorakzeptieren` (Alle akzeptieren) oder `selectorablehnen` (Alle ablehnen) bevorzugt. Dabei gibt es spezielle Anweisungen die innerhalb des Selektors genutzt werden können:

`>>` um Inhalte in **geöffneten** ShadowRoots auswählen zu können. Dazu wählt man das Element unmittelbar vor dem ShadowRoot aus, dann `_>>_` (_ steht für ein Leerzeichen) und danach kommt das Element innerhalb des ShadowRoots. Es kann auch mehrmals hintereinander benutzt werden.

`->` um mehrere Selektoren hintereinander zu klicken. Der nächste Selektor wird nur aktiviert wenn der Klick des vorherigen Selektors erfolgreich war. Also `Selektor -> Selektor2`

`,,` um 2 verschiedene Selektoren abzutrennen. Beide Selektoren werden dann unabhängig voneinander betrachtet und gleichzeitig gesucht. Ist ein Selektor erfolgreich wird der zweite nicht weiter gesucht.

`selectormobileakzeptieren` bzw. `selectormobileablehnen` ist ein optionaler Selektor für mobile Geräte und verhält sich wie der normale Selektor.

**Beispiele**:


Normaler Selektor: `selectorablehnen: '#cookiebanner button#cookiedecline'`<br>
Mobiler Selektor: `selectormobileablehnen: '#cookiebannermobile button#cookiedecline'`<br>
Selektor mit `>>`: `selectorablehnen: 'ing-cc-manager >> ing-dialog-frame > ing-cc-dialog-level0 >> ing-button.cc-l0__button__more'`<br>
Selektor mit `->`: `selectorablehnen: '.popover-content button[data-t="showCookiesSettings"] -> .popover-content button[data-t="rejectAll"]'`

<hr>

### checkstorage

`checkstorage` hat die gleiche Aufgabe wie `checkcookie`, nur wird hier der Name des angegebenen LocalStorage Items geprüft. Es wird nicht der Inhalt des LocalStorage Items geprüft.

**Beispiel**: `checkstorage: 'cookieConsent'`

<hr>

### countdown

`countdown` ändert die Klick und Suchgeschwindigkeit. Default Wert ist `302` (302 ms). Eine Erhöhung wird benötigt wenn der Cookie Banner Script langsamer reagiert als das Addon und der Klick sonst "verschluckt" wird oder andere Fehler auftreten (z.b. das der Cookie Banner sich aufhängt oder nach dem Klick nur teilweise entfernt wird).

**Beispiel**: `countdown: 1000`

<hr>

### keinesichtbarkeitsprüfung

`keinesichtbarkeitsprüfung` verhindert das das Addon prüft ob das ausgewählte Element sichtbar ist wenn der Wert auf `true` gesetzt ist. Standardmäßig klickt das Addon nur wenn das Element laut der internen Prüfung sichtbar ist.

**Beispiel**: `keinesichtbarkeitsprüfung: true`

## setterscript:

### nowww

`nowww` legt fest das Cookies immer ohne `www.` gesetzt werden sofern der Wert auf `true` gesetzt ist.

**Beispiel**: `nowww: true`