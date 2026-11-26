# projektlabor_N18
3D szkennelés
==============================================================
 VIDEÓ -> 3D (.obj) KÉSZÍTŐ  (Meshroom 2023.3.0 fotogrammetria)
==============================================================

MIRE JÓ?
--------
Egy vagy több videóból 3D modellt (.obj + textúra) készít.
A program kinyeri a videók legélesebb képkockáit, igény szerint
eltávolítja róluk a hátteret, majd a Meshroom fotogrammetriával
felépíti belőlük a textúrázott 3D hálót.
Az eredmény közvetlenül a Meshroom ablakában, a Windows 3D
megjelenítőjében vagy Blenderben is megnyitható.


KÖVETELMÉNYEK
-------------
- Windows 10/11 (64 bit)
- Python 3.8 vagy újabb (python.org) – telepítéskor legyen bejelölve
  a "tcl/tk and IDLE" opció és az "Add Python to PATH"
- NVIDIA videókártya CUDA támogatással (kötelező! A Meshroom 2023.3.0
  DepthMap lépése nélküle hibával leáll)
    * Gyors szint: kb. 4 GB VRAM
    * Normál szint: kb. 6 GB VRAM
    * Magas szint: kb. 8 GB VRAM
    * Maximum szint: 12 GB+ VRAM
- 16 GB RAM ajánlott (8 GB a minimum)
- Kb. 8 GB szabad hely a Meshroomnak + 5-20 GB a projektekhez
- Internetkapcsolat az első indításkor (letöltések)


ELSŐ INDÍTÁS
------------
1. Telepítsd a függőségeket (vagy bízd a programra indításkor):
      pip install -r requirements.txt
2. Indítsd el a programot:
      python "videobol_3d (5).py"
3. Ha hiányzik valamelyik Python csomag (opencv-python, piexif), a
   program IGEN/NEM ablakban megkérdezi, hogy telepítse-e őket.
4. A program ellenőrzi a Meshroom 2023.3.0-t (alapból:
   C:\Meshroom-2023.3.0). Ha még nincs telepítve, IGEN/NEM ablakban
   megkérdezi, hogy letöltse-e (kb. 1,5 GB) és kicsomagolja-e.
   (Ha már telepítve van, rákérdez, hogy felülírja-e – itt válaszd
   a NEM gombot a meglévő verzió használatához.)
   Ha a C:\ meghajtóra nincs írási jogod, indítsd rendszergazdaként,
   vagy írd át a MESHROOM_DIR értéket a programfájl elején.
5. Válaszd ki a videó(ka)t (akár többet is kijelölhetsz egyszerre).
6. Válassz minőségi szintet (alapértelmezett: gyors).
7. Válaszd ki, hogy a program vágja-e ki a tárgyat a háttérből
   (lásd lent: HÁTTÉR ELTÁVOLÍTÁSA).
8. Válaszd ki a célmappát, ahova a kész modell kerül.
9. Ha kértél háttéreltávolítást, a program megnyit egy előnézeti
   képet a kivágásról, és megkérdezi, hogy jó-e.
10. Várd meg a végét (percek – órák, a minőségtől függően).
11. A folyamat végén a program felajánlja a projekt megnyitását a
    Meshroom felületén (projekt.mg), vagy a kész .obj megnyitását
    a Windows alapértelmezett 3D nézegetőjében.
    Blenderben: File > Import > Wavefront (.obj) > texturedMesh.obj


MINŐSÉGI SZINTEK (a program ezeket automatikusan beállítja)
-----------------------------------------------------------
Szint     Képkocka/mp  Max. képméret  DepthMap  Textúra   Leírás
gyors     1            1280 px        1/4       2048      teszthez (alap)
normál    2            2048 px        1/2       4096      jó egyensúly
magas     2            3000 px        1/2       8192      AJÁNLOTT
maximum   3            eredeti        1/1       8192      12+ GB VRAM

Minden szintnél be van kapcsolva még:
- kép-illesztés videóhoz (SequentialAndVocabularyTree)
- csak a legnagyobb összefüggő háló marad meg (a lebegő "szemét" törlődik)
- textúra lyukainak kitöltése, egyetlen PNG textúrafájl (useUDIM=False)

Automatikus hibakezelés és visszalépés:
- Ha egy paraméter nem létezik az adott Meshroom verzióban (KeyError),
  a program automatikusan kihagyja azt, és a többi beállítással
  újraindítja a futtatást.
- Ha a Meshroom hibával leáll (általában kevés videómemória miatt),
  a program felajánlja az újrapróbálást alapbeállításokkal (a már
  elkészült lépéseket nem számolja újra).


A LEGJOBB EREDMÉNY ÉRDEKÉBEN – FELVÉTELKÉSZÍTÉS
-----------------------------------------------
Az eredmény minősége 80%-ban a videón múlik!

- VILÁGÍTÁS: egyenletes, lágy fény (felhős idő vagy árnyékban
  készült felvétel ideális). Kerüld az éles árnyékokat és a
  közvetlen napfényt. Ne változzon a fény a felvétel közben.
- MOZGÁS: lassan, egyenletesen mozogj a tárgy KÖRÜL (kör alakban),
  ne csak egy pontból forgasd a kamerát. A tárgyat ne mozdítsd
  közben (vagy forgasd a tárgyat egy egyszínű háttér előtt – de
  akkor a háttérnek is mozognia kell vele, ezért inkább a kamerát
  mozgasd).
- ÁTFEDÉS: két egymás utáni képkocka legalább 70-80%-ban fedje
  egymást. Gyors mozdulatok = homályos képkockák = rossz modell.
- TÖBB MAGASSÁG: vegyél fel 2-3 kört: szemmagasságból, felülről
  (kb. 45 fok) és alacsonyabbról. Több videó is megadható egyszerre.
- FÓKUSZ / EXPOZÍCIÓ: ha lehet, zárd le az élességet és az
  expozíciót (telefonon: hosszan nyomd a kijelzőt – AE/AF lock),
  hogy ne változzon felvétel közben.
- FELBONTÁS: 4K videó / 30 fps a legjobb. Kapcsold ki a
  képstabilizálást, ha lehet (torzítja a geometriát).
- FELÜLET: a fényes, átlátszó, tükröző és egyszínű (textúra nélküli)
  felületeket a fotogrammetria nem szereti. Segít: matt spray
  (pl. krétaspray / dryshampoo), vagy olvasható mintás háttér
  (újságpapír a tárgy alatt, hogy legyen mit követnie a programnak).
- HÁTTÉR: ha NEM használsz háttéreltávolítást, sok, jól látható
  részlet a háttérben (nem egyszínű fal) segít a kamerák pontos
  kiszámításában. Ha használsz, akkor a tárgy legyen a kép közepén,
  és lehetőleg különüljön el a háttértől.


HÁTTÉR ELTÁVOLÍTÁSA (a tárgy kivágása)
---------------------------------------
Ha bekapcsolod, a program minden kinyert képkockán megkeresi a tárgyat,
a hátteret (a szobát) pedig semleges szürkére cseréli. Így a Meshroom
csak a tárgyat rekonstruálja, a végeredményben nem lesz ott a szoba.

Két módszer közül választhat a program:
- AI (rembg / U2-Net): pontosabb. Telepítéséhez a program IGEN/NEM
  ablakban rákérdez (pip, több száz MB; első használatkor letölti a
  modellt – ha már megvan a nagy u2net.onnx fájl a gépen, azt használja,
  egyébként a gyorsan letölthető, ~5 MB-os u2netp modellt).
- GrabCut (OpenCV): beépített, nem kell hozzá letöltés, de kevésbé
  pontos. Ez az alapértelmezett, ha nemet mondasz az AI-ra, vagy ha az
  AI csomag nem települ / nem töltődik be.

FONTOS FELTÉTELEK:
- A tárgy végig a kép KÖZEPÉN legyen, és legyen jól elkülöníthető a
  háttértől (színben / fényességben). Ideális: egyszínű, a tárgytól
  eltérő színű felületen (asztal, papír) áll a tárgy.
- Az olyan képkockákat, ahol nem található tárgy (vagy kitölti a teljes
  képet), a program automatikusan kihagyja.
- A program a kivágás után előnézeti képet (hatter_elonezet.jpg a
  projektmappában) mutat. Ha rossz, választhatod a folytatást
  háttéreltávolítás nélkül, vagy kiléphetsz és újraforgathatsz.
- Ha a tárgynak kevés a mintázata (sima, egyszínű), a háttér nélkül
  a kamerák követése (StructureFromMotion) nehezebb lehet, mert a
  szoba részletei is segítették. Ha a Meshroom "nem tudott kamerákat
  számolni" jellegű hibával áll le, futtasd újra háttéreltávolítás
  nélkül.


iPHONE 13 MINI BEÁLLÍTÁSOK
--------------------------
A program alapból az iPhone 13 mini fő (széles) kamerájára van
beállítva. Az iPhone 13 mini kamerái 35 mm-es egyenértékben:
    fő kamera: 26 mm,  ultraszéles (0,5x): 13 mm
A videó 16:9 arányú, a Meshroom pedig a program által írt hamis
(teljes képkockás, 36 mm-es) szenzorhoz számol, ezért a programban
használt pontos értékek: fő kamera 27 mm, ultraszéles 13,5 mm.
Ha az ultraszéles kamerával forgattál, írd át a program elején:
    IPHONE_LENS = "ultraszéles"
Egy modellhez mindig ugyanazzal a kamerával készült videókat használd.

Beállítások az iPhone-on (Beállítások > Kamera):
- Videórögzítés: 4K, 30 fps (a 60 fps felesleges, csak nagyobb fájl)
- Formátumok: "Legkompatibilisebb" (H.264), ez biztosan beolvasható
  Windowson is. A "Nagy hatékonyság" (HEVC) is működhet, de
  régebbi Windowson codec hiányozhat.
- HDR videó: KAPCSOLD KI (Videórögzítés / Formátumok alatt). A Dolby
  Vision HDR videó színei a feldolgozás során kimosódnak.
- Kamera: ne használd a Mozi (Cinematic) módot, sima Videó módban
  forgass.
- Élesség és expozíció rögzítése: nyomd hosszan a kijelzőn a tárgyat,
  amíg megjelenik az "AE/AF zárolás".
- Lencsék: a fő kamera (1x) a legélesebb, ezt használd. Az
  ultraszélest csak szűk helyen, mert zajosabb és torzabb.
- Ha lehet, tartsd a telefont vízszintesen (fekvő), így több
  látható a tárgyból.
- Az iPhone videót a program közvetlenül beolvassa (.mov / .mp4).
  Ha a program nem tudja megnyitni a videót, konvertáld H.264
  .mp4-re (pl. HandBrake) és használd azt.


MESHROOM KÉZI BEÁLLÍTÁSOK (ha a Meshroom felületét használod)
-------------------------------------------------------------
A program elmenti a projektet a C:\3D_Projekt\<videónév>_multi\projekt.mg
fájlba, így bármikor megnyithatod a Meshroom.exe-ben. Ha kézzel
finomítanád a beállításokat, ezeket érdemes módosítani:

FeatureExtraction
  Describer Types: sift (+ akaze, ha kevés a textúra)
  Describer Preset: high (vagy ultra)
  Describer Quality: high
ImageMatching
  Method: SequentialAndVocabularyTree (videóhoz)
DepthMap
  Downscale: 2 (vagy 1, ha van 12+ GB VRAM)
Meshing
  Max Points: 5 000 000 (kevesebb a gyorsabb futáshoz)
MeshFiltering
  Keep Only the Largest Mesh: be
  Smoothing Iterations: 5 (simább felület; kevesebb = élesebb részletek)
Texturing
  Texture Side: 8192
  Downscale: 1
  Fill Holes: be
  Use UDIM: ki (egyetlen textúrafájlhoz)
  Color Mapping File Type: png

A beállítások módosítása után a Meshroomban a "Start" gombbal
csak a megváltozott lépések számolódnak újra.


HIBAELHÁRÍTÁS
-------------
- "Nem találtam kész 3D modellt": a Meshroom valamelyik lépése
  hibával leállt. Nézd meg a konzol kimenetét. Leggyakoribb okok:
    * nincs NVIDIA kártya / elavult driver  -> frissítsd a drivert
    * kevés VRAM  -> alacsonyabb minőségi szint
    * a kamerák számítása (StructureFromMotion) nem sikerült
      -> homályos / kevés / nem átfedő képkockák; vegyél fel újat
      lassabb, egyenletesebb mozgással
- A modellnek lyukai vannak: az adott részről nem volt elég kép.
  Vegyél fel további videót arról a szögből és add hozzá.
- Szétesett / "kettőzött" modell: a tárgy elmozdult, vagy
  változott a fény felvétel közben.
- A kész modell nagy: Blenderben használd a Decimate modifiert.
- Köztes adatok: C:\3D_Projekt\<videónév>_multi\ (képkockák,
  MeshroomCache, projekt.mg) – ha már nincs rá szükséged,
  nyugodtan törölheted (több GB lehet).
- Ugyanazt a projektet újrafuttatva a Meshroom a már kész lépéseket
  nem számolja újra (gyorsabb).


FÁJLOK
------
videobol_3d (5).py   A program
readme.txt           Ez a leírás
requirements.txt     Szükséges Python csomagok listája
