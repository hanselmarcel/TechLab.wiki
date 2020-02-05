### Raspberry Pi Installation
1. [SD Karte Formatierungstool](https://www.sdcard.org/downloads/formatter/) für Windows auf PC herunterladen und installieren.
2. SD Karte in den PC reinstecken, Tool öffnen und SD Karte mit dem Tool formatieren (alle Warnungen bestätigen).
3. [Raspian Buster mit Desktop](https://www.raspberrypi.org/downloads/raspbian/) Image Datei downloaden und entpacken.
4. [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) auf PC downloaden, intstallieren und öffnen.
5. Die Image Datei von Raspian Buster im Win32 Disk Maanger auswählen und auf "Write" drücken.
6. Die SD Karte aus dem PC nehmen und in der Raspberry stecken.
7. Bildschirm mit HDMI und Tastatur und Maus mit USB anschliessen.
8. Raspberry an Strom anschliessen.
9. Auf dem Desktop GUI alles konfigurieren und WLAN verbinden.
10 Wenn Fernverbindung gewünscht, kann man SSH in den Einstellungen unter Schnittstelle anmachen.
11. Dann per [Putty Programm](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html) vom Fernrechner sich mit der Raspberry IP verbinden (Achtung! Man muss mit Fernrechner im gleichen WLAN sein wie der Raspberry).
12. Standard User ist "pi", Passwort "raspberry" (Wenn englische Tastatur "raspberrz")

### Wechseln zwischen Desktop GUI und Command-Line
1. In den Einstellungen beim Desktop GUI kann man wählen, ob man im GUI oder in den Command-Line booten will.
2. Umgekehrt kann man in der Command-Line per Befehl "sudo raspi-config" in die Einstellungen gehen, und dort unter "Boot" Optionen den Desktop GUI Boot wieder aktivieren.
3. Per Putty Programm gelangt man immer in die Command-Line. Wenn man auch per Fernzugriff eine Desktop GUI wünscht, muss man Folgendes installieren "sudo apt-get install xrdp". Danach mit der Windows Remotedesktop Software (welche schon standardmässig in Windows installiert ist) sich beim Raspberry einloggen.

### Back Up für die SD Card
1. SD Karte in PC einstecken.
2. Starte Win Disk Imager Programm.
3. Wähle Back Up Ort.
4. Drücke "Read" (Der Back Up Prozess kann sehr lange dauern!)
5. Wenn du das Back Up irgendwann später wieder auf die SD tun willst, musst du nur im Win Disk Imager dein Back Up File auswählen und auf "write" drücken.

### Wichtige Command Line Befehle
* "clear" -> leert den Bildschirm
* "exit" -> beende die Session
* "reboot" -> neustarten
* "shutdown" -> herunterfahren
* "ls" -> Listet alle Dateien im momentanen Ordner auf (Parameter -> "-l" = langes Format; "-a" = versteckte Dateien; "-R" = zeigt Dateien in allen Unterordnern; "-d" = Informationen über den Ordner; "-t" = Sortieren der Dateien nach Bearbeitungsdatum; "-h" = Grösse der Dateien
* "cd" -> Sich in den Ordnern bewegen ("cd home/..."; "cd /" = Rootordner; "cd ~" = Home Ordner; "cd.." = Ordner oberhalb)
* "mkdir ..." -> Erstelle Ordner namens ...
* "rmdir ..." -> löscht Ordner
* "tree ~/Downloads" -> zeigt Ordnerstruktur vom Ordner Downloads
* "rm beispiel.txt" -> lösche File beispiel.txt (Parameter -> mit * = lösche alles im Ordner; "-r" = lösche auch alles in den Unterordnern; "-rf" = lösche auch alles in den Unterordnern, aber ohne Warnmeldungen)
* "sudo chown filename.txt hans" -> Wechsle Dateibesitzer zu hans (Nützlich wenn mehrere den Pi nutzen, denn nur so kann man das File dann auch bearbeiten oder löschen, wenn es eine andere Benutzer erstellt hat)
* "cp ordner/textfile.txt ordner/temp" -> Kopiere die Datei textfile.txt zum Ordner ordner/temp
* "mv" -> wie cp, aber löscht die Ursprungsdatei
* "man appname" -> Benutzerhandbuch der App appname

### Coole Tipps für den GUI Desktop
**Updates + Upgrades per GUI Desktop machen:**<br></br> 
Raspberry Zeichen, dann Einstellungen, dann Main Menu Editor -> Neues Menu -> Benennen z.Bsp. Updates und Upgrades -> Dann in diesem neuen Menu "neuer Eintrag", dort Name und Command Befehl eintragen (z. Bsp. sudo apt update) und ann check "Launch in Terminal" (um zu sehen, ob es irgendwelche Errors gibt). Danach kann man bequem über den Raspberry Menu Button eine generelles Updates machen.<br></br> 
<br></br>
**Alle Software auf Updates prüfen**<br></br> 
Wieder auf Raspberry Zeichen, dann Einstellungen, dann Add/Remove Software -> dann dort ganz links oben auf Options, und dann auf "Auf Aktualisierung überprüfen.
<br></br><br></br>
**Software deinstallieren/installieren**<br></br>
Unter Einstellungen, Add/Remove Software, wenn Haken bei Programm, dann ist es installiert, wenn nicht, dann Haken setzen und es installiert sich.
<br></br><br></br>
**Softwaremenu aufräumen**<br></br>
Unter Einstellungen, Main Menu Editor, dann je nach Wunsch Einträge löschen oder verschieben.
<br></br><br></br>
**GUI anpassen**<br></br>
Unter Einstellungen, Appearance Settings kann man Hintergrundbild ändern, Menu Bar nach unten tun, Schriftgrösse ändern, und so weiter...

### Coole Tools für den GUI Desktop
**1. Büroprogramme**<br></br>
* LibreOffice (bereits installiert) -> Writer (ähnlich Word), Calc (ähnlich Excel), Impress (ähnlich Powerpoint)
<br></br>
* Scribus (installieren über Command Line "sudo apt install scribus") -> ähnlich wie Word, aber komplexer
<br></br>
* AbiWord (installieren über Command Line "sudo apt install abiword") -> simpler und schneller als LibreOffice
<br></br>
* Leafpad (installieren über Command Line "sudo apt install leafpad") -> Texteditor ähnlich wie WordPad
<br></br>
* Texmaker (installieren über Command Line "sudo apt install texmaker") -> Latex Word Editor
<br></br>

**2. PDF Tools**<br></br>
* Qpdfview (bereits installiert) -> Standard PDF Viewer
<br></br>
* Evince (installieren über Command Line "sudo apt install evince") -> Cooler PDF Viewer
<br></br>
* Okular (installieren über Command Line "sudo apt install okular") -> Cooler PDF Viewer mit Edit Fähigkeiten
<br></br>

**3. E-Mail**<br></br>
* Thunderbird (installieren über Command Line "sudo apt install thunderbird") -> Wie Outlook
<br></br>
* Claws Mail (bereits installiert) -> Setup etwas schwierig...
<br></br>

**4. Web Browsers**<br></br>
* Chromium (bereits installiert) -> Open Source Chrome
<br></br>
* Firefox (installieren über Command Line "sudo apt install firefox") -> Firefox
<br></br>
* Vivaldi (installieren über Command Line "cd Downloads/" -> danach
"wget https://downloads.vivaldi.com/stable/vivaldi-stable_1.13.1008.34-1_armhf.deb" -> danach
"sudo apt install vivaldi-stable1.13.1008.34-1armhf.deb") -> Cooler Browser, lohnt sich
<br></br>
* Tor Browser (installieren über Command Line "sudo apt install tor") -> Tor Browser -> wenn installiert, nur über Command-Line aufrufbar -> "chromium-browser --proxy-server=socks5://localhost:9050"
<br></br>

**5. Notiz Apps**<br></br>
* GNote (installieren über Command Line "sudo apt install gnote") -> Super simple Notizen-App
<br></br>
* Zim (installieren über Command Line "sudo apt install zim") -> Desktop Wiki
<br></br>
* Cherrytree (installieren über Command Line "cd Downloads/" -> danach
"wget https://www.giuspen.com/software/cherrytree_0.38.8-0_all.deb" -> danach
"sudo apt install ./cherrytree_0.38.8-0_all.deb") -> Auch Wiki Software, aber viel moderner als Zim
<br></br>

**6. Audio/ Video**<br></br>
* Audacity (installieren über Command Line "sudo apt install audacity") -> Sound Editor (Achtung! nur auf Raspberry 4 schnell genung)
<br></br>
* Kdenlive (installieren über Command Line "sudo apt install breeze-icon-theme", danach "sudo apt install kdenlive") -> Sound Editor (Achtung! sehr rechenintensiv, sogar auf Raspberry 4 nicht schnell genung)
<br></br>
* VLC (bereits vorinstalliert) -> Videoplayer (4K Videos nur Raspberry 4)
<br></br>
* Amarok (installieren über Command Line "sudo apt install amarok") -> MP3 Player
<br></br>
* Celementine (installieren über Command Line "sudo apt install clementine") -> Wie iTunes
<br></br>

**7. Grafik**<br></br>
* Gimp (installieren über Command Line "sudo apt install gimp") -> umfangreiches Grafikprogramm
<br></br>
* Inkscape (installieren über Command Line "sudo apt install inkscape") -> für Vektorgrafiken (SVG)
<br></br>

**8. File Management**<br></br>
* FileZilla (installieren über Command Line "sudo apt install filezilla") -> für FTP Manager
<br></br>
* Deluge (installieren über Command Line "sudo apt install deluge") -> BitTorrent
<br></br>

### Coole Tools für die Command Line
**1. Command Line Helper**<br></br>
* Tmux (installieren "sudo apt install tmux" -> run "tmux"; help "man tmux", config "~/.tmux.conf" -> Wichtige Tastenkombination CTRL+B %, CTRL+B ") -> Mehrere Fenster
<br></br>
* Terminator (installieren "sudo apt install terminator" -> run "tmux"; help "man tmux", config "~/.tmux.conf") -> Ersatz für Linux Terminal
<br></br>
* Ranger (installieren "sudo apt install ranger" -> run "ranger"; help "man ranger", config "~/.config/ranger/") -> Datei Manager
<br></br>

**2. Datei Editoren**<br></br>
* Nano (ist schon installiert -> run "nano filename"; help "man nano", config "~/.nanrc") -> Dateien editieren
<br></br>
* Vim (installieren "sudo apt install vim" -> run "vim filename"; help "man vim", config "~/.vmrc") -> Texteditor
<br></br>
* Emacs (installieren "sudo apt install emacs25" -> run "emacs filename"; help "man emacs", config "~/.emacs") -> Texteditor
<br></br>
* WordGrinder (installieren "sudo apt install wordgrinder" -> run "wordgrinder"; help "man wordgrinder", config "~/.wordgrinder.lua") -> Dateieditor eher wie WordPad
<br></br>

**3. E-Mail**<br></br>
* Mutt (installieren "sudo apt install mutt" -> run "mutt"; help "man mutt", config "~/.muttrc") -> E-Mail Client (speichert Passwörter aber in einem File in Klartext!)
<br></br>
* Alpine (installieren "sudo apt install alpine" -> run "alpine"; help "man alpine", config "~/.pinerc") -> E-Mail Client (speichert Passwörter encrypted), ist aber etwas schwieriger zu bedienen als Mutt
<br></br>

**4. "Eine Art" Office Apps**<br></br>
* SC (installieren "sudo apt install sc" -> run "sc"; help "man sc", config "~/.scrc") -> Wie Excel in Command Line
<br></br>
* Vimdeck (installieren "sudo apt install vimdeck" -> run "vimdeck"; help "vimdeck", config -> keine) -> Präsentationen erstellen in Textformat, nachher mit Vim Editor oder MDP öffnen
<br></br>
* MDP (installieren "sudo apt install mdp" -> run "mdp"; help "man mdp", config -> keine) -> öffnet Markdown Präsentationen, die man zum Beispiel in Vindeck erstellt hat, man kann dann diese Präsentationen noch schön gestalten in MDP








