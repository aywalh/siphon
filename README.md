<p align="center">
  <img src="assets/banner.png" alt="Siphon: save any video, audio or image from any site" width="100%">
</p>

<p align="center">
  <a href="https://github.com/aywalh/siphon/releases/latest"><img src="https://img.shields.io/github/v/release/aywalh/siphon?style=for-the-badge&color=007AFF&label=latest" alt="latest release"></a>
  <a href="https://github.com/aywalh/siphon/releases"><img src="https://img.shields.io/github/downloads/aywalh/siphon/total?style=for-the-badge&color=34C759" alt="downloads"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1d1d1f?style=for-the-badge&logo=windows" alt="Windows 10 / 11">
  <img src="https://img.shields.io/badge/Linux-1d1d1f?style=for-the-badge&logo=linux&logoColor=white" alt="Linux">
  <img src="https://img.shields.io/badge/Brave%20%C2%B7%20Chrome%20%C2%B7%20Edge%20%C2%B7%20Opera-1d1d1f?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Brave, Chrome, Edge, Opera">
</p>

<h3 align="center">
  Videos, Musik und Bilder von jeder Seite speichern – mit einem Klick, direkt auf deinem PC.<br>
  <a href="https://github.com/aywalh/siphon/releases/latest/download/Siphon.zip">⬇️ Siphon.zip herunterladen</a>
</h3>

---

## ✨ Was Siphon kann

- 🎬 **Videos** in bis zu 4K. YouTube, TikTok, Instagram, Pinterest, X, Reddit, Twitch, Vimeo, Facebook und über 1800 weitere Seiten.
- ✂️ **Nur ein Teil:** Aus einem langen Video nur die Minuten laden, die du brauchst, auf die Sekunde genau. Geht auch bei Audio.
- 🎵 **Audio als MP3** mit Cover und Titel. Ideal für Musik, Podcasts, SoundCloud und Bandcamp.
- 🖼️ **Bilder** in der größten Auflösung, die eine Seite hat. Ein Klick wählt aus, dann **Save**, **Copy** oder **Drag**.
- 📋 **Copy & Drag:** Fertige Downloads mit **Copy** kopieren und mit Strg+V einfügen. Oder Bild bzw. Titel einfach direkt aus dem Popup in Discord, einen Chat oder einen Ordner ziehen.
- 👀 **Vorschau:** Videos auf der Seite und deine Downloads zeigen ein Vorschaubild. Beim Drüberfahren läuft eine große Vorschau, ohne Ton.
- 🐦 **X / Twitter:** Zwei Knöpfe oben rechts an jedem Post, im Look von X. **↓** speichert Video oder Fotos, die **📷 Kamera** macht einen Screenshot vom ganzen Post, egal wie lang. „Mehr anzeigen“ klappt Siphon dafür selbst auf, das Bild landet direkt in der Zwischenablage.
- 📸 **TikTok-Fotoposts** werden zu einem Video mit Ton.
- 🖱️ **Rechtsklick** auf ein Video, Bild oder Audio → *Siphon this …*. Das Popup brauchst du dafür nicht.
- 📡 **Auch auf Seiten, die niemand kennt:** Siphon findet Videos, die als Stream laufen oder in einem eingebetteten Player stecken, zum Beispiel in Discord-Quests.
- 🔁 **Wiederholt von selbst:** Bricht ein Download ab, versucht Siphon es automatisch noch mal.
- 🔐 **Private Inhalte**, die du selbst sehen darfst, zum Beispiel Videos mit Altersgrenze. Dafür nutzt Siphon deinen Login aus dem Browser.
- 🔄 **Updates mit einem Klick** direkt im Popup.

## 🖥️ So sieht es aus

<p align="center">
  <img src="assets/popup.png" alt="Siphon Popup: Video" width="260">&nbsp;
  <img src="assets/images.png" alt="Siphon Popup: Bilder auswählen" width="260">&nbsp;
  <img src="assets/downloads.png" alt="Siphon Popup: Downloads" width="260">
</p>

Öffne eine Seite mit einem Video und klick auf das Siphon-Symbol. Dann wählst du **Video**, **Audio** oder **Images**, stellst die Qualität ein und klickst auf **Save**. Fertig.

**Nur ein Teil:** **Only a part** anklicken und Anfang und Ende wählen, mit dem Regler, als Zeit eingetippt oder mit **Now** genau an der Stelle, an der das Video gerade steht. Der Knopf zeigt dann, wie lang der Teil wird. Dafür muss die Länge des Videos bekannt sein, bei Livestreams und ganzen Playlists gibt es die Auswahl nicht.

Im Tab **⬇** siehst du deine Downloads. Von dort kopierst du sie mit **Copy** oder ziehst sie direkt raus. Mehrere auf einmal: die Kreise neben **Copy** anklicken und eine davon ziehen.

Die Dateien landen in **`Downloads\Siphon`**.

## 📦 Installation (einmalig, ca. 3 Minuten)

1. **[Siphon.zip herunterladen](https://github.com/aywalh/siphon/releases/latest/download/Siphon.zip)** und entpacken.
   Leg den Ordner an einen festen Platz, zum Beispiel `Dokumente\Siphon`. Er bleibt dort, denn der Browser lädt Siphon direkt aus diesem Ordner.
2. Im Ordner **`Siphon Setup.exe`** doppelklicken. Es öffnet sich ein Fenster:
   - **Links** läuft ein 30-Sekunden-Video, das jeden Klick zeigt. Erst ohne Ton; mit dem ▶ in der Mitte startet es von vorn mit Ton.
   - **Rechts** auf **Install** klicken. Siphon richtet alles ein, was fehlt: Python, ffmpeg, yt-dlp, gallery-dl und deno.
3. Fertig? Dann erscheinen rechts Kacheln für jeden Browser auf deinem PC (Brave, Chrome, Edge, Opera, Vivaldi).
   Ein Klick öffnet direkt die Erweiterungsseite des Browsers und kopiert den richtigen Ordnerpfad. Dort den **Entwicklermodus** einschalten, auf **Entpackte Erweiterung laden** klicken, **Strg+V** drücken und **Ordner auswählen**.
4. Siphon in der Symbolleiste anpinnen (🧩 → 📌), das Popup öffnen und auf **Start Siphon** klicken.

<p align="center"><img src="assets/setup.png" alt="Das Installations-Fenster: links das Video, rechts die Installation" width="100%"></p>

<details>
<summary>Kein Fenster? So geht es von Hand</summary>

Im Ordner `Siphon\helper` die Datei `install.bat` doppelklicken. Sie macht dasselbe in einem Konsolenfenster. Die Erweiterungsseite findest du unter `brave://extensions`, `chrome://extensions`, `edge://extensions` oder `opera://extensions`.

</details>

> [!TIP]
> Windows SmartScreen meldet „Der Computer wurde durch Windows geschützt“? Klick auf **Weitere Informationen** und dann auf **Trotzdem ausführen**. Das kommt, weil `Siphon Setup.exe` (noch) nicht signiert ist.

## 🐧 Linux

Siphon läuft dort genauso, nur das Setup ist ein Skript statt eines Fensters.

1. **[Siphon.zip herunterladen](https://github.com/aywalh/siphon/releases/latest/download/Siphon.zip)** und entpacken. Den Ordner an einem festen Platz lassen.
2. Setup starten: Rechtsklick auf **`Siphon Setup.sh`** → **Als Programm ausführen**. Oder im Terminal: `bash ~/Downloads/Siphon/"Siphon Setup.sh"`
3. Das Setup holt, was fehlt, und fragt vorher:
   - Python und ffmpeg über die Paketverwaltung (apt, dnf, pacman oder zypper). Dafür fragt es nach deinem Passwort.
   - yt-dlp, gallery-dl und deno landen in einem eigenen Ordner (`~/.local/share/siphon`), dein System-Python bleibt unberührt.
4. Am Ende ist der Ordnerpfad schon kopiert. Im Browser `chrome://extensions` öffnen (oder `edge://`, `brave://`, `opera://`, `vivaldi://extensions`), **Entwicklermodus** an, **Entpackte Erweiterung laden**, dann **Strg+L**, einfügen und auswählen.
5. Siphon anpinnen, Popup öffnen, **Start Siphon**.

Die Downloads landen in `~/Downloads/Siphon Downloads`, wenn Siphon selbst in `~/Downloads/Siphon` liegt, sonst in `~/Downloads/Siphon`.

> [!NOTE]
> Browser als **Flatpak** oder **Snap** (z. B. Chromium aus dem Snap Store) dürfen keine Programme außerhalb ihrer Sandbox starten. Dort funktioniert **Start Siphon** nicht. Nimm die Version direkt vom Hersteller (`.deb`/`.rpm`) oder starte den Helper von Hand: `~/.local/share/siphon/venv/bin/python ~/Downloads/Siphon/helper/siphon.py`.
> Ziehen aus dem Popup gibt es bisher nur unter Windows. **Copy** geht unter Linux mit `wl-clipboard` oder `xclip`.

## 🦊 Firefox und LibreWolf

Das Setup ist dasselbe: **`Siphon Setup.exe`** ausführen und **Install** klicken. Danach erscheinen auch Kacheln für Firefox und LibreWolf. Die Firefox-Version steckt im Ordner **`Siphon\firefox`**.

- **Zum Ausprobieren (jeder Firefox):** Kachel anklicken, es öffnet sich `about:debugging`. Dort **Temporäres Add-on laden** und die Datei `Siphon\firefox\manifest.json` auswählen. Firefox vergisst so geladene Add-ons beim Neustart.
- **Dauerhaft in LibreWolf, Firefox ESR, Developer Edition oder Nightly:** In `about:config` den Wert `xpinstall.signatures.required` auf `false` setzen. Dann **[Siphon-Firefox.xpi](https://github.com/aywalh/siphon/releases/latest/download/Siphon-Firefox.xpi)** herunterladen und in `about:addons` über ⚙ → **Add-on aus Datei installieren** auswählen.
- **Dauerhaft im normalen Firefox:** Der installiert nur von Mozilla signierte Add-ons. Bis Siphon dort signiert ist, bleibt nur der temporäre Weg.

Nach dem Laden das Siphon-Symbol anklicken und **Start Siphon** drücken, genau wie in Chrome.

## 🔄 Updates

<p align="center"><img src="assets/update.png" alt="Update im Popup" width="372"></p>

Gibt es eine neue Version, zeigt das Popup oben **Update**. Ein Klick genügt: Siphon lädt die neue Version von hier, prüft sie und ersetzt die alten Dateien. Dabei bringt es auch yt-dlp & Co. auf den neuesten Stand und startet sich neu.

Hast du die Dateien selbst durch eine neuere Version ersetzt, lädt Siphon sie in Chrome, Brave, Edge und Opera beim nächsten Öffnen des Popups von allein. Das Popup geht dabei einmal kurz zu.

Laufende Downloads lass vorher fertig werden. Deine Einstellungen und deine Dateien bleiben erhalten.

## 🛟 Wenn etwas nicht geht

| Problem | Lösung |
|---|---|
| Popup zeigt **Siphon is off** | Auf **Start Siphon** klicken. Klappt das nicht, `Siphon Setup.exe` nochmal ausführen. |
| Eine Seite wird nicht erkannt | Seite neu laden (F5) und es nochmal versuchen. Oder Rechtsklick direkt aufs Video → *Siphon this video*. |
| YouTube / TikTok geht plötzlich nicht mehr | Das liegt meistens an einer Änderung auf der Seite. Auf ein Update warten oder `Siphon Setup.exe` nochmal ausführen, das holt das neueste yt-dlp. |
| Privates Video geht nicht | Im Popup **Use my login** einschalten und auf der Seite eingeloggt sein. |
| Status zeigt **no ffmpeg** | `Siphon Setup.exe` nochmal ausführen und den Browser einmal neu starten. |
| Ordner verschoben | `Siphon Setup.exe` im neuen Ordner ausführen und die Erweiterung neu laden. |
| Symbol zeigt rotes **!** nach Rechtsklick | Dort wurde nichts gefunden, oder Siphon ist aus. Starte das Video neu und versuch es noch mal, während es läuft. |
| Netflix, Disney+ und Co. gehen nicht | Diese Videos sind kopiergeschützt (DRM). Siphon kann sie nicht speichern. |

## 🔒 Privatsphäre

- Alles läuft **auf deinem PC**. Es gibt keinen Account, keinen Server und kein Tracking.
- Der Helfer hört nur auf `127.0.0.1` und nimmt nur Anfragen von Browser-Erweiterungen an.
- **Use my login** reicht die Cookies der aktuellen Seite nur an den lokalen Helfer weiter. Er löscht sie nach dem Download wieder.
- Schlägt ein Download fehl, merkt sich Siphon Link und Grund in einer kleinen Datei auf deinem PC (`errors.log`, höchstens 100 Einträge, unter Windows in `%LOCALAPPDATA%\Siphon`). Sie wird nirgendwohin geschickt.
- Ins Internet geht nur die Anfrage an die Seite, von der du lädst. Dazu kommt höchstens einmal pro Stunde eine Abfrage an GitHub, ob es ein Update gibt. Einmal am Tag schaut Siphon bei PyPI nach einem neueren yt-dlp, das ab dem nächsten Start benutzt wird.

## 🗑️ Deinstallieren

1. Die Erweiterung auf der Erweiterungsseite deines Browsers entfernen.
2. Im Ordner `Siphon\helper` in der Adresszeile `cmd` eingeben und dann ausführen:
   ```bat
   py register.py --remove
   ```
3. Den Siphon-Ordner löschen.

---

<sub>Dieses Repository enthält nur die Downloads, der Quellcode wird hier nicht veröffentlicht. Siphon nutzt <a href="https://github.com/yt-dlp/yt-dlp">yt-dlp</a>, <a href="https://github.com/mikf/gallery-dl">gallery-dl</a> und <a href="https://ffmpeg.org">ffmpeg</a>. Lade nur Inhalte herunter, die du speichern darfst: Viele Plattformen verbieten das in ihren Nutzungsbedingungen, und die Rechtslage ist je nach Land unterschiedlich.</sub>
