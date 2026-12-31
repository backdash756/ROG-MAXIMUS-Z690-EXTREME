# Entwicklungsauftrag 2 · NullMoth – VideoToolbox mit FFmpeg auf der RTX 5080

## 084 · NVENC auf GB203

Tahoe 25G450, RTX 5080, Custom 3.4.1, Build d987d81e, Tag custom-accepted/3.4.1-084. Der 32. Pflichtpatch `NM-NVENC-USERD-READBACK` liest in beiden geprüften Encoderbibliotheken GPPut nach der Speicherbarriere vor der GPU-Benachrichtigung zurück. Der Build prüft Eingangsdateien, Instruktionsfolge, signierte Ergebnisse und die Releaseentscheidung. Neue Anbieterstände benötigen eine erneute Prüfung. 30 Hosttests bestanden, 98 Paketdateien verifiziert. Nur das signierte NVMTLDriver-Bundle wurde atomar ersetzt. Rückweg über das vollständige geprüfte Bundle 083. Kexts, EFI, BUG-001 und die HEVC-Decoderkorrektur bleiben erhalten.

| Probe | AVC | HEVC |
|---|---|---|
| Originalanbieter, bewegtes 720p-Testbild, 30 fps | Timeout nach 1.091 Bildern | Timeout nach 384 Bildern |
| Gleicher Vergleichsclient mit korrigierten Anbietern | 4.500/4.500 | 4.500/4.500 |
| Installiert, privater FFmpeg-9.0.2-Client, Hardwarepflicht, 720p, Exit 0 | 4.500, min. SSIM 0,998270 | 4.500, min. SSIM 0,998351 |
| Privater Client, 720p und UHD, Hardwarewert 1, Sitzungsabfrage 0, Exit 0 | je 8/8 | je 8/8 |
| Striktes hwdownload nach NV12, Hardwarewert 1, Exit 0 | IDR roh und MP4 identisch, 300/300 mit Referenzbildern | 5/5 |
| Standard-FFmpeg 9.0.2, libavcodec 63.1.102, Kaltstart 720p | Create −12908, Exit 187 | Create −12908, Exit 187 |

Die fertigen Testdateien wurden vollständig dekodiert und auf Bildinhalt und Zeitstempel geprüft. Die Abnahme gilt für die NVENC-Übermittlung. Keine erneute System-, Player-, Wake- oder Dualboot-Abnahme.

**Registrierung.** Der Konstruktor in NVMTLDevice.m ist auf Decoderdienste begrenzt. Die Encoderregistrierung erfolgt bei Geräteinitialisierung. Beim beobachteten kalten AVC-Aufruf war das Plugin vor dem Fehler nicht geladen. Der HEVC-Lauf zeigte NVRM-Ausgaben, die keine erfolgreiche Codec-Registrierung belegen. Eine vorgezogene Encoderliste im privaten Client genügte zur Initialisierung. Dieser Befund belegt keine allgemeine Lösung innerhalb des Plugins.

**Zweite Instanz.** Mit und ohne InstanceLimit 1 lieferte die separate Anbieterabfrage vor und nach Sitzungsbelegung 65 AVC- bzw. 64 HEVC-Schlüssel, während der Sitzung −12908. Der private Client nutzt bei Hardwarepflicht und bestätigter Anbieter-ID com.nvmtl.videoencoder.avc.nvenc bzw. com.nvmtl.videoencoder.hevc.nvenc direkt VTSessionCopySupportedPropertyDictionary und prüft AverageBitRate. Beide Codecs lieferten bei avcodec_open2 zuerst 0, parallel −542398533 (VT −12908), danach 5/5 Pakete aus der ersten Sitzung und nach Freigabe erneut 0 und 5/5. Die Sperre bleibt aktiv. Für HEVC-Decode fordert der Client Hardware explizit an. Die Standardinstallation bleibt unverändert. Eine vollständige Standardanbindung ist offen.

### Nachprüfung zu 084 · Standard-FFmpeg 9.0.2 auf 25G450

Der AVC-Referenzstream scheiterte ohne Vorfilter mit Exit 178. Mit dem eingebauten Filter scale_vt in Standardgröße lieferte derselbe Aufruf 300/300 Bilder mit Exit 0. Der Filter erzeugt beim Initialisieren eine VTPixelTransferSession. Der Test benötigt weder CoreImage noch eine Sonderumgebung.

```bash
ffmpeg -nostdin -loglevel verbose -xerror -hwaccel videotoolbox \
  -hwaccel_output_format videotoolbox_vld -i refs.mp4 \
  -vf scale_vt,hwdownload,format=nv12 -f framemd5 refs.md5
```

Mit explizitem scale_vt=1280:720 kamen auch das rohe AVC-IDR, sein MP4-Gegenstück, 300 AVC-Referenzbilder und fünf HEVC-Bilder fehlerfrei an. Sämtliche NV12-Bildprüfsummen stimmen mit dem strikten Client aus 084 überein. FFmpeg fordert für AVC Hardware an. Bei HEVC erlaubt der Standardcode Software, daher bleibt der Hardwarebeleg auf den strikten Client begrenzt.

Bei 720p-Encoding mit Hardwarepflicht erreichten hwupload und scale_vt oder zwei gegenläufige transpose_vt-Filter jeweils die Eigenschaftsabfrage. AVC und HEVC brachen dort mit −12908 und Exit 187 ab. Die frühere Initialisierung allein genügt somit nicht.

Native Gegenprobe in vier frischen Prozessen nach VTPixelTransferSessionCreate, je Codec bei 720p und UHD. Anbieter-ID vor und während der Sitzung identisch, Create 0, Hardwarewert 1. VTSessionCopySupportedPropertyDictionary lieferte Status 0 und laut CFEqual das vollständige identische Dictionary der vorab ausgeführten Anbieterabfrage, einschließlich AverageBitRate (AVC 65, HEVC 64 Schlüssel). Die separate Anbieterabfrage bei belegter Sitzung scheiterte viermal mit −12908. FFmpeg 9.0.2 ruft diese Funktion nach Create ohne wählbare Alternative auf und gibt bei Fehler AVERROR_EXTERNAL zurück. Die Sitzungsabfrage ist für diese Fälle bestätigt. Eine sichere zweite Hardwareinstanz ist weiterhin unbelegt. Kein neuer Treiberpatch.

## 083 · HEVC-Timeout korrigiert und installiert · 30.12.2026

**RTX 5080, Tahoe 25G450, Custom 3.4.1.** Der neue Pflichtpatch `NM-HEVC-USERD-READBACK` liest den aktualisierten GPPut-Wert vor der GPU-Benachrichtigung zurück. Das signierte NVMTLDriver-Bundle wurde atomar ersetzt. Keine Änderung an Kexts, Startsammlung, EFI oder Standard-FFmpeg.

Im direkten Vergleich brach der ursprüngliche HEVC-Decoder nach 1.377 Bildern mit Timeout ab. Der korrigierte Decoder lieferte 9.000/9.000 Bilder ohne Begrenzung der Zuführrate. Nach Installation über die reguläre Anbieterwahl im strikten Testclient erneut 9.000/9.000 Bilder in 720p und 8/8 in UHD. Hardwarewert 1 und bitgleiche NV12-Referenzen. Die Langprobe wiederholt den bewegten 900-Bild-Stream zehnmal. Metal-Blit und natives AVC bestanden. Keine erneute Vollabnahme der übrigen Plattformfunktionen.

**Standard-FFmpeg bleibt offen.** Die Geräteoption videotoolbox initialisiert beim kalten AVC-Encoding das Plugin nicht rechtzeitig. Die vorgezogene Encoderliste ermöglicht die erste Sitzung, aber die separate Eigenschaftssuche versucht eine zweite Sitzung zu öffnen. Beide Anbieter lehnen die bereits belegte Engine ab. Standard-HEVC liefert 5/5 Bilder ohne positiven Hardwarebeleg.

[NullMoth-Abnahme 083 und Rückweg](https://github.com/backdash756/nvidia-macos-driver/blob/custom-accepted/3.4.1-083/custom/regression.md#083--hevc-auf-gb203) · [31 Pflichtpatches](https://github.com/backdash756/nvidia-macos-driver/blob/custom-accepted/3.4.1-083/custom/patches.json) · 29 Hosttests und 98 Paketdateien geprüft.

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
