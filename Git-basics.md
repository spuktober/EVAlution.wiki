Hallo 😄 

Hier ein bisschen Git Grundlagen Sachen zum zusammenarbeiten falls man mal was vergisst.

Ich würde vorschlagen alle die am Code mitmachen (wollen) sollten sich das repo forken. Damit habt ihr es dann auch in eurem Git Account<br>
als repo vorliegen und könnt dort branches erstellen und Änderungen machen wie ihr wollt.

Wenn der code dann soweit ist im ins "Haupt"-repo zu gelangen könnt ihr einen Pull request erstellen, dort können dann alle nochmal ihren<br>
Senf hinzugeben und Konflikte können gelöst werden bevor gemerged wird.

Wenn der code in den master branch gemerged wurde könenn alle diesen fetchen und jeder ist wieder auf dem aktuellen Stand.

### Forken

[Kann man sich ehrlich gesagt kurz mal die Git wiki Seite durchlesen, ist wirklich hilfreich (vorallem wie man den code aktuell hält)](https://docs.github.com/en/get-started/quickstart/fork-a-repo)

### Branches

Wenn man an verschiedenen Aspekten des codes arbeitet und nicht alles durcheinander hauen möchte bieten sich branches ganz gut an. Wenn ihr im root Verzeichnis vom lokal geklonten repo seid könnt ihr mit `git checkout -b branchname` in einen (neuen) branch wechseln.<br>

Mit `git push origin branchname` pusht ihr dann den branch `branchname` nach `origin` (man kann sich mit `git remote -v` anzeigen lassen) pushen.

Achso ja `git commit -m "tolle commit message"` vor jedem push und nachdem man die Änderungen mit `git add filename` bzw `git rm filename` "bekannt" gemacht hat.

### Pull Request

[Kann man sich auch nochmal ein wenig was durchlesen.](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
Aber an sich kann man das (wie den Fork) über die Git Weboberfläche machen (von dem Branch aus für den man einen PR machen möchte).
[Wenn man den PR code austesten möchte ohne direkt zu mergen kann man sowas hier machen.](https://gist.github.com/adam-p/15413fabef6cffecd897)

### Fetch

`git fetch` ist dein freund um auf dem aktuellen Stand zu bleiben 😄 