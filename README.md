# ProxyPilot

[English version below](#english)

ProxyPilot holt Residential-Proxies bei deinem Anbieter, misst ihre Antwortzeiten und schreibt die schnellsten in
die Datei `good.txt`. Nach jedem IP-Wechsel misst es neu. Auf Wunsch überträgt es die Liste automatisch in eine
Proxy-Liste der ProDealz App.

Hier liegen die fertigen Versionen für Windows und macOS. Der Quellcode ist privat.

## Anbieter

| Anbieter | Login | API |
| --- | :---: | :---: |
| [ArcProxies](https://dashboard.arcproxies.io) | ✅ | ✅ |
| [ByteProxies](https://dash.byteproxies.io) | ✅ | ❌ |
| [IPCove](https://app.ipcove.com) | ✅ | ❌ |
| [VisionNetworks](https://dashboard.visionnetworks.io) | ✅ | ❌ |

Login heißt: E-Mail und Passwort wie im Dashboard des Anbieters. Bei VisionNetworks reicht ein Login über Google
oder Discord nicht, dort brauchst du ein Passwort. Mehrere Anbieter lassen sich kombinieren, sie teilen sich dann
die Anzahl der Proxies. Bei ByteProxies und IPCove kannst du mehrere Länder auswählen.

## Download

Die neueste Version steht unter [Releases](https://github.com/TDCroPower/ProxyPilot-Releases/releases/latest).

| System | Datei | Voraussetzung |
| --- | --- | --- |
| Windows | `ProxyPilot.exe` oder `ProxyPilot_v….zip` (EXE mit Anleitung) | Windows 10 oder 11, 64 Bit |
| macOS | `ProxyPilot-macOS.zip` | Mac mit Apple-Chip (M1 oder neuer) |

Python oder eine Installation ist nicht nötig. Für die EXE und das macOS-ZIP liegt je eine `.sha256` mit der
Prüfsumme dabei.

## Einrichten

Windows: Lege `ProxyPilot.exe` in einen eigenen Ordner, zum Beispiel `Dokumente\ProxyPilot`, aber nicht unter
`C:\Programme`. ProxyPilot legt daneben den Ordner `proxies` an. Weil die EXE nicht signiert ist, meldet Windows
beim ersten Start eventuell „Der Computer wurde durch Windows geschützt“. Dann auf „Weitere Informationen“ und
„Trotzdem ausführen“ klicken.

macOS: ZIP entpacken, `ProxyPilot.app` in den Ordner „Programme“ ziehen und erst dort öffnen, sonst kann sich die
App nicht selbst aktualisieren. Beim ersten Öffnen meldet macOS, dass die App nicht geprüft ist. Dann unter
Systemeinstellungen, „Datenschutz & Sicherheit“, bei „ProxyPilot.app wurde blockiert“ auf „Dennoch öffnen“
klicken. Für die Übertragung nach ProDealz braucht ProxyPilot einmal die Freigabe unter „Gerätesteuerung und
Datenzugriff“ (auf älteren macOS-Versionen „Bedienungshilfen“).

Danach in ProxyPilot oben rechts auf das Zahnrad klicken, unter „Anbieter“ den eigenen Anbieter hinzufügen und
die Zugangsdaten eintragen. Wer ProDealz nutzt, trägt unter „Ergebnis & ProDealz“ den Namen der Proxy-Liste ein.
Die übrigen Werte passen für den Anfang.

## Was ProxyPilot macht

1. Es holt einmal eine Liste mit Proxies beim Anbieter (Standard 100).
2. Jeder Proxy ruft eine Test-Domain ab. Die schnellsten mit gültiger Antwort kommen in `good.txt` (Standard 30).
3. Bis zum nächsten IP-Wechsel (Standard 30 Minuten) ruht es ohne Abfragen.
4. Danach prüft ein einzelner Proxy, ob seine IP gewechselt hat. Sobald das passiert, folgt der nächste Test mit
   derselben Liste.
5. Proxies, die zu oft eine schlechte IP bekommen (keine gültige Antwort oder sehr langsam), ersetzt es vor dem
   nächsten Test durch frische vom selben Anbieter. Die Grenze ist einstellbar. Länder mit auffällig vielen
   schlechten IPs meldet es im Hauptfenster.

Gespeicherte Listen und Log-Zeilen löscht ProxyPilot nach 7 Tagen, auch diese Frist ist einstellbar.

Ein Zeitplan beschränkt den Ablauf auf bestimmte Uhrzeiten und Wochentage. Die Oberfläche gibt es auf Deutsch und Englisch.

## Anleitung

Die vollständige Anleitung öffnet sich im Programm mit dem Fragezeichen oben rechts (Windows auch mit F1). Im
Windows-ZIP liegt sie außerdem als `Anleitung.txt`.

## Updates

ProxyPilot sucht beim Start und danach alle drei Stunden nach einer neuen Version, lädt sie und startet neu.
Läuft gerade ein Ablauf, wartet es damit auf die nächste Ruhephase und macht danach weiter. In den
Einstellungen unter „Updates“ lässt sich das auf einen Hinweis beschränken.
Was sich in jeder Version geändert hat, steht bei den [Releases](https://github.com/TDCroPower/ProxyPilot-Releases/releases).

## Daten und Kosten

Einstellungen liegen im Benutzerprofil (Windows `%APPDATA%\ProxyPilot`, macOS
`~/Library/Application Support/ProxyPilot`). Passwörter und API-Token speichert ProxyPilot verschlüsselt in
der Windows-Anmeldeinformationsverwaltung bzw. im macOS-Schlüsselbund, nie im Log. ProxyPilot verbindet sich
nur mit den gewählten Anbietern, der Test-Domain, api.ipify.org (IP-Prüfung) und GitHub für Updates.

Die Dateien im Ordner `proxies` enthalten die Zugangsdaten deiner Proxies. Gib sie nicht weiter.

Die Anbieter rechnen nach Datenvolumen ab. Ein Test kostet etwa 8 KB je Proxy, bei 100 Proxies also rund
0,8 MB. Bei 30 Minuten IP-Wechsel sind das knapp 2 MB pro Stunde.

<a id="english"></a>

## English

ProxyPilot fetches residential proxies from your provider, measures their response times and writes the fastest
ones to `good.txt`. It measures again after every IP change and can transfer the list to a proxy list in the
ProDealz app.

| Provider | Login | API |
| --- | :---: | :---: |
| [ArcProxies](https://dashboard.arcproxies.io) | ✅ | ✅ |
| [ByteProxies](https://dash.byteproxies.io) | ✅ | ❌ |
| [IPCove](https://app.ipcove.com) | ✅ | ❌ |
| [VisionNetworks](https://dashboard.visionnetworks.io) | ✅ | ❌ |

Login means the email and password you use in the provider's dashboard. For VisionNetworks, signing in with Google or
Discord is not enough, you need a password there. Several providers can be combined and then share the number of
proxies. With ByteProxies and IPCove you can select several countries.

Proxies that get a bad IP too often (no valid response or very slow) are replaced by fresh ones from the same
provider. Saved lists and log lines are deleted after 7 days. Both limits can be changed in the settings.

Download the latest version from [Releases](https://github.com/TDCroPower/ProxyPilot-Releases/releases/latest):
`ProxyPilot.exe` or the ZIP for Windows 10/11 (64-bit), `ProxyPilot-macOS.zip` for Macs with Apple silicon.
No installation is needed. On Windows, put the EXE in its own folder (not under `C:\Program Files`). On macOS,
move `ProxyPilot.app` to Applications before opening it and allow it once under System Settings, “Privacy &
Security”.

Then click the gear at the top right, add your provider under “Providers” and enter your credentials. The full
guide opens with the question mark in the app; switch the language under “Display”. ProxyPilot updates itself.
Providers charge by data: a test costs about 8 KB per proxy.
