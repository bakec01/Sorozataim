# Sorozataim

Free desktop TV series and episode tracker for Windows.

Ingyenes, kompakt Windows sorozatkövető – borítók, évadok, részek.

[English](#english) · [Magyar](#magyar) · [Screenshots / Képernyőképek](#screenshots--képernyőképek)

**[⬇ Download / Letöltés – Sorozataim V4.4.0 Final (Windows x64)](https://github.com/bakec01/Sorozataim/releases/latest)**

English and Hungarian interface and installer · Powered by TVmaze

![Magyar főképernyő – Grafit](screenshots/01_Fokepernyo.png)

## English

Sorozataim is a free Windows desktop application for organizing TV series, tracking watched episodes and keeping separate records of viewing languages. It is not a streaming, playback or download application. No account is required.

![English main screen – Ice blue](screenshots/02_Main_screen.png)

### What's new in V4.4.0 Final

- Redesigned series layout: the left column contains the cover, and the header combines the series title, personal viewing status, year, official status, upcoming season and original broadcaster or streaming platform.
- Three coordinated view sizes: Small, Large and Extra large, including covers, episode cards, flags, check marks and season tabs.
- Full available window width, including wider QHD and 4K layouts (checked in browser simulation; native Windows testing performed at Full HD).
- Consistent typography and controls across the existing 16 colour palettes and both interface languages.
- Improved handling of undated, empty TVmaze seasons for ended or cancelled series, avoiding misleading upcoming-season tabs and notifications while preserving saved viewing data, manually added seasons and genuine upcoming seasons.
- Corrected the English “Original audio” label.
- Improved stable-release detection: the application no longer offers its own version as an update; 4.4.0 beta builds can detect the final release.

### Main features

- Add series with TVmaze search by title, premiere year or TVmaze ID, with cover art and metadata.
- Track episodes individually or mark a whole released season.
- Independently mark the languages in which episodes were watched, including original audio, Hungarian and additional selected languages.
- View seasons, official series status, known premiere dates and original broadcaster or streaming platform.
- Receive notifications of newly detected seasons, episodes, premieres, status and date changes during TVmaze checks.
- Edit titles and notes, customize series and season covers, add seasons manually and search your collection.
- Sort by recently watched or use manual order; choose a default start view.
- Choose from 16 colour palettes (8 light and 8 dark) and three view sizes.
- Export and restore JSON backups; optionally save automatic backups every five minutes while the app is running and data has changed. Choose a backup folder and the number of automatic backups to retain.
- Check for new stable versions on GitHub and open their download page.

### Collection views

| View | Description |
| --- | --- |
| All | The entire collection |
| Watching | Series currently being watched |
| Watchlist | Series saved for later |
| Caught up | All released episodes watched, with the series not definitively ended |
| Completed | Finished series whose episodes have all been watched |

### Installation and updates

1. Download the Windows x64 setup EXE from the [latest release](https://github.com/bakec01/Sorozataim/releases/latest).
2. Run the installer and select English or Hungarian.
3. Launch Sorozataim; add series or restore an existing JSON backup.

The application uses Microsoft Edge WebView2. Node.js, Rust and other development tools are not required to run the compiled application.

Before updating an existing installation, make a manual JSON backup, close Sorozataim and run the new installer. Existing application data is designed to be retained. Do not remove the application's data when updating. If upgrading from a 4.4.0 beta, the installer may offer to reinstall the same numeric version; this is expected.

The installer is not digitally signed, so Windows may display a security warning. Only download it from the official repository.

### Data and privacy

No registration is needed. Your collection and viewing history are stored locally. JSON backups let you move your data between computers. Internet access is used for TVmaze metadata, remote cover images and GitHub update checks; previously saved data can be used offline. Automatic checks and backups do not run while the application is closed.

Broadcaster and streaming-platform labels refer to the original broadcaster or platform, not necessarily present-day availability in a particular country.

## Magyar

A Sorozataim egy ingyenes Windows-asztali alkalmazás sorozatok rendszerezésére, a megtekintett epizódok és a megtekintés nyelvének követésére. Nem videólejátszó, streaming- vagy letöltőprogram. Használatához nem szükséges regisztráció.

### Újdonságok a V4.4.0 Final verzióban

- Megújult elrendezés: bal oldalon csak a borító látható, a fejlécben pedig egységesen jelenik meg a cím, a saját nézési állapot, az évszám, a hivatalos státusz, a következő évad és az eredeti műsorszolgáltató.
- Három összehangolt nézetméret: Kicsi, Nagyobb és Extra nagy. A borítók, epizódkártyák, zászlók, pipák és évadfülek együtt méreteződnek.
- A lista a rendelkezésre álló teljes ablakszélességet kihasználja, QHD és 4K felbontásnál is (böngészős szimulációban ellenőrizve; natív Windows-próba Full HD-ban).
- Egységes tipográfia és kezelőgombok a meglévő 16 színpalettával, magyar és angol felületen.
- A lezárt vagy elkaszált sorozatok téves, dátum és tényleges epizód nélküli TVmaze-évadainak intelligensebb szűrése. A mentett nézési adatok, a kézzel felvett és a valódi közelgő évadok megmaradnak.
- Az eredeti nyelv angol megnevezésének javítása (Original audio).
- Pontosabb stabilverzió-ellenőrzés: a program nem ajánlja fel önmagát frissítésként, a 4.4.0 béták pedig felismerik a végleges kiadást.

### Főbb funkciók

- Sorozatok hozzáadása TVmaze-kereséssel cím, premierév vagy TVmaze-azonosító alapján, borítókkal és sorozatadatokkal.
- Epizódok egyenkénti és teljes megjelent évadok együttes kipipálása.
- Független nyelvi jelölések: eredeti nyelv, magyar és további választható nyelvek.
- Évadok, hivatalos sorozatstátusz, ismert premierdátumok, eredeti televíziós vagy streaming-műsorszolgáltató megjelenítése.
- Értesítések a TVmaze-ellenőrzések során észlelt új évadokról, epizódokról, premierekről, státusz- és dátumváltozásokról.
- Saját címek, jegyzetek, sorozat- és évadborítók, kézzel felvehető évadok, keresés.
- Legutóbb pipált sorozatok szerinti vagy kézi sorrend, választható kezdőnézet.
- 16 színpaletta (8 világos és 8 sötét), három nézetméret.
- JSON-mentés és visszaállítás; opcionális automatikus mentés ötpercenként, ha az alkalmazás fut és az adatok megváltoztak. Beállítható mentési mappa és a megtartandó automatikus mentések száma.
- Stabil verziók ellenőrzése és letöltési oldal megnyitása a GitHubon.

### Listanézetek

| Nézet | Jelentés |
| --- | --- |
| Összes | A teljes gyűjtemény |
| Nézés alatt | Az éppen nézett sorozatok |
| Megnézendő | Későbbre elmentett sorozatok |
| Végignézett | Minden megjelent rész megtekintve, de a sorozat még nincs végleg lezárva |
| Befejezett | Lezárult és teljesen megnézett sorozatok |

### Telepítés és frissítés

1. Töltsd le a Windows x64 telepítő EXE-t a [legújabb kiadásból](https://github.com/bakec01/Sorozataim/releases/latest).
2. Indítsd el a telepítőt, válassz magyar vagy angol nyelvet.
3. Indítsd el a Sorozataimat, adj hozzá sorozatokat vagy tölts vissza meglévő JSON-mentést.

A program a Microsoft Edge WebView2 összetevőt használja. A kész alkalmazás futtatásához nincs szükség Node.js-re, Rustra vagy egyéb fejlesztői eszközökre.

Frissítés előtt készíts kézi JSON-mentést, zárd be a programot, majd futtasd az új telepítőt. A frissítés célja a meglévő alkalmazásadatok megőrzése; ne töröld az alkalmazás adatait. A 4.4.0 bétáról frissítve a telepítő felajánlhatja az azonos numerikus verzió újratelepítését; ez normális.

A telepítő nincs digitálisan aláírva, ezért a Windows figyelmeztetést jeleníthet meg. Kizárólag a hivatalos GitHub-tárolóból töltsd le.

### Adatok és adatvédelem

Nincs szükség regisztrációra. A sorozatlista és a nézési előzmények helyben tárolódnak. A JSON-mentés számítógépek közötti átvitelre is használható. Internetkapcsolat a TVmaze-adatokhoz, távoli borítókhoz és GitHub-frissítéskereséshez szükséges; a korábban elmentett adatok offline is használhatók. Bezárt programnál nem fut automatikus ellenőrzés vagy mentés.

A műsorszolgáltató az eredeti vetítő televíziós csatornát vagy streamingplatformot jelzi, nem feltétlenül az aktuális magyarországi elérhetőséget.

## Screenshots / Képernyőképek

### Watchlist / Megnézendő – Classic grey / Klasszikus szürke

![Watchlist – Classic grey, Extra large](screenshots/03_Watchlist.png)

### Caught up / Végignézett – Graphite / Grafit

![Caught up – Graphite, Extra large](screenshots/04_Caught_up.png)

### Completed / Befejezett – Ice blue / Jegeskék

![Befejezett sorozatok – Jegeskék, Kicsi](screenshots/05_Completed.png)

### Backup settings / Mentési beállítások – Peach cream

![Backup settings – Peach cream](screenshots/06_Backup_settings.png)

## Credits / Adatforrás

- TV series metadata / Sorozatadatok: [TVmaze](https://www.tvmaze.com/)
- Desktop framework / Asztali keretrendszer: [Tauri](https://tauri.app/), Rust, WebView2
- Concept and logo / Ötlet és logó: bakec01
- Developed with the assistance of ChatGPT / ChatGPT közreműködésével készült.

Sorozataim is an independent application, not an official TVmaze product. Series posters and other third-party assets belong to their respective rights holders.

A Sorozataim független alkalmazás, nem a TVmaze hivatalos terméke. A borítók és más külső tartalmak jogai az eredeti jogosultakat illetik.

## Feedback / Visszajelzések

Suggestions and bug reports / Ötletek és hibajelzések: [GitHub Issues](https://github.com/bakec01/Sorozataim/issues).

Happy watching! · Jó sorozatozást!
