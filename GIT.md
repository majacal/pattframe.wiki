### wichtige befehle fuer git:

um alle aenderungen zu fetchen ...

`git pull` alternativ `git pull $remote$ $branchname`

um sich den aktuellen status anzuschauen:

`git status`

um aenderungen zu committen ist folgendes zu tun:

zunaechst die files auf die buehne holen mit:

`git add <filename/filepath>`

e.g. 

`git add esa1/ esa2/ dev/`

es koennen mehrere paths und files angegeben werden ... es muss also nicht jedes file einzeln angesprochen werden.

danach committe ich die aenderungen:

`git commit -m 'short description what i done'`

ein shorthand:

`git commit -am 'durch das -am kann ich mir das add sparen er nimmt einfach alle modified files auf die buehne und commit diese'`


den lokalen commit in das remote pushen:
`git push remotename branchname`


was ist ein remote ?
das standard remote bei uns ist origin ... und entspricht dem remote github.

man kann aber beliebig viele remotes hinzufuegen. zum beispiel das git hook auf einem webserver.
warum ?

so kann ich aenderungen direkt auf einen server schieben ... und somit deployen ueber git.


was ist eine branch ?

eine branch ist ein entwicklungszweig ... sie ist eine komplette zweite version und zweigt beim erstellen einer branch von dessem head ab.

sie ist voellig unabhaengig von der ursprungs branch von der sie abzweigt.
und kann spaeter mit dieser wieder zusammengefuegt werden ... gemerged werden.