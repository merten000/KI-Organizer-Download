# KI-Organizer – Drittanbieter-Komponenten und Lizenzhinweise

Diese Datei wurde beim Bau des Installers aus der Build-Umgebung erzeugt. Sie nennt die in der Windows-Auslieferung
mitgelieferten Komponenten, die dabei ermittelte Version und die mitgelieferten Lizenztexte im Original (unverändert
aus der Installation des jeweiligen Werkzeugs bzw. aus packaging/licenses nach SHA-256-Prüfung kopiert). Es werden keine
Lizenzaussagen ergänzt.

## Ermittelte Versionen (Build-Umgebung)

- Python: 3.14.10
- PyInstaller: 6.22.3
- Tcl/Tk: 9.0
- OpenSSL: OpenSSL 3.5.9 29 Sep 2026
- zlib-ng (Python-Laufzeit): 1.3.1.zlib-ng

## Mitgelieferte Lizenztexte (Ordner licenses)

- PyInstaller: LICENSE-PyInstaller.txt
- Python: LICENSE-Python.txt
- Tcl: LICENSE-Tcl.txt
- Tk: LICENSE-Tk.txt
- OpenSSL: LICENSE-OpenSSL.txt
- libffi: LICENSE-libffi.txt
- zlib (zlib1.dll, 1.3.2): LICENSE-zlib.txt
- zlib-ng (in python314.dll): LICENSE-zlib-ng.md
- bzip2: LICENSE-bzip2.txt
- mpdecimal: LICENSE-mpdecimal.txt
- Zstandard (BSD-Lizenz): LICENSE-Zstandard-BSD.txt
- FFmpeg (GNU LGPL v3): LICENSE-FFmpeg-LGPL-3.0.txt
- FFmpeg-Build-Konfiguration: LICENSE-FFmpeg-Build-Konfiguration.txt
- FFmpeg-Quellcode-Hinweis: FFmpeg-Quellcode-Hinweis.txt
- FFmpeg-Bibliotheken: 91 Bibliotheken mit 118 Lizenzdateien im Ordner ffmpeg-bibliotheken (Übersicht FFmpeg-Bibliotheken.txt)

## Herkunft der unverändert übernommenen Original-Lizenztexte (Quelle, Version, Datei, SHA-256)

- OpenSSL: LICENSE-OpenSSL.txt aus OpenSSL 3.5.9, https://github.com/openssl/openssl, Tag openssl-3.5.9, Datei LICENSE.txt (Apache License 2.0); SHA-256 7d5450cb2d142651b8afa315b5f238efc805dad827d91ba367d8516bc9d49e7a
- libffi: LICENSE-libffi.txt aus libffi 3.4.4, https://github.com/python/cpython-source-deps, Tag libffi-3.4.4, Datei LICENSE; SHA-256 2c9c2acb9743e6b007b91350475308aee44691d96aa20eacef8e199988c8c388
- zlib (zlib1.dll, 1.3.2): LICENSE-zlib.txt aus zlib 1.3.2, https://github.com/madler/zlib, Tag v1.3.2, Datei LICENSE; SHA-256 e32ff4e00d9d94930537635291da39e7e612703334bf6fde8c7f1686fe8a45a2
- zlib-ng (in python314.dll): LICENSE-zlib-ng.md aus zlib-ng 2.2.4, https://github.com/python/cpython-source-deps, Tag zlib-ng-2.2.4, Datei LICENSE.md; SHA-256 6c9f0d975b41afaa34d22f55bb8986ce69e5cb7ad327cb2b28820cd425edf5ee
- bzip2: LICENSE-bzip2.txt aus bzip2 1.0.8, https://github.com/python/cpython-source-deps, Tag bzip2-1.0.8, Datei LICENSE; SHA-256 c6dbbf828498be844a89eaa3b84adbab3199e342eb5cb2ed2f0d4ba7ec0f38a3
- mpdecimal: LICENSE-mpdecimal.txt aus mpdecimal 4.0.0, https://github.com/python/cpython-source-deps, Tag mpdecimal-4.0.0, Datei COPYRIGHT.txt; SHA-256 2713324211652ce4a60e6e21e54f9dc3004299e591b0933a352f1a89c5fb53c2
- Zstandard (BSD-Lizenz): LICENSE-Zstandard-BSD.txt aus Zstandard 1.5.7, https://github.com/python/cpython-source-deps, Tag zstd-1.5.7, Datei LICENSE; Zstandard ist doppelt lizenziert (BSD oder GPL 2), verwendet wird die BSD-Lizenz; SHA-256 7055266497633c9025b777c78eb7235af13922117480ed5c674677adc381c9d8
- FFmpeg (GNU LGPL v3): LICENSE-FFmpeg-LGPL-3.0.txt aus ffmpeg-n9.1-7-gb19b76de55-win64-lgpl-shared-9.1.zip, Datei LICENSE.txt (GNU Lesser General Public License, Version 3, 29 June 2007); SHA-256 da7eabb7bafdf7d3ae5e9f223aa5bdc1eece45ac569dc21b3b037520b4464768
- FFmpeg-Build-Konfiguration: LICENSE-FFmpeg-Build-Konfiguration.txt aus Ausgabe von ffmpeg.exe -version des Pakets ffmpeg-n9.1-7-gb19b76de55-win64-lgpl-shared-9.1.zip (Version, Compiler, Konfigurationszeile, Bibliotheksversionen); SHA-256 d7afbc881063c987f712748e2057ed5019363d988682b26edda1c197ee1286ef

## Nicht mitgelieferte Lizenztexte (offener Punkt vor der Veröffentlichung)

- keine

## Weitere Komponenten ohne Textpflicht bzw. mit offener Angabe

- libtommath: Lizenz und Textpflicht der ausgelieferten DLL offen: Version der DLL nicht bestimmbar, Herkunft nicht belegt; die Unlicense gilt nur für die Kopie im Tcl-Quelltext (libtommath/LICENSE)
- Microsoft Visual C++ Laufzeit: VCRUNTIME140.dll: Weitergabe der unveraenderten Dateien aus VC\redist bei gueltig lizenzierter Visual-Studio-Kopie erlaubt, App-local zulaessig aber nicht empfohlen (offizielle Microsoft-Seiten); kein Lizenztext verlangt; Herkunft der DLL und geltende Lizenz offen (docs/DRITTANBIETER.md)
- xz / liblzma: liblzma ist laut COPYING (Tag xz-5.2.5) gemeinfrei; ein Lizenztext ist nicht erforderlich

## FFmpeg (mitgeliefert, getrennt vom Programm)

- FFmpeg 9.1, Build n9.1-7-gb19b76de55-20261130, Variante win64-lgpl-shared (LGPL-Build ohne GPL-Bibliotheken wie x264 und x265).
- Mitgelieferte Dateien im Ordner ffmpeg neben der Programmdatei (SHA-256): ffmpeg.exe dad2a1d12c583d300302b7ae800b18c862272023e1e8e1530df9e9ed02191a44; avcodec-63.dll 5d63eaf7bf12296f446f312941913a77ca8b8d70e306a2fdeeddac1a44d9c901; avdevice-63.dll 4fe17f51949dbde9fc08e3d8c695e0fa3429c260241e3aae51a16d2295ac4390; avfilter-12.dll 28b43e91112e5b1ecbb158cdcefa680b29f349686dad907ff1b94ee8b870d854; avformat-63.dll f77d4dd6336ff681dc06dc59fb2614ab509b74ad7868fccd7d29f04c1fbd28c9; avutil-61.dll fba5a5e5ece08519a1b6709e91684752a42d360fcca48c0d32b232a65c7d6622; swresample-7.dll 58e17294bf566bb83948688b8209432c0a6f1c6a79d11cf51c11f7b648872159; swscale-10.dll 061ea3bb6bdcb01349e38f4040a9539585102bc629d76f480bf4989e8658fa27.
- Bezugsquelle des Binär-Pakets: https://github.com/BtbN/FFmpeg-Builds/releases/download/autobuild-2026-11-30-12-45/ffmpeg-n9.1-7-gb19b76de55-win64-lgpl-shared-9.1.zip (SHA-256 des Pakets 6a8af335105d39a89a4314b03d913e5e2d37a54301ba3c88e9d4a02b04fdced7); Release: https://github.com/BtbN/FFmpeg-Builds/releases/tag/autobuild-2026-11-30-12-45.
- Das Programm startet FFmpeg nur als eigenständiges Programm (Standbilder aus Videos); es wird nicht in das Programm eingebunden.
- Lizenz: GNU Lesser General Public License Version 3 laut Konfigurationsangabe des Builds (--enable-version3, ohne --enable-gpl und ohne --enable-nonfree). Der Originaltext (Datei LICENSE.txt des Pakets) liegt unverändert als LICENSE-FFmpeg-LGPL-3.0.txt in diesem Ordner, die Ausgabe von ffmpeg -version (Konfigurationszeile) unverändert als LICENSE-FFmpeg-Build-Konfiguration.txt.
- Quellcode und Build-Skripte (öffentlich): FFmpeg https://github.com/FFmpeg/FFmpeg/commit/b19b76de55; Build-Skripte https://github.com/BtbN/FFmpeg-Builds/commit/c749f2e6531ef8ff4b83c5babe7af739d5243aa6. Einzelheiten stehen in FFmpeg-Quellcode-Hinweis.txt.
- Weitere im Build eingebundene Bibliotheken: 91 Einträge (laut Build-Skripten, Stand der Skripte https://github.com/BtbN/FFmpeg-Builds/commit/c749f2e6531ef8ff4b83c5babe7af739d5243aa6) mit 118 unverändert übernommenen Lizenzdateien im Ordner licenses/ffmpeg-bibliotheken; Quelle und gepinnter Stand je Bibliothek in FFmpeg-Bibliotheken.txt. Nicht je Paket nachgewiesen ist, ob es Code in die FFmpeg-DLL-Dateien beisteuert; deshalb sind alle Pakete erfasst. 22 davon stehen nach der gewählten Lizenz unter einem Copyleft (LGPL oder MPL 2.0); für sie enthält FFmpeg-Bibliotheken.txt die Lizenztexte, die Fundstelle des Quellcodes, ein schriftliches Quellcode-Angebot des Anbieters und den Hinweis zum Austausch der FFmpeg-Bibliotheken (Einzelheiten und Grenzen: docs/DRITTANBIETER.md). Das ist eine Zuordnung nach den Lizenztexten, keine Rechtsberatung.
