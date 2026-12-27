# Sorozataim

**Free desktop TV series and episode tracker for Windows.**

**Ingyenes, kompakt Windows sorozatkövető – borítók, évadok, részek.**

[English](#english) · [Magyar](#magyar) · [Screenshots / Képernyőképek](#screenshots--képernyőképek)

[⬇ Download Sorozataim V4.3.0 Final – Windows x64](https://github.com/bakec01/Sorozataim/releases/latest)

English and Hungarian interface and installer · Powered by TVmaze

![Sorozataim 4.3.0 Final – English main screen, Graphite palette](screenshots/01_Main_English.png)

## English

Sorozataim is a free, compact Windows desktop application for managing your personal TV series collection. Keep track of what you are watching, what you plan to watch and which episodes you have already seen — including the audio versions you watched.

It is a viewing tracker, **not a streaming, playback or download application**. No account is required.

### What's new in V4.3.0 Final

- **English and Hungarian interface and installer**, with one-click EN/HU switching in the application.
- **Five collection views:** All, Watching, Watchlist, Caught up and Completed.
- **Flexible viewing languages:** original audio, optional English dubbing and one additional selectable dubbing language per series. Previous language marks are retained when changing the additional language.
- **Compact season tabs:** S01, S02, S03… with full season names on hover.
- Manually add announced upcoming seasons even when the episode count and premiere date are unknown.
- Improved English labels, compact bilingual layout and clearer backup settings.

### Main features

- Search [TVmaze](https://www.tvmaze.com/) by title, premiere year or TVmaze ID, with covers and series information.
- Mark individual episodes or entire seasons as watched, including independent viewing-language marks.
- See series status, original broadcaster or streaming platform, upcoming episodes and announced seasons.
- Receive notifications for newly detected seasons, episodes, premieres and status changes while the application is running.
- Custom titles, notes, series and season covers, search, manual order and recently watched sorting.
- 16 colour palettes (8 light and 8 dark), selectable poster sizes and start view.
- Manual JSON export and restore; optional automatic backups every five minutes when data changes, with a configurable folder and retention limit.
- Automatic and manual checks for newer stable releases on GitHub, with a link to the download page.

### Collection views

| View | Meaning |
| --- | --- |
| All | Your entire collection. |
| Watching | Series you are currently watching. |
| Watchlist | Series saved for later. |
| Caught up | All aired episodes watched; a continuation is possible. |
| Completed | An officially ended or cancelled series with all aired episodes watched. |

### Installation and updates

1. Download `Sorozataim_4.3.0_x64-setup.exe` from the [latest release](https://github.com/bakec01/Sorozataim/releases/latest).
2. Run the installer and choose English or Hungarian.
3. Follow the setup wizard and launch the application.
4. Add your first series, or restore a previous JSON backup.

**Requirements:** 64-bit Windows and the Microsoft Edge WebView2 runtime. No separate browser, Node.js, Rust or other development tools are required for normal use.

When updating an existing installation, export a manual JSON backup first, close Sorozataim and run the new installer. Keep your existing installation and application data. The installer is not digitally signed, so Windows may display a security warning. Only run installers from a trusted source.

### Data and privacy

No registration is needed. Your collection and viewing history are stored locally on your PC. You can export your collection as JSON and restore it on another computer.

An internet connection is needed for TVmaze searches, data refreshes, remote covers and checks for new GitHub releases. Your saved viewing data can be used offline. Automatic backups and new-episode checks do not run while the application is closed.

Broadcaster and streaming platform names are based on TVmaze's data; they do not indicate current streaming availability in your country.

---

## Magyar

A Sorozataim ingyenesen használható, kompakt Windows-asztali alkalmazás a sorozatgyűjteményed és megtekintési előzményeid nyilvántartására. Kövesd, melyik sorozatot nézed, mit tervezel megnézni, és mely részeket láttad már eredeti nyelven vagy szinkronnal.

A program **nem streaming-, lejátszó- vagy letöltőalkalmazás**. Regisztráció nélkül használható.

![Sorozataim 4.3.0 Final – magyar főképernyő, Grafit színpaletta](screenshots/02_Main_Hungarian.png)

### Újdonságok a V4.3.0 Final kiadásban

- **Magyar és angol programfelület, valamint kétnyelvű telepítő.** Egykattintásos EN/HU nyelvváltás.
- **Öt kategória:** Összes, Nézés alatt, Megnézendő, Végignézett és Befejezett.
- **Rugalmas nyelvi jelölések:** eredeti hang, opcionális angol szinkron és sorozatonként választható további szinkronnyelv, a korábbi jelölések megőrzésével.
- **Helytakarékos évadfülek:** S01, S02, S03… Az egérmutató alatt a teljes évadnév látható.
- Bejelentett, még el nem indult évadok kézi felvétele ismeretlen epizódszámmal és premierdátummal is.
- Pontosított angol feliratok, kompakt kétnyelvű elrendezés és érthetőbb mentési beállítások.

### Főbb funkciók

- Keresés a [TVmaze](https://www.tvmaze.com/) adatbázisában cím, indulási év vagy TVmaze-azonosító alapján.
- Epizódok és teljes évadok megjelölése, megtekintési nyelvek külön követése zászlókkal.
- Sorozatállapot, eredeti műsorszolgáltató vagy streamingplatform, várható epizódok és bejelentett évadok.
- Értesítések új évadokról, epizódokról, premierekről és állapotváltozásokról a program futása közben.
- Saját sorozatcím, jegyzetek, sorozat- és évadborítók, keresés, kézi sorrend és legutóbbi pipálás szerinti rendezés.
- 16 színpaletta (8 világos és 8 sötét), választható indexképméret és kezdőnézet.
- Kézi JSON-mentés és visszaállítás, opcionális automatikus mentés ötpercenként változás esetén; választható mappa és megőrzési korlát.
- Automatikus és kézi GitHub-verzióellenőrzés, közvetlen hivatkozás a hivatalos letöltésre.

### Kategóriák

| Kategória | Jelentés |
| --- | --- |
| Összes | A teljes sorozatgyűjtemény. |
| Nézés alatt | Jelenleg nézett sorozatok. |
| Megnézendő | Későbbre elmentett sorozatok. |
| Végignézett | Minden megjelent rész látott, de még lehet folytatás. |
| Befejezett | Hivatalosan lezárt vagy elkaszált sorozat, minden megjelent része látott. |

### Telepítés és frissítés

1. Töltsd le a `Sorozataim_4.3.0_x64-setup.exe` fájlt a [legfrissebb kiadás oldaláról](https://github.com/bakec01/Sorozataim/releases/latest).
2. Indítsd el a telepítőt, és válaszd ki a magyar vagy angol nyelvet.
3. Kövesd a telepítő utasításait, majd indítsd el az alkalmazást.
4. Adj hozzá sorozatot, vagy állíts vissza egy korábbi JSON-mentést.

**Rendszerkövetelmények:** 64 bites Windows és Microsoft Edge WebView2 futtatókörnyezet. A használathoz nem kell külön böngésző, Node.js, Rust vagy más fejlesztői eszköz.

Frissítés előtt készíts kézi JSON-mentést, zárd be a programot, majd futtasd az új telepítőt a meglévő alkalmazásadatok megtartásával. A telepítő nincs digitálisan aláírva, ezért a Windows biztonsági figyelmeztetést jeleníthet meg. Csak megbízható forrásból származó telepítőt futtass.

### Adatvédelem és offline használat

Nincs szükség regisztrációra. A sorozatlista és a megtekintési adatok helyben, a számítógépeden tárolódnak. JSON-mentésed másik számítógépre is átvihető.

Internetes kapcsolat a TVmaze-keresésekhez, az adatfrissítéshez, a távoli borítókhoz és a GitHub-verzióellenőrzéshez szükséges. A mentett lista és a megtekintési jelölések internet nélkül is használhatók. Bezárt programnál nincs automatikus mentés vagy új epizódok ellenőrzése.

A műsorszolgáltatói adatok a TVmaze-ből származnak; nem az aktuális magyarországi streamingszolgáltatói elérhetőséget mutatják.

---

## Screenshots / Képernyőképek

### Add a series / Új sorozat hozzáadása

![TVmaze search and series selection](screenshots/03_Add_Series.png)

### Viewing languages / Megtekintési nyelvek

![Original audio, dubbing and bulk viewing marks](screenshots/04_Viewing_Languages.png)

### Caught up / Végignézett

![Caught up series and upcoming seasons](screenshots/05_Caught_Up.png)

### Completed / Befejezett

![Completed series](screenshots/06_Completed.png)

### 16 colour palettes / 16 színpaletta

![Available light and dark colour palettes](screenshots/07_Colour_Palettes.png)

### Light palette / Világos színvilág

![Ice blue light palette](screenshots/08_Light_Theme.png)

### Backup settings / Mentési beállítások

![Configurable automatic JSON backups](screenshots/09_Backup_Settings.png)

### Bilingual installer / Kétnyelvű telepítő

| Language selection / Nyelvválasztás | English installer / Angol telepítő |
| --- | --- |
| ![Installer language selector](screenshots/10_Installer_Language.png) | ![English installation wizard](screenshots/11_Installer_English.png) |

---

## Credits / Adatforrás

- Series metadata / Sorozatadatok: [TVmaze](https://www.tvmaze.com/)
- Technology / Technológia: [Tauri](https://tauri.app/) · Rust · WebView2
- Concept and logo / Koncepció és logó: bakec01
- Developed with the assistance of ChatGPT / Fejlesztés ChatGPT közreműködésével

Sorozataim is an independent application, not an official TVmaze product. Poster artwork belongs to its respective rights holders.

A Sorozataim önálló alkalmazás, nem a TVmaze hivatalos programja. A borítóképek jogai az eredeti jogtulajdonosokat illetik.

## Feedback / Visszajelzések

Bug reports, suggestions and feedback are welcome in [Issues](https://github.com/bakec01/Sorozataim/issues).

Az észrevételeket, hibajelzéseket és fejlesztési ötleteket az [Issues](https://github.com/bakec01/Sorozataim/issues) menüpontban szívesen fogadom.

**Happy watching! / Jó sorozatozást mindenkinek! 🙂**
