# Entwicklungsauftrag 2 · NullMoth – VideoToolbox mit FFmpeg auf der RTX 5080

## 082 · Hardwarebefund vom 30.12.2026

**Standard-FFmpeg bleibt offen.** Getestet auf RTX 5080 GB203, Tahoe 25G450, NullMoth Custom 3.4.1, FFmpeg 9.0.2 und libavcodec 63.1.102. Kein Treibertausch, keine Änderung an EFI oder Startsammlung.

| Prüfung | Standard | Isolierter Vergleichsclient |
|---|---|---|
| AVC und HEVC, 720p und UHD | viermal Create −12908 | viermal 8/8 Hardwarebilder, vollständiger Decode mit Zeitstempel- und Inhaltsprüfung |
| AVC und HEVC, je 900 Bilder in 720p | zweimal Create −12908 | zweimal 900/900 beim Encoding |
| AVC roh, MP4 ohne Discard, Referenzstream | keine strikte Ausgabe | 1/1, 1/1 und 300/300 mit Hardwarebestätigung |
| HEVC Main | 5/5 ohne Hardwarebeleg | mit Hardwarepflicht 5/5 in 720p und 8/8 in UHD |

Beim kalten AVC-Encoding lädt der Client bis zum Fehler kein NullMoth-Plugin. Nach Geräteinitialisierung gelingt die separate Anbietersuche vor Create und nach Invalidate, während der Sitzung scheitert sie mit −12908. Die Sitzungsabfrage funktioniert. Die private Variante ist kein Ersatz für die ausstehende Abnahme mit unverändertem FFmpeg.

Die strikte HEVC-UHD-Schleife liefert 900/900 Bilder. Bei bewegtem 720p-Material brach der ungebremste Hardwaredecode nach 515 Bildern mit nvd265-Timeout und VT −12909 ab. Mit zweifacher Echtzeit-Zuführung stimmen alle 900 NV12-Bilder mit der Softwarekontrolle überein. Keine allgemeine Langzeitfreigabe. Beim Einzelbild-MP4 muss die Kontrolle tatsächlich ein Bild liefern. Beim Remux verhinderte die Option `-use_editlist 0` die Discard-Markierung.

[NullMoth-Befunde und Regressionstest](https://github.com/backdash756/nvidia-macos-driver/blob/79cc2c5bd909b5dba9a0584772e1bf16feff24f3/custom/regression.md). Die 30 Pflichtpatches bleiben unverändert. Eine zusätzliche Pflichtintegration erfordert eine bestandene Standardabnahme.
