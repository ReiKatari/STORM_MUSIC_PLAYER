<p align="center">
  <img src="logo.png" alt="STORM MUSIC PLAYER" width="128" height="128"/>
</p>

<h1 align="center">STORM MUSIC PLAYER</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows_x64-3b82f6?style=for-the-badge" alt="Platform Windows x64"/>
  <img src="https://img.shields.io/badge/Stack-C%23_.NET_%26_WPF-8b5cf6?style=for-the-badge&logo=dotnet&logoColor=white" alt="Stack C# .NET & WPF"/>
  <img src="https://img.shields.io/badge/Audio_Engine-BASS_%26_GME-06b6d4?style=for-the-badge" alt="Audio Engine BASS & GME"/>
  <img src="https://img.shields.io/badge/Output-WASAPI_%26_ASIO-10b981?style=for-the-badge" alt="Output WASAPI & ASIO"/>
  <img src="https://img.shields.io/badge/Formats-Hi--Res_%26_Chiptune-f59e0b?style=for-the-badge" alt="Formats Hi-Res & Chiptune"/>
  <img src="https://img.shields.io/badge/DSP-10--Band_EQ_%26_Spectrum-ec4899?style=for-the-badge" alt="DSP 10-Band EQ & Spectrum"/>
</p>

## Описание

**STORM MUSIC PLAYER** - специализированный аудиоплеер для Windows с интерфейсом на WPF и XAML, объединяющий воспроизведение высококачественного Hi-Res аудио (FLAC, ALAC, WAV, DSD) и нативной музыки из классических видеоигр и демосцены (VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS, PSF). Приложение построено вокруг связки звукового движка BASS Audio и эмулятора чипов Game_Music_Emu, поддерживает прямой побитовый вывод звука через WASAPI Exclusive Mode и ASIO на внешний ЦАП, а также включает встроенный 10-полосный эквалайзер, реверберацию, плавный кроссфейд треков и визуализацию со спектроанализатором в реальном времени.

## Происхождение и форки

**Оригинальная разработка**: проект создан с нуля для объединения студийного Hi-Res воспроизведения и точной эмуляции звуковых чипов ретро-консолей в одном нативном настольном приложении под Windows. В основе аудиоподсистемы используется интеграция открытых и профессиональных библиотек **BASS Audio** и **Game_Music_Emu (GME)**.

## Описание технологического стека

- **Языки и платформа**: C# (`.NET 9.0`) и C++.
- **Графический интерфейс**: WPF, XAML (`App.xaml`, `MainWindow.xaml`), пользовательские элементы управления (`Controls`, `Views`) и визуализация со спектроанализатором.
- **Звуковой движок**: BASS Audio Library, Game_Music_Emu (GME), WASAPI Exclusive Mode и ASIO.
- **Структура проекта**: модульная архитектура C# (63 файла `.cs` - `Common`, `Contracts`, `Models`, `Services`, `Sources`, `StormMusicPlayer`).

## Ключевые возможности

- **Hi-Res и lossless-воспроизведение**: поддержка аудиоформатов высокого разрешения и без потерь качества - FLAC, ALAC, WAV, DSD, а также Ogg Vorbis.
- **Чиптюны и трекерная музыка**: нативное воспроизведение игровых саундтреков и модулей для NES, SNES, Sega Mega Drive, Game Boy, Amiga и PS1 (форматы VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS, PSF).
- **Побитовый вывод звука (Bit-Perfect)**: поддержка WASAPI Exclusive Mode и ASIO для прямого вывода аудиопотока на ЦАП в обход системного микшера Windows.
- **Эквалайзер и DSP-эффекты**: встроенный 10-полосный эквалайзер, модуль реверберации и настраиваемый плавный кроссфейд при переключении треков.
- **Визуализация аудио**: встроенный спектроанализатор и визуализация звукового сигнала в окне на базе WPF и XAML.

## Поддерживаемые платформы и форматы

- **Операционные системы**: Windows 10 и Windows 11 (архитектура x64).
- **Аудиоинтерфейсы вывода**: WASAPI (включая Exclusive Mode) и ASIO для совместимых ЦАП и звуковых карт.

## Установка и запуск

- **Установщик Windows**: скачайте актуальный инсталлятор формата `Setup.exe` со страницы **Releases**, запустите мастер установки и следуйте подсказкам на экране.
- **Портативный архив**: скачайте релизный `.zip` архив из раздела **Releases**, распакуйте его в удобную папку и запустите основной исполняемый файл.
- **Сборка из исходного кода**: откройте решение в директории `StormMusicPlayer` (или корневой проект WPF с `App.xaml` и `MainWindow.xaml`) в среде `.NET 9.0` SDK на Windows x64 и выполните сборку командой `dotnet build` или `dotnet run`.

## Благодарности

- **Технологии и библиотеки**: Ian Luck и Un4seen Developments (звуковая библиотека BASS Audio), Shay Green / Blargg (библиотека эмуляции звуковых чипов ретро-консолей Game_Music_Emu), а также стек .NET 9.0, WPF и C++.
- **Форматы и кодеки**: команда Xiph.Org за открытые аудиоформаты FLAC и Ogg Vorbis, а также спецификации Hi-Res и игровых звуковых форматов (ALAC, WAV, DSD, VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS, PSF).
- **Интерфейс вывода**: стандарты Windows Audio Session API (WASAPI Exclusive Mode) и ASIO для прямого вывода звука без системного ресемплинга.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

****STORM MUSIC PLAYER** - Ein Windows-Audioplayer für Hi-Res-Audio und Retro-Chiptunes auf Basis von BASS Audio und Game_Music_Emu.**

- **Hi-Res- und Lossless-Wiedergabe**: Native Unterstützung für hochauflösende Audioformate wie FLAC, ALAC, WAV, DSD sowie Ogg Vorbis.
- **Chiptunes und Tracker-Musik**: Direkte Wiedergabe klassischer Konsolen- und Computer-Soundtracks (NES, SNES, Sega Mega Drive, Game Boy, Amiga, PS1) über VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS und PSF.
- **Bit-Perfect-Audioausgabe**: WASAPI Exclusive Mode und ASIO für eine unverfälschte, direkte Signalausgabe an den DAC.
- **Integrierter Equalizer und DSP-Effekte**: 10-Band-Equalizer, Halleffekt (Reverb) und nahtloses Crossfading zwischen Titeln.
- **Spektrumanalysator und Visualisierung**: Echtzeit-Audiospektrum in einer klaren Desktop-Oberfläche auf Basis von WPF und XAML.

Laden Sie das `Setup.exe`-Installationsprogramm oder das `.zip`-Archiv für Windows x64 aus den Releases herunter oder starten Sie den Quellcode mit dem `.NET 9.0` SDK.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

****STORM MUSIC PLAYER** - A Windows Hi-Res and retro chiptune audio player powered by BASS Audio and Game_Music_Emu with Bit-Perfect output.**

- **Hi-Res & Lossless Audio**: Native playback for high-resolution formats including FLAC, ALAC, WAV, DSD, and Ogg Vorbis.
- **Chiptunes & Tracker Music**: Authentic playback for NES, SNES, Sega Mega Drive, Game Boy, Amiga, and PS1 soundtracks (VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS, PSF).
- **Bit-Perfect Output**: Supports WASAPI Exclusive Mode and ASIO for direct, unresampled audio routing to your DAC.
- **Built-in Equalizer & DSP**: Features a 10-band equalizer, reverb effect, and smooth track crossfading.
- **Real-Time Spectrum Visualizer**: Responsive audio visualization and spectrum analyzer built on WPF and XAML.

Download the `Setup.exe` installer or `.zip` package for Windows x64 from Releases, or build from source using the `.NET 9.0` SDK.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

****STORM MUSIC PLAYER** - Reproductor de audio Hi-Res y chiptunes retro para Windows basado en BASS Audio y Game_Music_Emu con salida Bit-Perfect.**

- **Audio Hi-Res y sin pérdida**: reproducción de formatos de alta resolución como FLAC, ALAC, WAV, DSD y Ogg Vorbis.
- **Chiptunes y música tracker**: compatibilidad nativa con bandas sonoras de NES, SNES, Sega Mega Drive, Game Boy, Amiga y PS1 (VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS, PSF).
- **Salida Bit-Perfect**: compatibilidad con WASAPI Exclusive Mode y ASIO para salida directa hacia el DAC sin reescalado del sistema.
- **Ecualizador y efectos DSP**: ecualizador integrado de 10 bandas, reverberación y crossfade suave entre pistas.
- **Visualizador y analizador de espectro**: visualización de espectro en tiempo real sobre una interfaz WPF y XAML.

Descarga el instalador `Setup.exe` o el paquete `.zip` para Windows x64 desde Releases, o compila desde el código fuente con `.NET 9.0` SDK.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

****STORM MUSIC PLAYER** - Lecteur audio Hi-Res et chiptune rétro pour Windows propulsé par BASS Audio et Game_Music_Emu avec sortie Bit-Perfect.**

- **Audio Hi-Res et sans perte**: lecture native des formats haute résolution FLAC, ALAC, WAV, DSD et Ogg Vorbis.
- **Chiptunes et musique tracker**: prise en charge native des bandes-son NES, SNES, Sega Mega Drive, Game Boy, Amiga et PS1 (VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS, PSF).
- **Sortie Bit-Perfect**: prise en charge des modes WASAPI Exclusive et ASIO pour un routage direct vers le DAC.
- **Égaliseur et effets intégrés**: égaliseur 10 bandes, réverbération et fondu enchaîné (crossfade) fluide entre les pistes.
- **Analyseur de spectre en temps réel**: visualisation audio intégrée dans une interface WPF et XAML.

Téléchargez l'installateur `Setup.exe` ou l'archive `.zip` pour Windows x64 depuis Releases, ou compilez le projet avec le SDK `.NET 9.0`.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

****STORM MUSIC PLAYER** - Lettore audio Hi-Res e chiptune retro per Windows basato su BASS Audio e Game_Music_Emu con uscita Bit-Perfect.**

- **Audio Hi-Res e lossless**: riproduzione nativa per FLAC, ALAC, WAV, DSD e Ogg Vorbis ad alta fedeltà.
- **Chiptune e musica tracker**: supporto nativo per colonne sonore NES, SNES, Sega Mega Drive, Game Boy, Amiga e PS1 (VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS, PSF).
- **Uscita Bit-Perfect**: supporto WASAPI Exclusive Mode e ASIO per il passaggio diretto del flusso audio al DAC.
- **Equalizzatore ed effetti integrati**: equalizzatore a 10 bande, riverbero e crossfade fluido tra le tracce.
- **Analizzatore di spettro in tempo reale**: visualizzazione grafica dello spettro audio in interfaccia WPF e XAML.

Scarica l'installer `Setup.exe` o il pacchetto `.zip` per Windows x64 dalla sezione Releases, oppure compila dal codice sorgente con `.NET 9.0` SDK.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

****STORM MUSIC PLAYER** - Reprodutor de áudio Hi-Res e chiptunes retrô para Windows baseado em BASS Audio e Game_Music_Emu com saída Bit-Perfect.**

- **Áudio Hi-Res e sem perdas**: reprodução nativa para formatos FLAC, ALAC, WAV, DSD e Ogg Vorbis.
- **Chiptunes e música tracker**: suporte nativo para trilhas de NES, SNES, Sega Mega Drive, Game Boy, Amiga e PS1 (VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS, PSF).
- **Saída Bit-Perfect**: suporte a WASAPI Exclusive Mode e ASIO para envio direto ao DAC sem interferência do mixer do sistema.
- **Equalizador e efeitos DSP**: equalizador de 10 bandas integrado, reverberação e crossfade suave entre faixas.
- **Analisador de espectro em tempo real**: visualização de áudio integrada em interface WPF e XAML.

Baixe o instalador `Setup.exe` ou o arquivo `.zip` para Windows x64 em Releases, ou compile a partir do código-fonte com o `.NET 9.0` SDK.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

****STORM MUSIC PLAYER** - Trình phát nhạc Hi-Res và chiptune cổ điển cho Windows sử dụng nhân BASS Audio và Game_Music_Emu với đầu ra Bit-Perfect.**

- **Phát nhạc Hi-Res và Lossless**: hỗ trợ các định dạng âm thanh độ phân giải cao như FLAC, ALAC, WAV, DSD và Ogg Vorbis.
- **Nhạc Chiptune và Tracker**: phát trực tiếp nhạc nền từ NES, SNES, Sega Mega Drive, Game Boy, Amiga và PS1 (VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS, PSF).
- **Xuất âm thanh Bit-Perfect**: hỗ trợ WASAPI Exclusive Mode và ASIO để truyền tín hiệu trực tiếp tới DAC không qua bộ trộn hệ thống.
- **Bộ chỉnh âm và hiệu ứng DSP**: tích hợp equalizer 10 băng tần, hiệu ứng vang (reverb) và chuyển bài mượt mà (crossfade).
- **Trình phân tích phổ âm thanh**: hiển thị phổ âm thanh theo thời gian thực trên giao diện WPF và XAML.

Tải bộ cài đặt `Setup.exe` hoặc gói `.zip` cho Windows x64 tại mục Releases, hoặc biên dịch trực tiếp từ mã nguồn bằng `.NET 9.0` SDK.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

****STORM MUSIC PLAYER** - аўдыяплэер для Windows з падтрымкай Hi-Res аўдыё і рэтра-чыпцюнаў на базе рухавікоў BASS Audio і Game_Music_Emu.**

- **Прайграванне Hi-Res і lossless аўдыё**: поўная падтрымка фарматаў высокага разрознення FLAC, ALAC, WAV, DSD і Ogg Vorbis.
- **Чыпцюны і трэкерная музыка**: натыўнае прайграванне саўндтрэкаў NES, SNES, Sega Mega Drive, Game Boy, Amiga і PS1 (VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS, PSF).
- **Пабітавы вывад гуку (Bit-Perfect)**: падтрымка WASAPI Exclusive Mode і ASIO для прамога вываду на ЦАП у абыход сістэмнага мікшэра.
- **Убудаваны эквалайзер і эфекты**: 10-палосны эквалайзер, рэверберацыя і плаўны кросфейд паміж трэкамі.
- **Візуалізацыя і спектрааналізатар**: адлюстраванне спектра ў рэальным часе ў інтэрфейсе на базе WPF і XAML.

Спампуйце інсталятар `Setup.exe` або архіў `.zip` са старонкі Releases для Windows x64, альбо збярыце праект з зыходнага кода праз `.NET 9.0` SDK.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

****STORM MUSIC PLAYER** - аудиоплеер для Windows с поддержкой Hi-Res форматов и ретро-чиптюнов на базе BASS Audio и Game_Music_Emu с выводом Bit-Perfect.**

- **Воспроизведение Hi-Res и lossless**: поддержка аудиоформатов высокого разрешения FLAC, ALAC, WAV, DSD и Ogg Vorbis.
- **Чиптюны и трекерная музыка**: нативное воспроизведение саундтреков NES, SNES, Sega Mega Drive, Game Boy, Amiga и PS1 (VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS, PSF).
- **Побитовый вывод звука (Bit-Perfect)**: поддержка WASAPI Exclusive Mode и ASIO для прямого вывода на ЦАП без программного микширования.
- **Встроенный эквалайзер и эффекты**: 10-полосный эквалайзер, реверберация и плавный кроссфейд между треками.
- **Спектроанализатор и визуализация**: отображение звукового спектра в реальном времени в интерфейсе на WPF и XAML.

Скачайте установщик `Setup.exe` или архив `.zip` для Windows x64 из раздела Releases либо соберите проект из исходников с помощью `.NET 9.0` SDK.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

****STORM MUSIC PLAYER** - аудіоплеєр для Windows із підтримкою Hi-Res форматів та ретро-чиптюнів на рушіях BASS Audio і Game_Music_Emu з виведенням Bit-Perfect.**

- **Відтворення Hi-Res і lossless аудіо**: підтримка форматів високої роздільної здатності FLAC, ALAC, WAV, DSD та Ogg Vorbis.
- **Чиптюни та трекерна музика**: нативне відтворення саундтреків NES, SNES, Sega Mega Drive, Game Boy, Amiga і PS1 (VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS, PSF).
- **Побітовий вивід звуку (Bit-Perfect)**: підтримка WASAPI Exclusive Mode і ASIO для прямого виведення сигналу на ЦАП.
- **Вбудований еквалайзер і ефекти**: 10-смуговий еквалайзер, реверберація та плавний кросфейд між треками.
- **Спектроаналізатор і візуалізація**: візуалізація звукового спектра в реальному часі в інтерфейсі на базі WPF і XAML.

Завантажте інсталятор `Setup.exe` або архів `.zip` для Windows x64 зі сторінки Releases, або зберіть проєкт із вихідного коду через `.NET 9.0` SDK.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

****STORM MUSIC PLAYER** - BASS Audio اور Game_Music_Emu انجنز کے ساتھ Windows کے لیے Hi-Res اور ریٹرو چپ ٹیون آڈیو پلیئر۔**

- **Hi-Res اور لاس لیس آڈیو**: FLAC، ALAC، WAV، DSD اور Ogg Vorbis فارمیٹس کی اعلی معیار کے ساتھ سپورٹ۔
- **ریٹرو چپ ٹیون اور ٹریکر میوزک**: NES، SNES، Sega Mega Drive، Game Boy، Amiga اور PS1 کے لیے VGM، SPC، NSF، MOD، XM، IT، S3M، HES، GBS اور PSF پلے بیک۔
- **Bit-Perfect آڈیو آؤٹ پٹ**: سسٹم مکسر کو بائی پاس کر کے براہ راست DAC پر آؤٹ پٹ کے لیے WASAPI Exclusive Mode اور ASIO کی سپورٹ۔
- **10 بینڈ ایکوالائزر اور اثرات**: بلٹ ان 10 بینڈ ایکوالائزر، ریورب اور ٹریکس کے درمیان ہموار کراس فیڈ۔
- **ریئل ٹائم اسپیکٹرم ویزولائزر**: WPF اور XAML انٹرفیس میں براہ راست آڈیو اسپیکٹرم ڈسپلے۔

Windows x64 کے لیے Releases سے `Setup.exe` انسٹالر یا `.zip` پیکج ڈاؤن لوڈ کریں، یا `.NET 9.0` SDK کے ذریعے سورس کوڈ سے چلائیں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

****STORM MUSIC PLAYER** - مشغل صوتيات Hi-Res وموسيقى الألعاب الكلاسيكية لنظام Windows بمحرك BASS Audio وGame_Music_Emu مع إخراج Bit-Perfect.**

- **تشغيل Hi-Res والصوت بدون فقدان**: يدعم تنسيقات FLAC وALAC وWAV وDSD وOgg Vorbis بدقة صوتية عالية.
- **موسيقى الألعاب الكلاسيكية والتريكر**: تشغيل أصلي لموسيقى NES وSNES وSega Mega Drive وGame Boy وAmiga وPS1 عبر تنسيقات VGM وSPC وNSF وMOD وXM وIT وS3M وHES وGBS وPSF.
- **إخراج صوتي Bit-Perfect**: دعم WASAPI Exclusive Mode وASIO لإرسال الإشارة مباشرة إلى محول DAC دون معالجة النظام.
- **معادل صوتي ومؤثرات DSP**: معادل مدمج من 10 نطاقات مع تأثير الصدى والانتقال السلس (Crossfade) بين المقاطع.
- **تحليل الطيف والواجهة المرئية**: محلل طيف فوري وعرض مرئي للصوت مبني باستخدام WPF وXAML.

نزّل ملف التثبيت `Setup.exe` أو الأرشيف المضغوط `.zip` من صفحة Releases على نظام Windows x64، أو شغّل المشروع مباشرة عبر بيئة `.NET 9.0` SDK.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

****STORM MUSIC PLAYER** - BASS Audio और Game_Music_Emu इंजन के साथ Windows के लिए Hi-Res और रेट्रो चिपट्यून ऑडियो प्लेयर।**

- **Hi-Res और लॉसलेस ऑडियो**: FLAC, ALAC, WAV, DSD और Ogg Vorbis जैसे उच्च-गुणवत्ता वाले फॉर्मेट का सपोर्ट।
- **रेट्रो चिपट्यून और ट्रैकर म्यूजिक**: NES, SNES, Sega Mega Drive, Game Boy, Amiga और PS1 के लिए VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS और PSF प्लेबैक।
- **बिट-परफेक्ट ऑडियो आउटपुट**: सिस्टम मिक्सर को बायपास करके DAC पर सीधे आउटपुट के लिए WASAPI Exclusive Mode और ASIO सपोर्ट।
- **10-बैंड इक्वलाइज़र और DSP इफेक्ट**: बिल्ट-इन 10-बैंड इक्वलाइज़र, रीवरब और स्मूथ ट्रैक क्रॉसफेड।
- **स्पेक्ट्रम एनालाइज़र और विज़ुअलाइज़ेशन**: WPF और XAML पर आधारित रियल-टाइम ऑडियो स्पेक्ट्रम डिस्प्ले।

Windows x64 के लिए Releases से `Setup.exe` इंस्टॉलर या `.zip` आर्काइव डाउनलोड करें, या `.NET 9.0` SDK से सोर्स कोड बिल्ड करें।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

****STORM MUSIC PLAYER** - BASS Audio এবং Game_Music_Emu ইঞ্জিনচালিত Windows-এর জন্য Hi-Res এবং রেট্রো চিপটিউন অডিও প্লেয়ার।**

- **Hi-Res ও লসলেস অডিও প্লেব্যাক**: FLAC, ALAC, WAV, DSD এবং Ogg Vorbis ফরম্যাটে উচ্চ-মানের অডিও প্লেব্যাক।
- **রেট্রো চিপটিউন ও ট্র্যাকার মিউজিক**: NES, SNES, Sega Mega Drive, Game Boy, Amiga এবং PS1 এর সাউন্ডট্র্যাকের জন্য VGM, SPC, NSF, MOD, XM, IT, S3M, HES, GBS ও PSF সমর্থন।
- **বিট-পারফেক্ট অডিও আউটপুট**: সিস্টেম মিক্সার এড়িয়ে সরাসরি DAC-এ আউটপুটের জন্য WASAPI Exclusive Mode এবং ASIO সমর্থন।
- **ইকুয়ালাইজার ও DSP ইফেক্ট**: বিল্ট-ইন ১০-ব্যান্ড ইকুয়ালাইজার, রিভার্ব এবং স্মুথ ট্র্যাক ক্রসফেড।
- **স্পেকট্রাম অ্যানালাইজার ভিজ্যুয়ালাইজেশন**: WPF ও XAML ভিত্তিক ইন্টারফেসে রিয়েল-টাইম অডিও স্পেকট্রাম প্রদর্শন।

Windows x64-এর জন্য Releases থেকে `Setup.exe` ইনস্টলার অথবা `.zip` আর্কাইভ ডাউনলোড করুন, অথবা `.NET 9.0` SDK দিয়ে সোর্স কোড থেকে রান করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

****STORM MUSIC PLAYER** - BASS AudioとGame_Music_Emuを搭載し、Bit-Perfect出力に対応したWindows向けHi-Res・レトロチップチューンオーディオプレイヤー。**

- **Hi-Resおよびロスレス再生**: FLAC、ALAC、WAV、DSD、Ogg Vorbisなどの高音質オーディオ形式に対応。
- **チップチューン・トラッカー音楽対応**: NES、SNES、Sega Mega Drive、Game Boy、Amiga、PS1のゲーム音源（VGM、SPC、NSF、MOD、XM、IT、S3M、HES、GBS、PSF）をネイティブ再生。
- **Bit-Perfect出力**: WASAPI Exclusive ModeとASIOに対応し、OSミキサーをバイパスしてDACへ直接出力。
- **10バンドイコライザーとエフェクト**: 10バンドEQ、リバーブ、滑らかなクロスフェード機能を内蔵。
- **リアルタイム・スペクトラム表示**: WPFとXAMLで構築されたインターフェースにスペクトラムアナライザーを搭載。

ReleasesからWindows x64向けの `Setup.exe` インストーラーまたは `.zip` パッケージをダウンロードするか、`.NET 9.0` SDKでソースからビルドして実行してください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

****STORM MUSIC PLAYER** - 基于 BASS Audio 与 Game_Music_Emu 引擎的 Windows 高解析度及复古芯片音乐播放器，支持 Bit-Perfect 输出。**

- **Hi-Res 与无损音频播放**: 支持 FLAC、ALAC、WAV、DSD 及 Ogg Vorbis 等高解析度音频格式。
- **芯片音乐与音轨模块**: 原生支持 NES、SNES、Sega Mega Drive、Game Boy、Amiga 和 PS1 原声格式 (VGM、SPC、NSF、MOD、XM、IT、S3M、HES、GBS、PSF)。
- **Bit-Perfect 无损输出**: 支持 WASAPI Exclusive Mode 与 ASIO，绕过系统混音器直接输出至 DAC。
- **内置均衡器与音效**: 提供 10 段均衡器、混响效果以及平滑的曲目淡入淡出切换 (Crossfade)。
- **实时频谱可视化**: 基于 WPF 与 XAML 界面提供实时音频频谱分析与可视化显示。

请从 Releases 页面下载适用于 Windows x64 的 `Setup.exe` 安装程序或 `.zip` 压缩包，或使用 `.NET 9.0` SDK 从源码构建运行。

</div>

</details>
