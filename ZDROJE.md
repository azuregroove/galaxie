# Zdroje dat a licence

Evidence katalogů, ze kterých mapa čerpá. Aktualizovat s každým novým katalogem.

## Konstanty

| Veličina | Hodnota | Zdroj |
|---|---|---|
| Vzdálenost Slunce od centra R₀ | 8,15 ± 0,15 kpc (≈ 26 580 ly) | Reid et al. 2019, ApJ 885, 131 ([arXiv:1910.03357](https://arxiv.org/abs/1910.03357)) |
| Severní pól ekliptiky | l = 96,385°, b = 29,806° | přepočet astropy (prototyp) |
| Spirální ramena | 7 ramen, logaritmické spirály se zlomem (β_kink, R_kink, ψ<, ψ>, šířka, rozsah β) | Reid et al. 2019, tab. 2 – **převzato z knihovny SpiralMap 0.27** (Prusty & Khanna 2025, MIT, https://github.com/Abhaypru/SpiralMap), **10. 10. 2026 ověřeno přímo v článku** (arXiv:1910.03357, tab. 2 na s. 44 – všech 7 ramen souhlasí ve všech sloupcích, model předpokládá R0 = 8,15 kpc); ověřeno i proti maserům z tab. 1 (CDS J/ApJ/885/131, `pipeline/overit_ramena.py`), Perseus navíc shodně citován v práci o rameni Persea (2026, ApJ, doi:10.3847/1538-4357/ae64f5). |
| Obyvatelná zóna | S_eff(Teff) – polynom 4. stupně, konzervativní (runaway – maximum greenhouse) a optimistická (recent Venus – early Mars); L = R² (Teff / 5772 K)⁴ | Kopparapu et al. 2014, ApJ 787, L29 – koeficienty z původního kódu autorů, CDS J/ApJ/787/L29 (`HZs.f90`); kontrola: Slunce 0,95–1,68 au. Platí 2 600–7 200 K, do ±200 K extrapolováno s označením |
| Velikostní třídy planet | Země < 1,25 R⊕ ≤ super-Země < 2 ≤ Neptun < 6 ≤ Jupiter < 15 ≤ větší | Borucki et al. 2011, ApJ 736, 19 (abstrakt, ADS 2011ApJ...736...19B) |
| Rychlost Voyageru 1 (doba cesty v kartě) | 16,92 km/s vůči Slunci | JPL Horizons, cíl −31, vektory vůči Slunci (500@10) k 1. 10. 2026 (auto a letadlo z karty odebrány 3. 10. – Ráďa) |
| Světelný rok | 9 460 730 472 580,8 km | IAU (juliánský rok × c) |
| Ramena z dat Gaia (přepínač „Gaia“) | mřížky nadhustoty mladých hvězd ±6 kpc kolem Slunce, krok 0,1 kpc | Poggio et al. 2021, A&A 651, A104 (Gaia EDR3, horní hlavní posloupnost); Gaia Collaboration, Drimmel et al. 2023, A&A 674, A37 (Gaia DR3, OB) – mřížky z balíku SpiralMap 0.27, `pipeline/gaia_ramena.py`. Licence: balík včetně datových souborů pod MIT (LICENSE.md v balíku, copyright Prusty & Khanna 2025, ověřeno 2. 10. 2026); autoři žádají citovat arXiv:2506.11383 a jednotlivé modely. Licence dat Gaia (ESA) z cloudu neověřena. Orientace os ověřena: vzájemná korelace map 0,68 jen bez převrácení (převrácené 0,06–0,22), nadhustota kladná podél ramen Reid 2019 |
| Výška Slunce nad rovinou disku | 20,8 ± 0,3 pc; centrum v poloze Sgr A* (l = 359,94416°, b = −0,04617°) | Bennett & Bovy 2019, MNRAS 482, 1417 (arXiv:1809.03507) – **ověřeno v abstraktu 10. 10. 2026**; poloha Sgr A* jako v astropy Galactocentric (Reid & Brunthaler 2004). Heliocentrické vrstvy zůstávají v galaktických osách, kulisa, ramena, střed, mřížka a rozměry se natočí o ~0,15° (`src/core/coords.ts`, `galactic`); karty počítají výšku a vzdálenost od centra v rovině disku |
| Gouldův pás (vrstva Okolí) | kružnice r = 337 pc (průměr poloos 358 a 316 pc) kolem (−82, 39, −25) pc, sklon 21,4 ± 0,9°, výstupní uzel ℓ = 319,4 ± 2,3° | Dzib et al. 2018, ApJ 867, 151 (arXiv:1810.01917, odd. 4) – **ověřeno v textu 10. 10. 2026**; směr delší poloosy v rovině pásu článek neudává → kružnice. Kontrola: prstenec prochází u Orionu (ℓ 215°, b −23°, 379 pc). Existence pásu sporná: Pantaleoni González et al. 2026, arXiv:2604.13225 (v recenzi A&A) – „3D asterismus“; uvedeno v kartě |
| Příčka (kulisa Galaxie) | úhel 27° ke spojnici Slunce–centrum, blízký konec v 1. kvadrantu (l > 0); rozložení bodů schematické | úhel = boule/příčka 27 ± 2° (Wegg & Gerhard 2013, MNRAS 435, 1874, arXiv:1308.0593 – **ověřeno v abstraktu 10. 10. 2026**); dlouhá příčka 28–33°, poloviční délka 5,0 ± 0,2 kpc (Wegg, Gerhard & Portail 2015, MNRAS 450, 4050, arXiv:1504.01401 – **ověřeno v abstraktu 10. 10. 2026**) kreslí vrstva Střed (30°). Tvar oblaku bodů v kulise zůstává ilustrativní |
| Průměr disku | izofota D25 (25 B-mag/arcsec²) = 26,8 ± 1,1 kpc = 87 400 ly | Goodwin, Gribbin & Hendry 1998 (The Observatory 118, 201; arXiv:astro-ph/9704216, odd. 3: exponenciální disk μ₀ = 22,1 B-mag/arcsec², h = 5,0 kpc podle van der Kruita 1987, 1990) – **ověřeno v článku 10. 10. 2026**. Je to fotometrický okraj, ne konec disku: hvězdy disku sahají dál |
| Tloušťka disku (úsečky v Rozměrech) | ± škálová výška u Slunce: tenký 300 ± 50 pc, tlustý 900 ± 180 pc (hustota klesne na 1/e); radiální škálová délka 2,6 ± 0,5 kpc a 2,0 ± 0,2 kpc | Bland-Hawthorn & Gerhard 2016, ARA&A 54, 529 (arXiv:1602.07702, odd. 5.1.3 a 5.2.2) – **ověřeno v článku 10. 10. 2026**. Dřívější hodnoty z prototypu (700–1 500 ly tenký, ~8 500 ly tlustý) nahrazeny |

## Katalogy

### Exoplanety – NASA Exoplanet Archive, PSCompPars
- Web: https://exoplanetarchive.ipac.caltech.edu/ (TAP, tabulka `pscomppars`)
- Stav 29. 9. 2026: 6 372 planet, 6 344 se vzdáleností, 4 779 hostitelských systémů, nejvzdálenější 8 500 pc (ověřeno dotazem TAP).
- Stav 1. 10. 2026 (staženo 17:41 UTC z cloudu): 6 375 planet, 6 347 se vzdáleností, 4 780 systémů, nejvzdálenější 8 500 pc.
- Licence: veřejná data NASA/Caltech-IPAC. Archiv žádá citaci:
  > This research has made use of the NASA Exoplanet Archive, which is operated by the California Institute of Technology, under contract with the National Aeronautics and Space Administration under the Exoplanet Exploration Program.
- Znění ověřeno 2. 10. 2026 na https://exoplanetarchive.ipac.caltech.edu/docs/acknowledge.html; archiv navíc žádá citovat Christiansen et al. (2025), PSJ (nahrazuje Akeson et al. 2013).
- Pozor: PSCompPars skládá parametry z více publikací, nemusí být vzájemně konzistentní. Hvězdné parametry
  bereme z první vyplněné planety systému (abecedně).
- Poloha: RA/Dec → l, b přes astropy (kontrola proti `glon/glat` archivu, tolerance 0,01°), vzdálenost `sy_dist`.

### Černé díry – ruční výběr z prototypu + BlackCAT
- Ruční seznam (39 objektů): vzdálenosti a hmotnosti z Wikipedie (CC BY-SA 4.0).
- Polohy ověřené proti SIMBADu přes CDS Sesame (zrcadlo `vizier.cds.unistra.fr`, 30. 9. 2026, `pipeline/overit_simbad.py`):
  položky z Wikipedie sedí do ~2″; 13 poloh (dřív odvozených z označení nebo nepřesných) převzato přímo ze SIMBADu
  (possrc `simbad`); dvě hvězdy v NGC 3201 mají polohu středu kupy (possrc `kupa`).
- Kandidáti: BlackCAT – Corral-Santana J. M. et al. 2016, A&A 587, A61 (bibcode 2016A&A...587A..61C),
  CDS `J/A+A/587/A61`, tabulka `tablea1.dat` (57 rentgenových tranzientů, VizieR doi:10.26093/cds/vizier.35870061).
  18 se shoduje s ručním seznamem (poloha do 15″), 39 nových je v mapě jako „Kandidát“, 14 z nich se vzdáleností.
  Vzdálenost bereme jen bez meze nebo s „~“; meze („<“, „>“) jsou jen v textu karty.
  Z BlackCATu jsou i vzdálenosti XTE J1859+226 (12,5 ± 1,5 kpc) a H 1705-25 (8,6 ± 2,1 kpc).
- Pozor: verze ve VizieR je stav 2016; web BlackCAT s novějšími objekty je z cloudu nedostupný.
- Licence VizieR: metadata odkazují na https://cds.unistra.fr/vizier-org/licences_vizier.html – **text neověřen** (stránka z cloudu nedostupná).
- Sgr A* a 1E 1740.7-2942 umístěny do vzdálenosti R₀.

### Sluneční soustava – NASA/JPL Solar System Dynamics
- Planety: Keplerovské elementy pro přibližné polohy planet, tabulka 1 (1800–2050, E. M. Standish),
  https://ssd.jpl.nasa.gov/planets/approx_pos.html. Proti JPL Horizons k 30. 9. 2026: odchylka směru 0,06′ (Merkur) až 4,4′ (Saturn).
- Poloměry planet: https://ssd.jpl.nasa.gov/planets/phys_par.html (střední poloměr); Slunce a Pluto z Horizons.
- Trpasličí planety (Ceres, Pluto, Eris, Haumea, Makemake): SBDB API, oskulační elementy v plné přesnosti; průměr jen Ceres.
- Měsíce (459): seznam, periody a poloměry (46) ze https://ssd.jpl.nasa.gov/sats/elem/ a /sats/phys_par/;
  dráhy z Horizons (oskulační elementy k 2026-01-01, 2026-01-11, 2027-01-01 vůči ekliptice J2000 → střední pohyb
  a stáčení uzlu). Tabulkové střední elementy samotné nesedí u Saturnových měsíců ani k epoše (Titan ~157°),
  proto jen záloha (1 měsíc: Daphnis). Kontrola 25 náhodných měsíců: dnes do 6,4°, za 5 let malé nepravidelné až desítky stupňů.
- **Licence: FAQ JPL SSD na otázku „chci zveřejnit informace z vašeho webu na svém, potřebuji svolení?“ odpovídá
  „The short answer is yes“** a odkazuje na copyright JPL (https://www.jpl.nasa.gov/copyrights.cfm – z cloudu nedostupné).
  **Před zveřejněním (etapa 6) napsat JPL SSD** a popsat použití; do té doby jen lokální vývoj.
- Planetky a komety (vzorek 3 187 těles, `pipeline/mala_telesa.py`): SBDB Query API
  (https://ssd-api.jpl.nasa.gov/doc/sbdb_query.html), oskulační heliocentrické elementy vůči ekliptice J2000, plná přesnost.
  Výběr po skupinách (podle samotného H by vyšla skoro jen TNO): hlavní pás a okolí H ≤ 11 (1 185, bez Ceres),
  NEO H ≤ 17,75 (883), trojáni H ≤ 11 (214), kentauři H ≤ 10 (154), TNO H ≤ 5,5 (232, bez trpasličích planet),
  všechny číslované komety bez úlomků (516), 38 ručně vybraných (cíle sond, slavné komety), z toho 3 mezihvězdná tělesa.
  Třídy drah podle https://ssd-api.jpl.nasa.gov/doc/sbdb_filter.html.
  540 těles se starou epochou (hlavně komety, dráha k poslednímu průchodu přísluním) má elementy z Horizons k 2026-01-01.
  Kontrola 14 těles proti Horizons (`--overit`): k 30. 9. 2026 do 0,3′; roky 2016/2036 obvykle do jednotek až desítek ′,
  1990/2050 až stupně; Apophis po průletu u Země 2029 a 67P mimo o desítky stupňů (dvoučásticový model bez poruch).
  ʻOumuamua: Horizons elementy nevrátil, použita dráha ze SBDB. MPC (minorplanetcenter.net) je z cloudu blokované.
  Licence: stejná jako u ostatních dat JPL SSD (viz výše – svolení před zveřejněním).
- Prstence Saturnu (pohled Soustava, 9. 10. 2026): **rovina** = rovník Saturnu; pól Laplaceovy roviny vnitřních měsíců
  (sklon k rovníku 0,0°) RA 40,6°, Dec 83,5° (ICRF) z https://ssd.jpl.nasa.gov/sats/elem/ (Jacobson 2022, AJ 164, 199).
  Kontrola přes vektory Horizons (Saturn z Země): úhel otevření prstenců 23. 3. 2025 vychází 0,02° (průchod rovinou
  prstenců), 16. 10. 2017 27,0°. **Poloměry** hlavních prstenců C 74 658–91 975 km, B 91 975–117 507 km,
  A 122 340–136 780 km podle NASA Saturnian Rings Fact Sheet
  (https://nssdc.gsfc.nasa.gov/planetary/factsheet/satringfact.html, ověřeno z PC 9. 10. 2026; dřívější hodnoty zpaměti
  se lišily o 25–170 km).
  Od 9. 10. 2026 (krok b) se prstence kreslí texturou Solar System Scope „2k saturn ring alpha“ (CC BY 4.0, Commons,
  SHA-1 ověřené): radiální řez RGBA, alfa = neprůhlednost. Převod na km je odvozený: vnitřní okraj B (91 975 km) a vnější
  okraj A (136 780 km) najité v profilu alfy → řez pokrývá 69 432–141 120 km; nezávislá kontrola: Cassiniho dělení
  (117 507–122 340 km) pak vychází na pixely 1373–1511, v textuře je propad na 1372–1508. Stín planety na prstencích a prstenců na planetě je geometrický (paprsek ke Slunci).
- **Textury planet** (pohled Soustava, 9. 10. 2026, `pipeline/textury.py`): Solar System Scope
  (https://www.solarsystemscope.com/textures/), **CC BY 4.0**, soubory převzaté z Wikimedia Commons
  („Solarsystemscope texture 2k …“; licence, autor a SHA-1 ověřené přes Commons API). Popis autora: „based on NASA
  elevation and imagery data with colours slightly more saturated and gaps filled with similar fictional terrain“ –
  v aplikaci uvedeno u planety a v poznámkách. Úprava: verze 1024 × 512 pro dotyková zařízení. Venuše = oblačná
  atmosféra, Země = povrch + mraky + noční světla („2k earth nightmap“, SHA-1 ověřené). Trpasličí planety mají na Commons
  jen „fictional“ textury → nepoužité.
- **Mapy měsíců, Pluta a Charonu** (9. 10. 2026, `pipeline/textury.py`, krok b) – volné dílo NASA/USGS, u tělesa uvedený autor:
  - Měsíc: Solar System Scope „2k moon“ (CC BY 4.0, Commons)
  - Io, Ganymed, Kallisto: USGS Astrogeology, globální mozaiky Galileo SSI + Voyager 1 km/px, GeoTIFF z
    https://planetarymaps.usgs.gov/mosaic/ (Io_GalileoSSI-Voyager_Global_Mosaic_1km.tif,
    Ganymede_/Callisto_Voyager_GalileoSSI_global_mosaic_1km.tif; SHA-1 připnuté v pipeline); střed mapy z GeoTIFF klíče
    ProjCenterLong: Io 0°, Ganymed a Kallisto 180°
  - Europa: od 12. 10. 2026 USGS `mosaic/Europa_Voyager_GalileoSSI_global_mosaic_500m.tif` (S3, 193 MB, SHA-1
    ed44fef6…, ProjCenterLong 180°); kontrola: Pwyll, Conamara Chaos, Callanish, Tyre z gazetteeru sedí. Dřív Commons
    „Europa Voyager GalileoSSI global mosaic.jpg“ (jen 1024 × 512)
  - Enceladus: Commons „Enceladus Color Map.jpg“ (PIA18435, NASA/JPL-Caltech/SSI/LPI, barvy rozšířené do UV a IR)
  - Titan: Commons „Titan map April 2011 full.png“ (PIA14908, Cassini ISS 938 nm; podle popisu střed 180° z. d.)
  - Triton: Commons „Triton map no grid.jpg“ (Voyager 2, P. Schenk/LPI)
  - Pluto: Commons „Pluto color mapmosaic.jpg“ (New Horizons; podle popisu Sputnik Planitia uprostřed → střed 180°)
  - Charon: Commons „Charon map iau1803c.jpg“ (New Horizons, NASA/JHU APL/SwRI)
  - Kontrola středu a orientace: polohy útvarů z gazetteeru IAU/USGS (shapefily *_nomenclature_center_pts z
    asc-planetarynames-data) zakreslené do hotových map – sedí Loki, Pwyll, Conamara, Galileo Regio, Osiris, Tros,
    Valhalla, Asgard, Xanadu, Shangri-La, Kubrick Mons, Argo Chasma, Dorothy, Tombaugh Regio, Damascus Sulcus.
    Úpravy: zmenšení, pootočení o 180° délky (aby měly všechny mapy uprostřed nultý poledník), nesnímkované (černé)
    oblasti vyplněné průměrnou barvou mapy. Ceres bez mapy (na Commons jen barevná topografie Dawn, ne vzhled).
  - **Doplněno 11. 10. 2026** (`pipeline/textury.py`, SHA-1 připnuté, cache `pipeline/raw/textury`, ~460 MB jen napoprvé):
    USGS Astrogeology – soubory na S3 `https://asc-pds-services.s3.us-west-2.amazonaws.com/` (sem přesměrovává
    planetarymaps.usgs.gov/mosaic/), volné dílo (NASA/JPL/SSI, DLR zpracování):
    Mimas `wms_basemaps/Saturn/Mimas/Cassini_DLR/MI_170630_DLR_basemap.tif`, Tethys `mosaic/Tethys_Cassini_mosaic_global_293m.tif`,
    Dione `mosaic/Dione_Cassini_Voyager_mosaic_global_154m.tif`, Rhea `mosaic/Rhea_Cassini_Voyager_mosaic_global_417m.tif`,
    Iapetus `mosaic/Iapetus_Cassini_Voyager_mosaic_global_783m.tif`, Phoebe `wms_basemaps/Saturn/Phoebe/Cassini/Phoebe_PDS_8ppd_dd360.tif`
    (bez georeference), Ceres `mosaic/Ceres_Dawn_FC_DLR_global_20ppd_Oct2015.tif` (Dawn FC, NASA/JPL-Caltech/UCLA/MPS/DLR/IDA),
    Vesta `wms_basemaps3/asteroid_belt/Vesta/Vesta_global.iau.clon180.DLR_cog.tif` (Dawn FC, souřadnice IAU),
    Deimos `wms_basemaps/Deimos/deimoscyl4.jpg` (Viking, P. Stooke). Phobos z Commons „Phobos Viking Mosaic DLRcontrol 7200.jpg“
    (PDS/P. Stooke, volné dílo; mozaika Mars Express SRC na USGS je ESA – nepoužita kvůli licenci). Uranovy měsíce
    Ariel, Umbriel, Titania, Oberon, Miranda z Commons „<jméno> map JPL USGS.jpg“ (Caltech/JPL/USGS, Voyager 2, volné dílo,
    1440 × 720, sever doplněn šedou už v originále).
    Střed map: z GeoTIFF ProjCenterLong + ModelTiepoint (Mimas, Tethys, Dione, Iapetus, Phobos 0°; Rhea clon 180°, ale levý
    okraj x = 0 → uprostřed 0°; Ceres a Vesta 180°), ostatní podle útvarů. **Kontrola:** největší útvary z gazetteeru IAU/USGS
    (`asc-planetarynames-data`, `<TĚLESO>_nomenclature_center_pts.kmz`, délky planetocentrické východní) zakreslené do hotových
    map – sedí Herschel (Mimas), Odysseus a Penelope (Tethys), Tirawa (Rhea), Occator (Ceres), Stickney (Phobos), Jason (Phoebe),
    Divalia Fossae (Vesta), Wunda (Umbriel), Hamlet a Macbeth (Oberon), Inverness a Arden Corona (Miranda).
    Bez mapy zůstávají: Hyperion (chaotická rotace), Proteus (jen kresba P. Stooke, ne válcová projekce), Nereida
    (globální mapa neexistuje), Eris, Haumea, Makemake (povrch nikdy nesnímkován), Eros (globální mapu NEAR zatím nemáme;
    na USGS S3 12. 10. ověřeno – planetky jen Bennu, Ceres, Ryugu, Vesta).
  - **Ryugu** (12. 10. 2026, mapa i 3D tvar): mapa USGS S3 `wms_basemaps/asteroid_belt/Ryugu/Ryugu_map_tvf_l3dm_0720_modified_clon180.tif`
    (1 MB, SHA-1 6e1b7d72…; globální mapa JAXA z kamery ONC-T, upravená USGS; levý okraj délka 0°, 0,25°/px, Ryugu_2018
    R = 448 m); tvar `SHAPE_SFM_49k_v20180804.obj` (Watanabe et al. 2019, Science 364, 268) z archivu JAXA DARTS
    (data.darts.isas.jaxa.jp/pub/hayabusa2/paper/Watanabe_2019/). **Licence**: datová politika ISAS
    (isas.jaxa.jp/en/researchers/data-policy, ověřeno 12. 10.) – zveřejněná data zdarma i komerčně, uvádět „ISAS/JAXA“
    a popsat úpravy; podle Government of Japan Standard Terms of Use 2.0, kompatibilní s CC BY 4.0. **Orientace**: krátery
    z gazetteeru IAU (Urashima, Momotaro, Kibidango, Kintaro, Brabo, Kolobok, Cendrillon) na mapě sedí, nultý poledník
    přes Catafo Saxum; na tvaru jsou tytéž krátery prohlubně právě při posunu délky 0° (součet −50 m, při ±5° −17/−9 m)
    → mapa i tvar ve stejné soustavě. Otohime Saxum u jižního pólu o pár stupňů vedle (zkreslení projekce u pólu).
    Pól a perioda ze SBDB (Preusker et al. 2019; Watanabe et al. 2019).
  - **Bennu** (12. 10. 2026): USGS `mosaic/Bennu/Bennu_OSIRIS-REx_OCAMS_color_mosaic_25cm.tif` (114 MB, SHA-1 9f70de37…),
    OSIRIS-REx OCAMS/MapCam (NASA/Goddard/University of Arizona), 4 pásma b′ v w x po 16 bitech, šířky ±64,97°,
    ProjCenterLong 180°. Barvy: w, v, b′ → R, G, B, pásma vyrovnaná mediánem (Bennu je téměř neutrální), sytost 35 %,
    póly doplněné průměrnou barvou. Tvar `bennu.orex.obj` je ve stejné tělesové soustavě → mapa sedí (natočení Bennu
    v prostoru zůstává orientační). Kontrola: Roc Saxum, Benben Saxum, Tlanuwa Regio z gazetteeru leží na balvanech.
    Licence: data mise NASA v PDS, mozaika USGS – vedeno jako volné dílo s uvedením autorů (podmínky Univ. of Arizona ověřit).
    Rotace IAU (pck00011) doplněna pro Mimas, Tethys, Dione, Rhea, Iapetus, Ariel, Umbriel, Titania, Oberon, Mirandu.
    3D tvary s mapou (Phobos, Deimos, Phoebe, Vesta): mapa se čte v shaderu podle planetocentrické délky a šířky bodu
    sítě (tak jsou mapy nepravidelných těles definované), šev na 180° bez artefaktu (Tarini 2012).
- **Rotace těles k datu** (9. 10. 2026, `pipeline/rotace.py` → `rotace.json`): NAIF generic PCK pck00011.tpc
  (https://naif.jpl.nasa.gov/pub/naif/generic_kernels/pck/pck00011.tpc, SHA-1 připnuté) = konstanty zprávy IAU WGCCRE
  2015 (Archinal et al. 2018, Celest. Mech. Dyn. Astr. 130:22): pól α0, δ0 a poledník W0, Ẇ vč. periodických členů
  (Měsíc, Mars, Jupiter a jeho měsíce, Neptun, Triton). Kontrola výpočtem z `src/system/rotation.ts`: 9. 10. 2026 12:00 UTC
  je Slunce nad 2,5° z. d., 6,5° j. š. (rovnice času ≈ +12,7 min → ~3° z. d., deklinace ≈ −6°); 21. 6. nad 23,4° s. š.;
  Měsíc míří k Zemi bodem do ±7° (librace). U obřích planet je W rotace vnitřku (System III) – oblaka jen orientačně.
- **Osy planet**: Země pól ICRF; Mars, Jupiter, Saturn, Uran, Neptun = pól Laplaceovy roviny vnitřních měsíců
  z https://ssd.jpl.nasa.gov/sats/elem/ (sklon roviny k rovníku 0,0° Phobos, Io, Mimas; 0,4° Naiad; u Urana sloupec
  Tilt 180° = pól ve směru rotace, opačný než pól IAU); Merkur a Venuše kolmo k dráze podle sklonu osy z JPL Horizons
  (2,11′, 177,3°). Od 9. 10. 2026 (krok b) se místo toho používá pól a poledník IAU z rotace.json (viz výše);
  tyhle osy zůstávají jen jako záloha, když se rotace.json nenačte.
- **3D tvary planetek, komet a malých měsíců** (9. 10. 2026, krok c, `pipeline/tvary.py` → `tvary.json` + `public/models/tvary/*.bin`,
  47 těles, 3,1 MB; 10. 10. doplněno 15): NASA PDS Small Bodies Node, přehled https://sbn.psi.edu/pds/shape-models/ (odkazy na OBJ převzaté
  z jeho app.Data.js; SHA-1 každého souboru zapsané v tvary.json). Modely v souřadnicích tělesa (x = nultý poledník,
  z = pól), km (Wild 2 v m). Měřítko zkontrolované proti katalogu: Eros, Vesta, Lutetia, Phobos, Phoebe, Saturnovy
  malé měsíce do ±2 %; Toutatis a Hartley 2 se liší, protože katalogové průměry jsou starší odhady (rozměry Toutatise
  z modelu 4,6 × 2,3 × 1,9 km sedí s SBDB „extent“ 4,26 × 2,03 × 1,70 km).
  - **NASA 3D Resources** (github.com/nasa/NASA-3D-Resources) původně zvažované: má jen STL pro 3D tisk – Eros a Itokawa
    rozřezané na dvě poloviny, ostatní v libovolných jednotkách bez souřadnic tělesa → nepoužito, bere se PDS přímo.
  - Licence: data NASA (PDS) volné dílo. **67P, Lutetia, Steins jsou z ESA Rosetta** – **ověřeno 10. 10. 2026** v podmínkách
    vědeckých archivů ESA (https://cosmos.esa.int/web/esdc/terms-and-conditions): data jsou pod **CC BY-NC 3.0 IGO**
    s kreditem mise, pro kameru OSIRIS „Credit: ESA, H. Sierks“. Nekomerční web je v pořádku; **před případnou placenou
    nebo reklamní mobilní aplikací (Capacitor) požádat ESA o svolení** (data.licences@esa.int), nebo tyto 3 tvary vynechat.
    PDS navíc žádá citovat produkt podle CITATION_DESC v jeho štítku.
  - Mise/autoři: NEAR (Eros, Gaskell), Hayabusa (Itokawa, Gaskell), OSIRIS-REx (Bennu), Dawn (Vesta), Rosetta (67P,
    Lutetia, Steins), Deep Impact/Stardust-NExT (Tempel 1), EPOXI (Hartley 2), Stardust (Wild 2), New Horizons
    (Arrokoth, Porter et al. 2024), Cassini (Phoebe, Gaskell; Hyperion, Janus, Epimetheus, Prometheus, Pandora, Pan,
    Atlas, Daphnis, Helene, Telesto, Calypso – Thomas et al.), Phobos (Gaskell), radar Arecibo/Goldstone (Apophis
    Brozović 2018, Toutatis Hudson 2003, Geographos, Castalia, Bacchus, 1998 ML14, 1996 HW1, 2001 SN263).
  - Ryugu: JAXA DARTS, ISAS/JAXA (viz Mapy těles výše), přidáno 12. 10. 2026.
  - Vynecháno: Ceres/Mimas/Tethys/Dione/Rhea (téměř kulové, mají kouli), tělesa,
    která nejsou ve vzorku planetek.
  - Rotace: IAU z pck00011 u 20 těles (Eros, Itokawa, Vesta, Lutetia, Steins, 67P, Tempel 1 – poledník k epoše
    JED 2455607,69 přepočten na J2000 –, Phobos, Phoebe a Saturnovy malé měsíce kromě Hyperionu a Daphnise). Jinak JPL SBDB
    (sbdb.api, phys-par): Bennu pól 85,45°/−60,37° (Daly et al. 2020) a perioda 4,296 h; ostatní jen perioda z LCDB,
    osa kreslená kolmo k dráze (orientačně). Apophis, Toutatis, Hyperion, Hartley 2 se převalují – označeno.
  - Doplněno 10. 10.: **mřížky poloměrů** (šířka × délka × r) – Thomas, Small Body Shape Models V2.1 (Ida, Gaspra – Galileo;
    Deimos – Viking) a Stooke, Small Body Shape Models V2.0 (Halley – Giotto/Vega; Mathilde – NEAR; Amalthea, Thebe,
    Larissa, Proteus – Voyager/Galileo). Směr délky: Thomas měsíce západní (výslovně neuvedeno – **ověřeno porovnáním
    Phobosu z téže sady s modelem Gaskell**: korelace poloměrů 0,99 při západní, 0,81 při východní), Ida východní, Gaspra
    západní (.lbl); Stooke podle dataset.cat měsíce západní, planetky a komety východní. Thomasova Mathilda má skoky
    7–10 km mezi sousedními body (zuby) → použit Stooke. **Radar**: Kleopatra (Ostro 2000), Mithra, Ra-Shalom, 1992 SK,
    1950 DA (prográdní varianta), Moshup (jen hlavní těleso) – sady Hudson a Lawrence (JPL). Pól Kleopatry v SBDB
    („69, 42“, Shepard 2018) bez uvedené soustavy → nepoužit. Halley, Hyperion, Apophis, Toutatis, Hartley 2 se převalují.
  - Úpravy: zjednodušení sítě (fast-simplification 0.2.0) na 3–16 tis. trojúhelníků, kvantování int16.
- **Plný katalog planetek a komet** (10. 10. 2026, `pipeline/planetky_vse.py` → `planetky.json` + `public/data/planetky/*.bin.gz`):
  NASA/JPL SBDB Query API (https://ssd-api.jpl.nasa.gov/doc/sbdb_query.html), sb-kind=a (1 571 698 planetek) a sb-kind=c
  (4 080 komet), `full-prec=true`; data JPL SSD se svolením (e-mail 2. 10. 2026). Jen eliptické dráhy; přepočet dvěma
  tělesy na společnou epochu JD 2461041,5 (1. 1. 2026), kvantování úhlů na uint16 (0,0055°).
  - **MPC (MPCORB.DAT, 94 MB) nepoužito**: podle zásad CBAT/MPC (https://tamkin3.eps.harvard.edu/CatalogueDistPolicy.html,
    starší zrcadlo) jsou katalogy jen pro osobní použití a nesmějí se dál šířit; aktuální znění na minorplanetcenter.net nenalezeno.
  - JPL API neposílá hlavičku CORS → z prohlížeče se dotazovat nedá; jména těles jsou proto v datech (`*-jmena.txt.gz`).
- **Ohony komet** (`src/system/comets.ts`): ILUSTRACE, žádný zdroj dat. Směr fyzikálně správně (iontový ohon od Slunce,
  prachový zahnutý proti směru pohybu), délka a jas jen odhad z heliocentrické vzdálenosti (aktivita od 5 au) a M1 z JPL.

### Spektrální třídy hvězd – Pecaut & Mamajek 2013
- Pecaut M. J., Mamajek E. E. 2013, ApJS 208, 9 – CDS `J/ApJS/208/9`, tabulka 5 (Teff trpaslíků O9V–M9V).
- Použití: odhad třídy hostitelské hvězdy exoplanet z Teff, když archiv nemá spektrální typ (`src/core/starClass.ts`).
  Hranice = střed mezi posledním podtypem třídy a prvním podtypem další. Platí pro hlavní posloupnost, u obrů jen přibližně.
- Barvy tříd v mapě jsou orientační konvence, ne výpočet.

### Hvězdokupy – Hunt & Reffert 2023; Baumgardt & Vasiliev 2021
- Otevřené kupy a pohybové skupiny: Hunt E.L., Reffert S. 2023, A&A 673, A114 – CDS `J/A+A/673/A114`, tabulka `clusters.dat`
  (7 167 řádků, stav 29. 9. 2026). Vzdálenost = medián (dist50), meze 16. a 84. percentil. Kulové kupy (typ g, 121)
  vynechány ve prospěch Baumgardta. Filtr „spolehlivá“ = CST ≥ 5 a CMD ≥ 0,5: dává 4 105 kup na celém katalogu,
  abstrakt uvádí 4 114 vysoce spolehlivých – **přesná kritéria autorů neověřena**.
- Kulové kupy: Baumgardt H., Vasiliev E. 2021, MNRAS 505, 5957 – tabulky `orbits_table.txt` a `combined_table.txt`
  z https://people.smp.uq.edu.au/HolgerBaumgardt/globular/ (165 kup se vzdáleností).
- Licence: CDS – **podmínky použití z cloudu neověřeny** (stránka cds.unistra.fr nedostupná, metadata katalogu licenci neuvádí);
  Baumgardt – data volně zveřejněná bez výslovné licence, citovat publikace.

### Mlhoviny a mračna (vše přes CDS/VizieR)
- Oblasti H II: Anderson L.D. et al. 2014, ApJS 212, 1 – `J/ApJS/212/1` (8 399 objektů, vzdálenost u 1 413;
  většinou kinematická). Bez vzdálenosti bereme jen třídu K (známé oblasti).
- Sharpless S. 1959, ApJS 4, 257 – `VII/20` (313). Párování s WISE podle jména (S184) a polohy (střed Sh2 uvnitř poloměru WISE).
- Lynds B.T. 1965 (světlé, `VII/9`, 1 125) a 1962 (temné, `VII/7A`, 1 791) – bez vzdáleností, jen v seznamu.
- Molekulová mračna: Zucker C. et al. 2020, A&A 633, A51 – `J/A+A/633/A51` (94 mračen, 326 směrů; vzdálenost = medián d50 směrů).
- Planetární mlhoviny: González-Santamaría I. et al. 2021, A&A 656, A51 – `J/A+A/656/A51` (2 035 centrálních hvězd,
  vzdálenost z paralaxy u 405). HASH (Parker et al. 2016) z cloudu nedostupný (přesměrování na IP adresu).
- Pozůstatky supernov: Green D.A. 2025 – `VII/297` (310, poloha). **Vzdálenosti** (od 10. 10. 2026): Ranasinghe S. & Leahy D.
  2023, ApJS 265, 53 – CDS `J/ApJS/265/53`, `table1.dat` (kompilace publikovaných měření; metoda u jednotlivých objektů
  v tabulce není, proto facet „kompilace různých metod“). Párování podle jména G…: 191 z 310 Greenových má vzdálenost;
  29 dalších z RL23 (SNRcat, nové identifikace) se vzdáleností přidáno s polohou ze jména (0,1°) → celkem 336, 220 ve 3D.
  f_X = R → rozsah místo chyb; meze (<, >) a „?“ v poznámce. RL23 bere R0 = 8,34 kpc (Sgr A East 8,34 kpc), my 8,15 –
  objekty u centra mohou být ~0,2 kpc za ním. Krabí mlhovina: RL23 3,37 kpc (2,4–7,4), SIMBAD 2,0 kpc (Trimble 1973) – v poznámce.

### Molekulová mračna z celé Galaxie – Miville-Deschênes et al. 2017 (`pipeline/mracna.py` → `mracna.json`, vrstva „Molekulová mračna“)
- Miville-Deschênes M.-A., Murray N., Lee E.J. 2017, ApJ 834, 57 (arXiv:1610.05918) – CDS `J/ApJ/834/57`, `table1.dat`:
  **8 107 mračen** z přehlídky ¹²CO (1–0) Dame T.M., Hartmann D., Thaddeus P. 2001, ApJ 547, 792 (pás |b| ≤ 5°).
  Licence: katalogy CDS/VizieR – volně s citací (stejně jako ostatní katalogy CDS v projektu).
- **Vzdálenosti jsou kinematické a nejisté** (čl. 3.4 článku, ověřeno v textu 10. 10. 2026): z radiální rychlosti a rotační
  křivky Brand & Blitz 1993 s R0 = 8,5 kpc a V0 = 220 km/s. Ve vnitřní Galaxii (Rgal < R0) dvě řešení – autoři volí
  podle vztahu σv–ΣR (příznak `INF`); podle Lee et al. 2016 souhlasí volba u 90 % mračen s přiřazeným hvězdotvorným
  komplexem s absorpčními měřeními. V kartě je i „druhé řešení“, filtr „Kinematická vzdálenost“ (jediné 3 258 / blízké
  3 065 / vzdálené 1 784).
- Kreslíme heliocentricky (l, b, D), takže jiné R0 naší mapy (8,15 kpc) polohu vůči Slunci nemění; „vzdálenost od centra“
  v kartě je jednou z našeho R0, jednou podle článku (8,5 kpc). Hmotnost, poloměr a výška nad rovinou podle zvoleného řešení.
- Poznámky v kartě (naše volba, ne z článku): směr do 10° od centra nebo anticentra (kinematická metoda tam selhává),
  vzdálenost nad 30 kpc (24 mračen, nejdál 88 kpc – nejspíš zkreslení nekruhovým pohybem; data neměníme).
- **Blízká mračna (doplněno 10. 10.):** kinematická vzdálenost pod 100 pc (59 mračen) → jen směr v seznamu (do ~70–100 pc
  leží Místní bublina téměř bez hustého plynu, O'Neill 2024); pod 500 pc poznámka – autoři v příloze C píšou, že data
  Dame et al. blízká mračna (D < 500 pc) spolehlivě nerozliší. Obě hranice jsou naše volba.
- Označení „MD17 č.“ je naše zkratka (číslo mračna v katalogu), ne oficiální jméno.
- Přesné vzdálenosti (3D prach + Gaia) má jen 94 mračen Zucker et al. 2020 ve vrstvě Mlhoviny.

### Masery s paralaxou – Reid et al. 2019, tab. 1 (`pipeline/masery.py` → `masery.json`, vrstva „Masery s paralaxou“)
- Reid M.J. et al. 2019, ApJ 885, 131 – CDS `J/ApJ/885/131` (`table1.dat` 199 zdrojů, `refs.dat` 78 odkazů). Licence CDS –
  volně s citací. Paralaxy a vlastní pohyby maserů u mladých hmotných hvězd z VLBA (BeSSeL), VERA, EVN a LBA.
- Vzdálenost = 1/paralaxa, rozsah z ±1σ (u paralaxy menší než její chyba bez horní meze). Rameno podle autorů (ReadMe
  pozn. 4), sloučené do 7 ramen modelu jako v `overit_ramena.py` + skupina ostruhy/centrum/nezařazené (15).
  Počty: Perseus 41, Místní 28, Střelec–Kýl 39, Štít–Kentaur 47, Pravítko 12, Vnější 11, 3 kpc 6.
- V kartě i „původní měření“ (první autor + bibcode z `refs.dat`). Pozn. 3 ReadMe: některé hodnoty jsou předběžné.

### Hnědí trpaslíci do 20 pc – Kirkpatrick et al. 2021 (`pipeline/trpaslici.py` → `trpaslici.json`, vrstva „Hnědí trpaslíci do 20 pc“)
- Kirkpatrick J.D. et al. 2021, ApJS 253, 7 – CDS `J/ApJS/253/7`, `table11.dat` (sčítání L, T a Y trpaslíků do 20 pc,
  stav 2020-10). Licence CDS – volně s citací. Vynecháni objekty s příznakem „e“ (podle autorů spíš pozdní M) a 2 bez
  typu/paralaxy → 523 (L 169, T 305, Y 49). Úplné kromě ≥ T8 a Teff < 600 K (abstrakt).
- Poloha z označení J2000 (tabulka nemá RA/Dec, přesnost ~1″); 6 zkrácených označení (např. DENIS J0205.4−1159) bere
  polohu CatWISE z `tablea1.dat`. Vzdálenost = 1/paralaxa. Kontrola: Luhman 16 2,0 pc, WISE 0855−0714 2,3 pc.
- Aliasy pro hledání (naše doplnění): Luhman 16, WISE 0855-0714, ε Indi B.
- Bílí trpaslíci se samostatně nepřidávali – jsou ve vrstvě Gaia 100 pc (pravděpodobnost WD z GCNS).

### Klasické cefeidy – Skowron et al. 2019 (`pipeline/cefeidy.py` → `cefeidy.json`, vrstva „Cefeidy“)
- Skowron D.M. et al. 2019, Acta Astron. 69, 305 – CDS `J/AcA/69/305`, `table1.dat` (2 631 cefeid; původ dat OGLE
  ftp://ogle.astrouw.edu.pl/ogle4/MILKY_WAY_3D_MAY). Navazuje na Skowron et al. 2019, Science 365, 478. Licence CDS – volně s citací.
- Vzdálenost z periody a infračervené jasnosti (Spitzer, WISE, extinkce AKs), chyba z katalogu; stáří z periody.
  244 cefeid bez vzdálenosti jen v seznamu. Jména GCVS převedena („X_____Sgr“ → „X Sgr“), u řeckých písmen alias („δ Cep“).
- Typ = výška nad rovinou z = d · sin b (Slunce v rovině jako v celé mapě); hranice ±250 pc je naše volba pro barvy
  (nad 254, u roviny 1 548, pod 585). Kontrola: δ Cep 266 ± 12 pc.

### Souhvězdí (`pipeline/souhvezdi.py` → `souhvezdi.json`, přepínač „Souhvězdí“)
- Obrazce a hranice IAU: **Stellarium**, kultura „modern“ (`skycultures/modern/index.json` z github.com/Stellarium/stellarium),
  licence textu a dat **CC BY-SA 4.0** (description.md, ověřeno 10. 10. 2026). 88 souhvězdí, 710 hvězd (čísla HIP).
  Hranice: 781 hran podle https://pbarbier.com/constellations/edges_18.txt (B1875), převedeno do ICRS astropy FK4(B1875);
  rovnoběžky vzorkované po ≤ 1°. Obrazce nejsou oficiální (IAU určila jen hranice, Delporte 1930)
- Polohy hvězd obrazců: Hipparcos (van Leeuwen 2007, I/311/hip2), RV Yale BSC5 (V/50) u 709 z 710; 7 hvězd s paralaxou
  < 1 mas jen směrem (1 000 pc). Obrazce se hýbou s posuvníkem času
- Česká jména souhvězdí: Wikidata (CC0), 88/88; jména hvězd z vrstvy Jasné hvězdy
- Hranice a jména na „obloze“ (koule 6 000 ly kolem Slunce) jsou vidět jen do 1 500 ly od Slunce

### Čas – pohyb hvězd a blízké průlety (`src/core/time.ts`, posuvník „Čas“, vrstva „Průlety“)
- **Průlety:** Bailer-Jones C.A.L. 2022, ApJL 935, L9 – CDS `J/ApJ/935/L9`, table12 (61 hvězd Gaia DR3, medián perihelia
  < 1 pc; příznaky d = pochybný, b = široká dvojhvězda) a Bailer-Jones C.A.L. et al. 2018, A&A 616, A37 – CDS
  `J/A+A/616/A37`, table23 (3 379 hvězd Gaia DR2, < 10 pc). 22 hvězd DR2 vynecháno, jsou i v DR3
  (`gaiadr3.dr2_neighbourhood`) → 3 418. Tabulky mají jen celkový pohyb → složky pmra/pmdec a RA/Dec z archivu Gaia
  (TAP gea.esac.esa.int: gaiadr3/gaiadr2.gaia_source); paralaxa a RV z tabulek článků. Jména a další označení SIMBAD
  (TAP). Kontrola: přímočaré perihelium z našich vektorů proti článkům – |Δt| medián 9 tis. let, |Δd| medián 0,38 pc,
  u 10 % přes 28 pc (velké nejistoty, vzdálené průlety; články počítají z rozdělení nejistot) → karta ukazuje čísla
  z článků a rozdíl přímky označí. Gliese 710: 1,29 mil. let, 0,064 pc (DR3).
- **Pohyb Gaia 100 pc:** vlastní pohyby a RV z Gaia DR4, kde chybí, RV z GCNS → `gaia100-pohyb.bin.gz` (1,8 MB, stahuje se až
  při posunu času). RV má 191 tis. z 311 tis. hvězd (dřív 82 tis. z 331 tis.) – u ostatních jen tečná rychlost (RV = 0), pohyb
  podhodnocený. Složky nad ±327 pc/mil. let oříznuté.
- **Pohyb jasných hvězd:** Hipparcos (van Leeuwen 2007, I/311/hip2) pmRA, pmDE + RV z Yale BSC5 (V/50 RadVel) –
  `pipeline/hvezdy_pohyb.py` doplní x.vx/vy/vz do `hvezdy.json` (907 z 909).
- **Model:** přímočarý pohyb vůči Slunci (Slunce stojí, ostatní vrstvy se nehýbou), rozsah ±5 mil. let. Zakřivení drah
  v Galaxii zanedbáno – na mil. let jen orientační.

### Hvězdné proudy v halu – galstreams (`pipeline/proudy.py` → `proudy.json`, přepínač „Proudy“)
- Mateu C. 2023, MNRAS 520, 5225 (doi:10.1093/mnras/stad321) – knihovna **galstreams v1.2**, https://github.com/cmateu/galstreams,
  licence **BSD 3-Clause** (© 2017 Cecilia Mateu, soubor LICENSE v repu, ověřeno přes GitHub API 10. 10. 2026)
- 141 proudů, u každého výchozí dráha (`On = 1` v `lib/master_log.txt`) z původního článku (citace v kartě); převzorkováno po
  0,5° (9 506 bodů, 177 kB). Rok a články objevu z `master_log.discovery_refs.txt`; mateřská kulová hvězdokupa = sloupec
  Notes „GC“ (21 proudů) a poznámky z `master_log.comments.txt` (přeložené)
- Nejistoty: 55 proudů nemá průběh vzdálenosti (jen průměr) → čárkovaně v konstantní vzdálenosti; 23 drah je jen hlavní
  kružnice mezi koncovými body; 41 „New-“/„C-“ jsou nepotvrzení kandidáti Ibata et al. 2024. Šířky proudů vynechány
  (master_log a summary se liší). Sagittarius je jen úsek z Gaia (Antoja et al. 2020), ne celé ohony
- Vzdálenost od centra v kartě: astropy Galactocentric (R0 8,122 kpc), ne náš R0 8,15 – rozdíl pod 0,1 kpc
- Krátké popisy 6 nejznámějších proudů ověřené 10. 10. 2026 v abstraktech (arXiv API): GD-1 – Price-Whelan & Bonaca 2018
  (arXiv:1805.00425: mezery, hvězdy mimo proud, stopy podstruktury temné hmoty), Fimbulthul – Ibata et al. 2019
  (arXiv:1902.09544: proud ω Cen, ω Cen možná jádro pohlcené trpasličí galaxie), Orphan-Chenab – Koposov et al. 2019
  (arXiv:1812.08172: ~210°, ~150 kpc, hmotný rušitel; dřívější „zbytek trpasličí galaxie“ vypuštěn – v abstraktu není),
  Monoceros – Xu et al. 2015 (arXiv:1503.00257: prstenec jako vlnění disku; původ sporný). Sagittarius a Pal 5 jen obecně
  známé (ohony kolem mateřského objektu) – bez konkrétních čísel; překlep „Yangtze2023a“ v galstreams opraven na Yang 2023a

### Střed Galaxie – stavba (`src/scene/center.ts`, přepínač „Střed“)
Čísla ověřená 10. 10. 2026 v abstraktech a textu článků (svazky a strany přes Crossref):
- **Dlouhá příčka:** Wegg C., Gerhard O., Portail M. 2015, MNRAS 450, 4050 (arXiv:1504.01401) – poloviční délka
  5,0 ± 0,2 kpc (podle definice 4,7–5,2 kpc, tab. 2), úhel ke spojnici Slunce–centrum 28–33° (nejlepší model 29–30°,
  kreslíme 30°), škálové výšky ~180 pc a ~45 pc. Šířku příčky v rovině jako jedno číslo neuvádějí → kreslíme jen osu
  a rozptyl úhlu.
- **Boule (box/peanut):** Wegg C., Gerhard O. 2013, MNRAS 435, 1874 (arXiv:1308.0593) – úhel 27 ± 2°, exponenciální
  škálové délky 0,70 : 0,44 : 0,18 kpc; body generované z této hustoty a oříznuté na změřenou oblast 2,2 × 1,4 × 1,1 kpc.
- **Jaderný hvězdný disk:** Launhardt R., Zylka R., Mezger P.G. 2002, A&A 384, 112 (astro-ph/0201294) – poloměr
  230 ± 20 pc, škálová výška 45 ± 5 pc.
- **Fermiho bubliny:** Su M., Slatyer T.R., Finkbeiner D.P. 2010, ApJ 724, 1044 (arXiv:1005.5480) – 50° nad a pod centrem,
  šířka ~40° v délce. **Rozměry v kpc jsou náš přepočet** z úhlů (bubliny nad centrem, R0 = 8,15 kpc): výška ~9,7 kpc,
  šířka ~5,9 kpc; tvar = dva rotační elipsoidy.
- **eROSITA bubliny:** Predehl P. et al. 2020, Nature 588, 227 (arXiv:2012.05840) – model tlustých slupek z Extended Data
  Fig. 2: severní koule s vnějším poloměrem 7 kpc (vnitřní 5), jižní elipsoid 7 × 4,9 kpc; ~14 kpc nad a pod rovinou.
  Autoři čísla označují za nejistá. Severní slupka je ve skutečnosti mírně posunutá od svislice – zanedbáno.

### Oortův oblak – ILUSTRACE, nikdy nepozorován (`src/scene/oort.ts`, mapa Galaxie + tlačítko v pohledu Soustava)
- Rozsahy (ověřeno 10. 10. 2026):
  - Morbidelli A. 2005, *Origin and dynamical evolution of comets and their reservoirs*, arXiv:astro-ph/0512256, kap. 4
    (podle simulací Dones L. et al. 2004/2005 a Hills J.G. 1981, AJ 86, 1730): oblak s a < 20 000 au = **vnitřní neboli
    Hillsův**; tělesa s perihelem nad 100 au mají a už od ~3 000 au; retrográdní dráhy až za 6 000–7 000 au (uvnitř zploštělý),
    za 20 000 au izotropní sklony; vnitřní a vnější část mají zhruba stejný počet těles, radiální rozdělení ∝ 1/r³.
    Dlouhoperiodické komety vnitřní oblak nevzorkují (Jupiterova bariéra), informace o něm jsou jen z modelů.
  - NASA Science, *Oort Cloud – Facts* (science.nasa.gov/solar-system/oort-cloud/facts/): vnitřní okraj 2 000–5 000 au,
    vnější okraj 10 000–100 000 au.
- Kreslíme vnitřní oblak 3 000–20 000 au a vnější 20 000–100 000 au (do 1,58 ly; 1 ly = 63 241,077 au). **Tvar je
  schematický**: hustota ∝ r⁻³ (stejně bodů na každý řád vzdálenosti), zploštění vnitřní části do 7 000 au na ±30° od
  ekliptiky a pak plynule k izotropii – konkrétní úhly jsou naše ilustrace, ne čísla z literatury. Bez protažení slapy Galaxie.
- Skutečná data k tomu: dráhy komet s aféliem Q = a(1 + e) ≥ 1 000 au z plného katalogu JPL SBDB (dlaždice komet,
  1 797 eliptických drah, z nich 372 s Q ≥ 1 000 au a 65 s Q ≥ 20 000 au; záloha vzorek `mala-telesa.json`).
  **Elementy jsou oskulační heliocentrické** k 1. 1. 2026 – o původu komety v Oortově oblaku rozhoduje původní barycentrická
  dráha před vstupem mezi planety, výběr podle Q je proto jen orientační. Hyperbolické a parabolické dráhy v katalogu nejsou.

### Neutronové hvězdy
- Pulsary: ATNF Pulsar Catalogue (Manchester R.N. et al. 2005, AJ 129, 1993). Pipeline zkouší aktuální verzi přes psrqpy
  (záloha z cloudu: kopie 2016-May z CDS `B/psr`). **V datech je verze 2.8.1** (staženo na PC 6. 10. 2026, 4 393 pulsarů).
  Dělení na milisekundové podle P < 30 ms je zjednodušení.
- Magnetary: McGill Online Magnetar Catalog, Olausen S.A., Kaspi V.M. 2014, ApJS 212, 6 – `TabO1.csv`
  (31 objektů, poslední úprava 17. 11. 2020). Autoři: volné použití s citací článku a odkazem na
  http://www.physics.mcgill.ca/~pulsar/magnetar/main.html.

### Obrázky – Wikidata + Wikimedia Commons
- `pipeline/obrazky.py`: Wikidata Query Service, vlastnost P18 (obrázek), P528 (katalogové kódy), P6257/P6258 (RA/Dec), P397 (rodičovské těleso).
  Data Wikidata jsou CC0. Ukládá se jen QID a název souboru, obrázky se nestahují.
- Každý soubor na Commons má vlastní licenci a autora; aplikace je čte z Commons API (extmetadata) a bez nich obrázek nezobrazí.
- Typy (P31) ověřené 30. 9. 2026 na známých objektech; párování s kontrolou polohy. Vyřazeno: Q16839981 (obrázek jiného objektu).

### Výřezy oblohy – CDS hips2fits + DSS2
- Služba: https://alasky.cds.unistra.fr/hips-image-services/hips2fits (záloha alaskybis). CDS žádá citaci:
  „This research made use of hips2fits, a service provided by CDS.“
- Přehlídka: `CDS/P/DSS2/color`. Z popisu HiPS (https://alasky.cds.unistra.fr/DSS/DSSColor/properties, 30. 9. 2026):
  obs_copyright „Digitized Sky Survey - STScI/NASA, Colored & Healpixed by CDS“, obs_copyright_url http://archive.stsci.edu/dss/copyright.html.
  Poděkování (obs_ack): „The Digitized Sky Surveys were produced at the Space Telescope Science Institute under U.S. Government grant NAG W-2166. …“
- **Podmínky užití DSS neověřené** – stránka STScI je z cloudu blokovaná. Ověřit před zveřejněním (etapa 6).

### Vlastní jména – Wikidata (`pipeline/jmena.py` → `jmena.json`)
- Jména hvězd a exoplanet schválená IAU: Wikidata, P2561 (jméno) s kvalifikátorem P3938 (pojmenoval) = IAU (Q6867),
  dotaz WDQS 1. 10. 2026: 281 jmen; napárováno 114 hvězd a 133 planet ve 128 systémech (katalogová označení P528,
  záložně poloha do 0,02°). Většina nenapárovaných jsou jasné hvězdy bez exoplanet v PSCompPars.
- **Neúplné:** na Wikidata chybí u části jmen kvalifikátor „pojmenoval IAU“ (např. Ran a Ægir u ε Eri, Draugr u PSR B1257+12 b).
  Oficiální seznam WGSN (iau.org, exopla.net) je z cloudu nedostupný – na PC stáhnout a doplnit.
- Česká jména (Plejády, Mlhovina Srdce…) a „M45“: české štítky a názvy cs Wikipedie z `obrazky.json` (125 objektů);
  jména obsahující „pulsar“ se u jiných vrstev nepřebírají (Krabí mlhovina měla položku pulsaru).
- Licence: Wikidata CC0.

### Jasné hvězdy – Hipparcos + Yale BSC5 (`pipeline/hvezdy.py` → `hvezdy.json`)
- Výběr V ≤ 4,5 mag z Hipparcos (ESA 1997, CDS I/239/hip_main): 909 hvězd; paralaxy z nové redukce (van Leeuwen 2007,
  A&A 474, 653, CDS I/311), 907 s kladnou paralaxou; dotazy VizieR ASU 1. 10. 2026.
- Spektrální typ a Bayerovo/Flamsteedovo označení, číslo HR: Yale Bright Star Catalogue 5. vyd. (Hoffleit & Warren 1991, CDS V/50),
  párování přes HD; u Capelly dává Hipparcos chybný typ „M1: comp“, BSC5 „G5IIIe+G0III“.
- Jména: české/anglické štítky Wikidata podle P528 „HIP n“ (190 s českým jménem); jinak Bayer, Flamsteed, HR.
- Kontrola: Sirius 8,5 ly, Vega 25,1 ly, Deneb 1 412 ly, Polárka 433 ly (Hipparcos; jiné metody dávají Polárce ~320–430 ly).
- Gaia DR3 ID (pole `gaia`, 10. 10. 2026): oficiální křížové párování `gaiadr3.hipparcos2_best_neighbour` (Gaia DR3,
  postup Marrese et al. 2019), dotaz ARI Heidelberg, cache `raw/hvezdy/hip2_gaiadr3.csv`; protějšek má 573 z 909 hvězd
  (nejjasnější Gaia DR3 nemá – Sirius, Canopus…). Slouží k propojení karet s vrstvami Gaia. Kontrola: ε Crv
  (HIP 59316 → Gaia DR3 3490234568129160704) Hipparcos 97,5 pc, GCNS 94,5 pc.
- Licence: data CDS s citací (podmínky CDS neověřené), Wikidata CC0.


### Výlety s komentářem (`public/data/vylety.json`, kontrola `pipeline/overit_vylety.py`)
- Texty napsané pro tuto mapu (Klouí, 1. 10. 2026), zdroj uvedený u každé zastávky. Vzdálenosti a doba cesty Voyagerem
  se doplňují z dat objektu ({d}, {pc}, {voyager}); ostatní čísla převzatá z našich datových souborů (PSCompPars, Hipparcos/BSC5,
  seznam černých děr) a ručně přepsaná do textu – po aktualizaci dat zkontrolovat.
- Navíc ověřeno 1. 10. 2026: vlastní pohyb Barnardovy hvězdy 10 359 mas/rok = největší v Hipparcos (van Leeuwen 2007, VizieR I/311,
  dotaz na |pm| > 3 000 mas/rok); Sirius B = bílý trpaslík, spektrální typ DA1.9 (SIMBAD přes Sesame).
  Teplota Slunce 5 772 K (IAU 2015 B3), Merkur a = 0,387 au (Standish, viz Sluneční soustava).
- Výlety 3–5: ramena – vzdálenosti Místního ramene (střed 0,38 kpc vně), Střelce–Kýlu (1,35 kpc dovnitř, β = 2°) a Persea
  (1,92 kpc vně) spočtené ze vzorce a parametrů v src/scene/arms.ts; počty kulových hvězdokup a planet v obyvatelné zóně
  spočtené z našich dat 1. 10. 2026; hustota LHS 1140 b = m/r³ z PSCompPars.
- Wikipedie z cloudu nedostupná – texty z ní nepřebírané.

### Popisy z české Wikipedie (karta objektu)
- Úvod článku z REST API cs Wikipedie (`/api/rest_v1/page/summary/`), načtený v prohlížeči až při otevření karty; nic se neukládá.
- Licence textu CC BY-SA 4.0; karta uvádí článek, odkaz na autory (historie stránky), licenci a že text může být zkrácený.
- Které objekty mají článek: odkazy na cs Wikipedii z Wikidata v `obrazky.json` (obrazky.py, u jasných hvězd obrazky_hvezdy.py podle HIP).

### 3D mapa prachu – Vergely, Lallement & Cox 2022 (`pipeline/prach.py` → `prach.json`, `prach-*.bin.gz`)
- Vergely J.-L., Lallement R., Cox N.L.J. 2022, A&A 664, A174 – CDS `J/A+A/664/A174`, adresář `fits/`
  (staženo 2. 10. 2026): kostky hustoty extinkce A0 (550 nm, mag/pc), X k centru, Y ve směru rotace, Z k severu.
  - `explore_cube_density_values_025pc_v2.fits` (601 × 601 × 81, krok 10 pc, rozlišení 25 pc, 6 × 6 × 0,8 kpc) → „Prach: 6 kpc“
  - `explore_cube_density_values_010pc_v2.fits` (601 × 601 × 161, krok 5 pc, rozlišení 10 pc, 3 × 3 × 0,8 kpc) → „Prach: 3 kpc“
- Zpracování: průměr bloků 2 × 2 × 2, log10 mezi −3,6 a −1,8 (mag/pc) do 6 bitů, gzip; pod −3,6 průhledné.
- Ověření orientace: 8 známých mračen (Taurus, Ophiuchus, Orion A, Perseus, Cepheus, Chamaeleon, Lupus, Aquila Rift)
  má bez prohození os 30–140× vyšší hustotu než medián kostky, s prohozením nebo převrácením os jen 1–13×.
- Poloha Slunce v hlavičce SUN_POS = 300,5 (resp. 40,5) – bráno jako střed pixelu 300 (mřížka souměrná); jiný výklad
  by znamenal posun o půl kroku (5 / 2,5 pc), pod rozlišením.
- Podrobný stupeň „Prach: 1,25 kpc (podrobný)“ = Edenhofer et al. 2024, viz níže.

### 3D mapa prachu – Edenhofer et al. 2024 (`pipeline/prach_edenhofer.py` → `prach-edenhofer.bin.gz`)
- Edenhofer G., Zucker C., Frank P., Saydjari A.K., Speagle J.S., Finkbeiner D., Enßlin T. 2024, A&A 685, A82;
  Zenodo 10.5281/zenodo.10658339, licence CC BY 4.0. Soubor `mean_and_std_healpix.fits` (3 252 715 200 B, MD5
  10c823a5fcf81b47b6e15530bcdf54dc ověřené proti Zenodo API, staženo 10. 10. 2026): HEALPix Nside 256 (nested),
  516 slupek 68,8–1 244,6 pc, jednotka extinkce ZGR23 na pc; A_V = 2,8 × ZGR23 (článek).
- Převod: bilineárně mezi pixely HEALPix (astropy-healpix) a lineárně mezi slupkami v logaritmu hustoty, krychle
  500 × 500 × 160 po 5 pc (±1,25 kpc, ±0,4 kpc od roviny), průměr 2 × 2 × 2 bodů, stejné kódování jako Vergely.
  Výsledek 6,7 MB gzip (s třídami nejistoty; bez nich 4,6 MB), nenulových voxelů 17,2 %, nad horní mezí stupnice
  0,061 %, max A0 0,30 mag/pc.
- Nejistota (stav přepínače „Prach: 1,25 kpc – nejistota“): σ ze STD. HDU téhož souboru, interpolovaná jako střed,
  průměrovaná přes voxel; σ / střed viditelných voxelů má medián 0,47 a je dost rovnoměrná (pevné hranice 40/55/70 %
  daly 77 % voxelů do jedné třídy), proto třídy podle 33., 67. a 90. percentilu: < 45 %, 45–50 %, 50–56 %, ≥ 56 %
  (podíly 35 / 31 / 23 / 11 %). Uložené ve spodních 2 bitech bajtu (kód hustoty je násobek 4), hranice v `prach.json`.
  Je to nejistota hustoty v buňce, ne celé extinkce podél paprsku; průměr σ přes voxel ji spíš nadhodnocuje.
  Pozor: astropy-healpix vrací pro zápornou délku nesmyslné váhy (±inf) – délka se proto bere v 0–2π.
- Ověření orientace: korelace s krychlí Vergely „3 kpc“ (zprůměrovanou na 10 pc) 0,58; se zrcadlením os x / y / z
  nebo prohozením x ↔ y jen −0,16 až 0,07.
- Vykreslení: raymarching v krychli (`src/scene/dust.ts`), průhlednost 1 − exp(−2,5 · A0 na úseku); barva a zesílení
  jsou ilustrační, nejde o simulaci skutečného zčervenání.
- Licence: CDS/VizieR (rights_uri https://cds.unistra.fr/vizier-org/licences_vizier.html – **text neověřen**, z cloudu blokované);
  citovat článek.

### Struktury okolí Slunce (`pipeline/okoli.py` → `okoli.json`, přepínač „Okolí“)
- Radcliffeova vlna: nejlepší model Konietzka R. et al. 2024, Nature, doi:10.1038/s41586-024-07127-3 – Harvard Dataverse
  doi:10.7910/DVN/F98QHY (CC0), 1 500 bodů → 300; barva čáry = svislá rychlost vz. Objev: Alves J. et al. 2020, Nature,
  doi:10.1038/s41586-019-1874-z (model doi:10.7910/DVN/OE51SZ, CC0, jen pro srovnání). Kontrola: model prochází 22–131 pc
  od North America, Cepheus, Cygnus X, CMa OB1, Orion A, Perseus, Taurus; délka 2 963 pc.
- Místní bublina: O'Neill T. J. et al. 2024, ApJ 973, 136 („The Local Bubble is a Local Chimney“), doi:10.7910/DVN/INB1RB (CC0),
  `ONeill2024_LocalBubble_ShellProperties_A0.5.fits` (HEALPix nside 256), sloupec d (vrchol hustoty obálky), medián v buňkách 4° × 4°
  → 75–550 pc, medián 175 pc. Vykreslená jako síť rovnoběžek po 12° a poledníků po 24°.
- Svazky a strany článků v Nature z cloudu neověřené (nature.com přesměrovává) → uvedeno DOI.
- **Gouldův pás vynechán:** Perrot & Grenier 2003 (A&A, astro-ph/0303516) udávají střed 104 pc směrem l = 180,4°, poloosy
  373 × 233 pc (v textu 354 × 232), sklon 17,2°, uzel l = 296,1°, ale natočení hlavní osy elipsy jen v obr. 5 – bez něj by elipsa byla odhad.

### Hvězdy do 100 pc – Gaia DR4, doplněné z GCNS (od 23. 12. 2026; `pipeline/gaia100_stahni.py`, `pipeline/gaia100.py` → `gaia100.json`, `gaia100-*.bin.gz`)
- **Zdroj:** `gaiadr4.gaia_source` (ESA; polohy a paralaxy z hromadných souborů CDN, `gaia_vse_parquet.py`; chyby, pohyby, RUWE a
  radiální rychlosti dotazy na archiv ESA podle čísel hvězd) a Gaia Catalogue of Nearby Stars (GCNS): Gaia Collaboration, Smart R. L.
  et al. 2021, A&A 649, A6, CDS J/A+A/649/A6 (331 312 objektů, Gaia EDR3). Katalog blízkých hvězd z DR4 zatím vydaný není.
- **Výběr** (paralaxa ≥ 10 mas, chyba pod 10 %), celkem **311 002 hvězd** (dřív 331 312, z toho jen 300 480 opravdu do 100 pc):
  293 029 bez podezření na falešnou paralaxu, 7 087 podezřelých potvrzených v GCNS a 10 886 ponechaných z GCNS, protože v DR4
  použitelnou paralaxu nemají (karta to říká, jméno „Gaia DR3 …“). 13 153 hvězd v GCNS nebylo. 27 474 hvězd GCNS DR4 spolehlivě
  posunula za 100 pc – jsou ve vrstvě 500 pc. 8 856 hvězd má v DR4 jiné číslo; hledání přijme staré i nové (`prevod_dr3`).
- **Falešné paralaxy:** DR4 zveřejňuje i špatná řešení (příznak `unreliable_astrometry`). Kolik jich je, ukazují stejně přesné záporné
  paralaxy, které žádná hvězda mít nemůže. Podezřelý zdroj se bere, jen když ho potvrdí nezávislé měření (GCNS, u 500 pc DR3).
- **Vzdálenost** = 1 / paralaxa, meze z chyby paralaxy, epocha J2017,5; u hvězd z GCNS medián `Dist50` a 16.–84. percentil.
- **Radiální rychlosti:** z 1 764 hodnot nad 150 km/s je 1 306 vynechaných, protože mají `rv_expected_sig_to_noise` pod 5. Jsou to šumy
  rozložené rovnoměrně až k ±930 km/s; nad 300 km/s má tak nízký poměr 90 % hodnot, pod 150 km/s 8 %. Hranice je naše volba.
- „Pravděpodobně bílý trpaslík“ = WD_prob z GCNS > 0,5 (hranice zvolená pro aplikaci): 16 455 objektů. DR4 tuhle
  pravděpodobnost ani spolehlivost neuvádí, hvězdy bez protějšku v GCNS je mají prázdné.
- Barva bodu podle BP−RP je orientační přechod, na spektrální třídy se nepřevádí. RUWE nad 1,4 má v kartě poznámku.
- **Licence:** data Gaia DR4 © ESA/Gaia/DPAC, CC BY-NC 3.0 IGO; katalog GCNS (CDS/VizieR) volně s citací.
- Velikost: grafika 2,2 MB (načte se po zapnutí vrstvy), údaje karet 10 kousků po ~0,55 MB, pohyb 1,8 MB (při posunu času).

### Hvězdy 100–500 pc – Gaia DR3 (na webu do 6. 12. 2026; teď potvrzuje podezřelé zdroje DR4; `pipeline/gaia500_stahni.py`, `pipeline/gaia500.py` → dlaždice v repu `galaxie-data`)
- Gaia Collaboration, Vallenari A. et al. 2023, A&A 674, A1 (Gaia DR3); tabulka `gaiadr3.gaia_source`.
- Staženo 3. 10. 2026 ze **zrcadla Gaia v ARI Heidelberg** (https://gaia.ari.uni-heidelberg.de/tap, asynchronní TAP),
  protože archiv ESA neodpovídal. Způsob poděkování zrcadlu ARI (pokud nějaký žádají) z cloudu neověřen – stránka
  blokovaná; podle výsledků vyhledávání odkazuje web ARI na návod ESA k citaci jednotlivých vydání Gaia.
- Výběr: parallax > 2 mas a parallax_over_error > 10; vzdálenost = 1 / paralaxa; bez hvězd GCNS a paralaxy nad 10 mas
  (ty kreslí vrstva Gaia 100 pc). 15 196 236 hvězd, 2 480 uzlů octree, celkem 205 MB.
- Licence dat Gaia: © ESA/Gaia/DPAC, CC BY-SA 3.0 IGO (ověřil Ráďa na cosmos.esa.int 3. 10. 2026); odvozené dlaždice
  v repu `galaxie-data` pod stejnou licencí s README.

### Hvězdy 100–500 pc – Gaia DR4 (`pipeline/gaia_vse_parquet.py`, `pipeline/gaia500.py --vydani dr4`)
- **Od 23. 12. 2026: 16 163 903 hvězd**, 2 458 uzlů octree, hloubka 5, 218 MB. Výběr: paralaxa nad 2 mas, chyba pod 10 %, bez 5 422 948
  zdrojů s nespolehlivou astrometrií; 197 204 podezřelých zůstalo, protože je potvrzuje DR3 (stejné číslo, shodná paralaxa).
  Verze z 6. 12. (19 988 087 hvězd) příznak nepoužila a měla asi 1,4 mil. falešných. Zbylé falešné podle záporných paralax: asi
  14 tis. (0,1 %). Zdroj: hromadné soubory ESA (https://cdn.gea.esac.esa.int/Gaia/gdr4/GaiaSource/, Parquet).
- Gaia DR4 vydána 2. 12. 2026 (https://www.cosmos.esa.int/web/gaia/dr4); `gaiadr4.gaia_source` má 2 000 033 276 hvězd.
  Verze z 6. 12. byla ze zrcadla ARI Heidelberg.
- **Citace podle ESA** (https://gea.esac.esa.int/archive/documentation/GDR4/Miscellaneous/sec_credit_and_citation_instructions/,
  čteno 5. 12.): Gaia Collaboration, Prusti T. et al. 2016, A&A 595, A1 (mise) a Gaia Collaboration, Brown A. G. A. et al.
  2026, „Gaia Data Release 4: Content and properties“, arXiv:2612.06191 (A&A, zvláštní číslo DR4 – v tisku); poděkování
  „This work has made use of data from the European Space Agency (ESA) mission Gaia … processed by the Gaia Data
  Processing and Analysis Consortium (DPAC)…“. Data volně s uvedením „ESA/Gaia/DPAC“.
- **Licence:** stránka https://www.cosmos.esa.int/web/gaia-users/license uvádí 5. 12. 2026 „Gaia data are distributed under
  the **CC BY-NC 3.0 IGO** license“ (komerční užití podle podmínek archivů ESA). Dřív (3. 10.) tam bylo CC BY-SA 3.0 IGO –
  data DR3 stažená před změnou ponechávají uvedenou licenci; pro DR4 platí BY-NC. Nekomerční veřejný web to splňuje;
  **pozor pro etapu 8 (aplikace v obchodech) a jakékoli zpoplatnění** – ověřit podmínky ESA pro komerční užití.
- Vzdálenosti Bailer-Jones pro DR4 zatím nejsou (vrstva 500 pc je nepotřebuje – 1 / paralaxa s chybou pod 10 %).
  DR4 ve VizieR 5. 12. ještě není – karta hvězdy odkazuje do SIMBADu podle polohy a na archiv ESA.

### Celá Gaia DR4 – jen na PC (`pipeline/gaia_vse.py --vydani dr4` → `lokalni/gaia-vse-dr4/`)
- Hromadné soubory ESA, 23. 12. 2026: 232 387 006 hvězd s chybou paralaxy pod 20 %, bez zdrojů s nespolehlivou astrometrií a bez hvězd
  vrstvy 100 pc; vzdálenost = 1 / paralaxa. Citace a licence jako u vrstvy 100–500 pc.

### Sloupy stvoření – 3D rekonstrukce (`pipeline/sloupy.py` → `sloupy.json`, `sloupy.bin.gz`)
- **Rekonstrukce, ne měřený tvar.** 83 192 bodů, 626 kB.
- Obrys: tmavé pixely výřezu Pan-STARRS DR1 (HiPS `CDS/P/PanSTARRS/DR1/color-z-zg-g`, hips2fits 900 × 900 px, 0,36″/px,
  střed 274,712° / −13,835°). Podmínky použití Pan-STARRS ověřit (z cloudu nedostupné). Ze snímku se bere jen maska a jas.
- Označení P1a/P1b/P2/P3 a kdo je před a za hvězdami: McLeod et al. 2015 (MNRAS, doi:10.1093/mnras/stv680, odd. 4.2),
  Karim et al. 2023 (AJ, doi:10.3847/1538-3881/acff6c, arXiv:2309.14637). Hlava P1 (West I) ze Sofue 2020 tab. 1 leží ~30″
  od P1a v masce (rozlišení rádia 2,6′).
- Hloubky hrotů: Sofue 2020 (MNRAS 492, 5966; arXiv:2001.05623): vzdálenosti hrotů od HD 168076 2,6 / 3,2 / 3,6 pc, sklon
  spojnice k paprsku 47° / 40° / 40° při 2,0 kpc → přepočteno na 1 698 pc. Kontrola: promítnuté vzdálenosti hrotů od hvězdy
  v našem výřezu 1,87 / 1,80 / 2,0 pc ≈ Sofue × 0,85 ✓.
- **Předpoklady:** sklon os sloupů 30° (velikost neznámá, Karim 2023 určují jen znaménko); válcová tloušťka; hloubka P1b =
  hloubka základny P2 („Shared Base“, Karim 2023); barvy ilustrativní. Od 23. 12. 2026 dopadá světlo od HD 168076 z její
  skutečné polohy; síla rozptýleného světla, zářícího obrysu a oparu mlhoviny kolem je zvolená podle fotek, ne změřená.
- Vzdálenost: NGC 6611 z mapy (Hunt & Reffert 2023, 1 698 pc); Stoop et al. 2023 (A&A 670, A108) dávají 1 706 ± 7 pc.
- HD 168076: poloha ze SIMBADu (Sesame); O5 V podle Sofue 2020.
- Obrázek v kartě: Webb NIRCam „Pillars of Creation (NIRCam Image).jpg“ z Commons (autor a licence se načítají z Commons API);
  Wikidata Q573260. Ručně doplněno v `pipeline/obrazky.py`.

### Star Trek – fanouškovská vrstva, FIKCE (`pipeline/startrek_stahni.py`, `pipeline/startrek.py` → `startrek.json`)
- **Neoficiální extrapolace**, ne kánon ani oficiální mapa. Star Trek je ochranná známka Paramount; vrstva s ním není spojená.
- Zdroje (2. 10. 2026, MediaWiki API): Memory Alpha (kánon, licence **CC BY-NC**) a Memory Beta (licencovaná fikce vč.
  *Star Charts*, **CC BY-SA**) – kategorie Stars, Star systems, Planets: 14 686 stránek + stránky mocností. Bere se jen fakta
  (jméno, příslušnost, vzdálenosti, kvadrant); u každé soustavy odkaz na stránky wiki.
- Infoboxy: obecný parser (klíče s mezerami, prázdné hodnoty, víc řádků) – čte i `planetInfobox` z Memory Beta
  (~3 400 planet) a jejich soustavy ve tvaru „[[X]] [[star]] [[system]]“; obecné pojmy (G-type star, trinary star…)
  se jako soustavy neberou. Skutečná hvězda v Alfa/Beta nedostane mocnost z Gama/Delta (Epsilon Draconis „Dominion“ = okupace).
- *Star Trek: Star Charts* (Mandel 2002) sama použitá není (placená kniha); její údaje se dostávají přes Memory Alpha/Beta.
- Kvadranty: hranice Alfa/Beta = spojnice Slunce–centrum (Memory Alpha „Quadrant“); Beta je na galaktické délce 180–360°
  – ověřeno na skutečných hvězdách s uvedeným kvadrantem: **370/377 souhlasí**.
- Skutečné hvězdy (410; stav po opravě čtení Memory Beta 2. 10.): jméno z wiki → jasné hvězdy mapy (hvezdy.json) nebo SIMBAD (Sesame); přijato při shodě vzdálenosti
  (±30 % / 5 ly) nebo souhvězdí; jasná hvězda podle jména vždy (rozpor vzdáleností se v kartě uvede). Např. Vulkán = 40 (ο²) Eridani,
  Andorie = Prokyon, Wolf 359, Risa = ε Ceti, Omega Leonis.
- Fiktivní soustavy (64): poloha vypočtená relaxací z údajů „~N ly od Slunce“ a „N ly od X“ + strana kvadrantu + slabě k těžišti
  mocnosti a k rovině; medián odchylky od údajů 3 %, některé údaje si na wiki odporují (90 % pod ~98 %).
- Hlavní svět bez údajů (Romulus): směr těžiště soustav mocnosti, strana kvadrantu z wiki, vzdálenost = medián – **odhad**.
- Mocnosti bez jediné kotvy (Tholiané, Breenové, Gornové, Tzenkethiové, Talariani, Sheliakové, Son'a, Kzinti, Orioni): podle sousedů
  z Memory Beta / Memory Alpha (tabulka `NEIGHBORS` v pipeline, u každé citovaná stránka) – **odhad**.
- Gamma a Delta: schematické oblasti (`FAR`): Kazoni 70 000 ly (VOY Caretaker), Krenim 60–65 tis. ly, ostatní podle pořadí cesty
  Voyageru (skoky 9 500 / 20 000 ly z Memory Alpha „USS Voyager“) – **odhad**; Dominion 45 000 ly od centra (Memory Alpha:
  40–50 tis.), kánonických „70 000 ly od Bajoru“ s R0 mapy nejde splnit přesně (vychází ~66 500 ly).
- Ruční opravy: Tzenketh → Tzenkethi (wiki uvádí jen stav z roku 3196); Qo'noS ~15 ly od Omega Leonis (sektorový blok Omega Leonis,
  Memory Alpha); příslušnost se volí pro 24. století, stav z 32. století má přednost před 23. stoletím a okupacemi.
- Soustav jen s příslušností a bez jakéhokoli údaje o vzdálenosti je přes 1 000 – na mapu se nedávají (karta mocnosti je počítá).

- **Souvislá území** (`pipeline/startrek_uzemi.py` → `startrek-uzemi.bin.gz`, 100 kB): vlastní odvození z umístěných soustav,
  ne převzatá mapa. Mřížka 128 × 128 × 80 buněk po 5 ly kolem Slunce (±320 / ±320 / ±200 ly); buňka patří mocnosti
  s nejmenší „měkkou“ vzdáleností (soft-min přes 8 nejbližších soustav, šířka 6 ly), pokud je pod 30 ly; mezi mocnostmi hranice
  uprostřed; do 10 ly od soustavy patří buňka vždy její mocnosti (jinak Federace pohltí osamělý Bajor); pole měkké vzdálenosti rozmazané Gaussem σ = 8 ly a dutiny / zálivy do ~30 ly zaplněné (morfologické uzavření), ať okraj není poskládaný z koulí. Soustavy u okraje mřížky se do území nepočítají. Soustavy mimo mřížku (Rigel, β Lyr…) a vzdálené oblasti Gama/Delta zůstávají jako koule.
- **Katalog hvězd a planet** (`pipeline/startrek_katalog.py` → `startrek-katalog.json`, 950 kB, gzip 97 kB): všechny stránky
  kategorií Stars, Star systems, Planets z obou wiki (14 686 stránek) → 12 954 položek (2 379 hvězd, 5 523 soustav,
  5 052 planet; stejné jméno na obou wiki = jedna položka, přehledové stránky „Unnamed…“ vynechány, zrcadlový vesmír
  samostatně). Jen údaje z infoboxů a kategorií: druh, třída, soustava, příslušnost, kvadrant, vzdálenost od Slunce, pokud ji
  wiki uvádí. Žádné texty článků. Polohu na mapě má 991 položek (přes soustavu ve fanouškovské vrstvě).

### Let hvězdnou lodí – Star Trek, FIKCE (`src/trek/voyage.ts`, `ships.ts`, `warp.ts`)
- Polohy zastávek a vzdálenosti jsou skutečné z mapy; rychlosti a warp jsou fikce podle **Memory Alpha** (CC BY-NC),
  staženo 4. 10. 2026.
- Warp škála (stránka „Warp factor“): TOS v = w³ · c; TNG v = w^(10/3) · c do warpu 9, nad 9 exponenty Michaela Okudy
  9,2^3,338 · 9,6^3,34 · 9,9^3,5 · 9,99^3,9 · 9,9999^5,3 – mezi nimi lineární interpolace exponentu (vlastní odvození).
  Kontrola: warp 9 = 1 516 c, warp 6 = 392 c (shoda s tabulkou Memory Alpha).
- Lodě (stránky tříd na Memory Alpha): Galaxy – cestovní warp 6, max. 9,6 (TNG „Encounter at Farpoint“, „The Best of
  Both Worlds“); Constitution – cestovní warp 6, nouzový 8, stará škála (TOS „Amok Time“, „Obsession“; Memory Alpha u nich
  uvádí 384 c, což vzorci w³ = 216 c neodpovídá – aplikace počítá vzorcem); Intrepid – max. 9,975 (VOY „Caretaker“),
  běžně warp 6 (VOY „Dragon's Teeth“, „Pathfinder“); Defiant – warp 9,5 (DS9 „The Sound of Her Voice“), cestovní neuvedena;
  Bird-of-Prey třídy 5 – cestovní 8, max. 9,8 (PRO „Mindwalk“, „Terror Firma“, „Supernova“).
- Voyager: Memory Alpha uvádí podle technického manuálu pro warp 9,975 rychlost 3 053 c; interpolace Okudových exponentů
  dává víc (~6 700 c). Zdroje si tu odporují, aplikace používá interpolaci.
- Enterprise NX-01 (přidána 17. 10. 2026): Memory Alpha, „Enterprise (NX-01)“ – dokončena 2151, zpočátku teoretické
  maximum warp 4,5, warp 5 poprvé při útěku před lodí Mazaritů (ENT „Fallen Hero“); cestovní rychlost neuvádí.
- Na veřejném webu jsou modely lodí vlastní zjednodušené tvary z primitiv Three.js. Názvy lodí a ras jsou ochranné
  známky Paramountu – nekomerční fanouškovská vrstva.
- **Podrobné 3D modely – jen lokální verze** (17. 10. 2026, Ráďa: „stejně jako si detailně udělala sondy, udělej lodě“,
  vybral stažení fanouškovských modelů místo rozhodnutí ze 4. 10. „žádné převzaté modely“). Thingiverse, staženo
  tlačítkem Download 17. 10. 2026 do `pipeline/raw/lode/`, zpracováno `pipeline/lode_3d.py` → `lokalni/lode/*.glb`
  (na GitHub se nedávají; licence NC a značka Paramountu). Jen tvar (STL/OBJ bez barev): materiál trupu, pláty a okna
  dává aplikace, svítící díly (kolektory, mřížky warpu, deflektory, impulzní motory) určují pravidla podle polohy
  v `lode_3d.py` – vlastní odhad podle vzhledu lodí, ne z modelu.
  - **Barvy a nápisy** (17. 10. 2026, `PAINT` v `lode_3d.py`, `src/trek/liveries.ts`): podle Memory Alpha (stránky
    „Galaxy class model“ – Probertova tabulka Pantone, „Intrepid class model“, „NX class model“, „Constitution class
    model (original)“, „Klingon Bird-of-Prey (2280s)“, „Defiant class“; CC BY-SA, jen fakta, obrázky nepřebíráme)
    a wiki Červeného trpaslíka („Starbug“). Odstíny jsou přibližné převody / odečty ze záběrů.
  - Enterprise NX-01 – thing:1471520, nd4spd1919 (převod modelu Davida Metlesitse, MetlesitsFleetYards), **CC BY**
  - Enterprise-D – thing:1426971, nd4spd1919 (Metlesits), **CC BY**
  - Enterprise NCC-1701 – thing:1423364, Solid_Alexei, „Star Trek USS Enterprise Ultimate Collection“, **CC BY-NC**
  - Voyager – thing:1471587, nd4spd1919 (Metlesits), **CC BY**
  - Defiant – thing:1306137, nd4spd1919 (Metlesits), **CC BY**
  - Klingonský Bird-of-Prey – thing:1426990, nd4spd1919 (Metlesits), **CC BY**
  - Borgská krychle – thing:1608509, dmaccallum, **CC BY** (soubor obsahuje jednu stěnu – krychle je z ní složená šestkrát)
  - Kosmik 1 (Červený trpaslík) – thing:4585548, we3duk, **CC BY**
  - Pozor: modely Davida Metlesitse nahrál pod CC BY někdo jiný (nd4spd1919 uvádí, že design není jeho); původní
    podmínky autora jsme neověřili – pro veřejný web by se musely ověřit.

### Lodě Červeného trpaslíka – FIKCE (`src/trek/dwarf.ts`, `ships.ts`)
- *Červený trpaslík* (Red Dwarf) je dílo BBC / Grant Naylor Productions; nekomerční fanouškovská vrstva, označená v obou letech. Modely jsou vlastní
  geometrie, obrázky ani modely ze seriálu se nepřebírají (záběry na wiki jen prohlédnuté 23. 12. 2026).
- **Podoby lodi** – wiki Červeného trpaslíka (reddwarf.fandom.com, „Red Dwarf (ship)“, „Starbug“, text CC BY-SA, jen fakta): řady I–V podsaditá, asteroid
  v břiše; řada VIII a Remastered protáhlá, dva asteroidy; Back to Earth kratší, dva asteroidy, velká tryska vzadu; řady X–XII model z řady VIII bez
  prostřední třetiny, jeden velký asteroid a menší kolem. Zkrácení modelu o třetinu potvrzuje i reddwarf.co.uk (Series X, effects).
- **Rozměry a rychlost:** 5 mil podle reddwarf.co.uk (Space Corps Database), 6 mil podle wiki – uvádíme obojí. Nejvyšší rychlost 200 000 mil/h (wiki) = 0,03 % c;
  překonání rychlosti světla v „Future Echoes“ bez čísla. Ostatní nabízené rychlosti jsou zvolené.
- **Kosmik** – wiki „Starbug“: řady III–VI, přečíslování Kosmik 2 → 1, pásy („Terrorform“), ponor („Back to Reality“), řada VII větší trup, menší okno a nohy
  dozadu, číslo 19 („Can of Worms“, The Promised Land); zvednuté nohy v řadě VII a v „Back to Reality“ potvrzuje reddwarf.co.uk (Series VII, effects).
- **Odhad / volné:** poměry dílů a odstíny odečtené okem ze záběrů, členění trupu, tvar pásů, poloha nohou Kosmiku 19, o kolik je Kosmik z řady VII
  zvenku větší (kreslíme o 14 %; wiki uvádí 212 % jen u vnitřních prostor). Lodě nejsou navzájem ve skutečném měřítku.

### Písma (přibalená v aplikaci, `src/fonts.ts`)
- Exo 2 (nadpisy, od 18. 10. 2026 ve větvi `lokalni`; veřejný web zatím Chakra Petch), IBM Plex Sans, IBM Plex Mono – balíčky Fontsource (`@fontsource/*` 5.x), licence **SIL Open Font License 1.1**
  (pole `license` v package.json balíčků + soubor LICENSE v balíčku). Jen podmnožiny latin a latin-ext.
- Vesmírné vzhledy (23. 12. 2026) navíc: Oxanium (Severin Meyer), VT323 (Peter Hull), Rajdhani – Fontsource, **SIL OFL 1.1**. Stejná
  písma má Ráďova hra Space; soubory ze hry se nepřevzaly, berou se z balíčků Fontsource.
- Dřív se načítala z Google Fonts; přibalení kvůli offline režimu (etapa 7) a bez požadavků na Google.

### Vzhledy a ikony nabídky (23. 12. 2026, `src/themes-space.css`, sada ikon v `index.html`)
- Předloha: vzhledy menu Mlhovina, Hologram, Polární záře, Pancíř, Warp, Datový déšť a Terminál z Ráďovy vlastní hry
  Space (`C:\Dev\Space`, `MenuLooks.hlsl`, `MenuThemeStyles.asset`). Přepsané do CSS přechodů; **žádný soubor ze hry se nepřevzal**.
- Obrázky a ikony ze hry (`Art/UI/*.png`) nepoužité: v podkladech hry je doložený jen původ `IconGear.png` (vlastní, Python/PIL),
  u ostatních původ doložený není.
- Ikony nabídky a dlaždice znaků vzhledu Déšť kódu jsou vlastní kresba (SVG), bez cizích zdrojů.

### Nespolehlivé vzdálenosti → jen směr (10. 10. 2026, Ráďa: „jen směr hromadně“)
Pravidla v `pipeline/katalog.py` (`Vrstva.nespolehliva`), platí pro všechny katalogové vrstvy při každém přegenerování.
Objekt zůstane v seznamu a hledání se směrem, v kartě „neznámá (na mapě jen směr)“ a důvod v řádku zdroje.
- **Nejistota přes 100 %** (polovina intervalu dm–dp větší než vzdálenost) **nebo bez horní meze** (paralaxa menší než
  její chyba): 43 hvězdokup Hunt & Reffert (dříve 64–544 kpc), 5 jasných hvězd Hipparcos (β Phe, μ Sgr, ο¹ CMa, σ Ori,
  Almaaz), 3 masery u centra, 1 pozůstatek supernovy
- **Mimo disk** (jen typy, které do disku patří; R0 = 8,15 kpc): cefeidy a mračna MD17 nad 30 kpc od středu
  (14 cefeid – mají pak typ „bez vzdálenosti“ –, 31 mračen s kinematickou vzdáleností až 60 kpc); pulsary nad 80 kpc
  (J0048-7317 100 kpc, J0518-6939 – Magellanova mračna jsou ~50–60 kpc). Hvězdokupy ne – kulové v halu jsou přes 100 kpc.
- **Hvězdokupy:** Hunt & Reffert pod jménem kulové hvězdokupy z Baumgardta – vzdálenost do 25 % → duplicita, vynecháno
  (IC 1276 = Palomar 7); jinak přejmenováno „… (Hunt & Reffert)“ (Lynga 7: HR23 945 pc × Baumgardt 7 900 pc)

### Duplicitní jména (10. 10. 2026, bod 7 kontroly)
- Masery Reid 2019: dva masery „G123.06-06.30“ → jméno doplněné o OName: „G123.06-06.30 (NGC281)“ a „(NGC281W)“
- WISE H II (Anderson 2014): G021.596-00.161 a G039.388-00.143 jsou v katalogu dvakrát (poloha o 0,001° jinde) → jen jednou
- Sharpless: Sh2-42, 71, 78, 123, 176, 188, 200, 216 jsou ve skutečnosti planetární mlhoviny (González-Santamaría 2021
  je vede pod stejným jménem) → jen planetární mlhovina, „S N“ a LBN přešly do jejích aliasů
- Mračna Zucker 2020 se jménem oblasti H II (M16, M17, W3, W4, Mon R2, RCW38, Sh2-231, Sh2-232) → „… (mračno)“
- Lynds VII/7A: 4 temné mlhoviny bez čísla LDN (podle ReadMe) → „Lynds bez čísla LDN (Seq N)“ místo „LDN None“

### Aktualizace katalogů 10. 10. 2026 (PC)
- **Exoplanety:** NASA Exoplanet Archive PSCompPars znovu staženo – 6 445 planet ve 4 842 soustavách (dříve 6 375 / 4 780)
- **Hvězdokupy → Hunt & Reffert 2024** (A&A 686, A42; CDS J/A+A/686/A42, katalog CDS volně s citací): stejných 7 167 kup
  jako HR23 (polohy a vzdálenosti se nemění), nově zařazení podle Jacobiho poloměru – otevřená (vázaná) 5 647, pohybová
  skupina 1 309, „příliš daleko k zařazení“ 62 (nový typ „Vzdálená kupa“), kulové 132 (vynechány, kreslí Baumgardt),
  **vyřazené 17 vynechány** (cizí galaxie NGC 7793, NGC 247, M 81, Sextans A, Ant 2, Crt 2, Boo I, kupy v LMC/SMC
  a mostu mezi nimi, 2 chyby shlukování). Hmotnost: MassJ (uvnitř Jacobiho poloměru), jinak MassTot. Filtr kvality =
  vysoce kvalitní výběr autorů: CST ≥ 5 a CMD ≥ 0,5 u typu „o“ dává přesně 3 530 jako abstrakt (ověřeno)
- **Planetární mlhoviny – vzdálenosti z extinkce:** Deng, Wang & Jiang 2026, A&A 708 (Zenodo 10.5281/zenodo.23201969,
  verze 3 ze 7. 10. 2026, **CC BY 4.0**): 1 066 PN. Párování napřed podle jména, pak podle označení PN G (označení se
  v katalozích liší: GS21 „PN G069.4+-3.8“; „PN G158.3-05.6a“ je v GS21 Pa167, v Deng Sh 2-215). Kde je paralaxa
  (GS21), zůstává – obě metody se shodují (medián poměru 1,00, 251 PN). Nově vzdálenost u 701 PN z GS21 + 113 PN navíc
  (poloha SIMBAD/Sesame „PN jméno“ u 95, z označení PN G ±0,1° u 18). Planetárních se vzdáleností 405 → 1 220.
  HASH (hashpn.space) vyžaduje registraci účtu – nepoužito
- **BlackCAT – aktuální web** (https://www.astro.puc.cl/BlackCAT/transients.php, HTML tabulka 73 tranzientů, staženo
  10. 10. 2026 do raw/blackcat): 13 kandidátů navíc proti verzi 2016 (VizieR). Vzdálenost čtená jen z jednoznačných
  zápisů (x±y, x +a −b, a–b, ~x); meze a víc hodnot jen v poznámce („6 0.73±0.03“ u MAXI J1810-222 nejasné → jen směr);
  MAXI J1744-294 „1 pc of Sgr A*“ → vzdálenost R0
- **Kandidáti na spící černé díry z Gaia:** Müller-Horn et al. 2026, A&A 709, A62 (arXiv:2510.05982; Zenodo 19181131,
  **CC BY 4.0**): 389 červených obrů s fit_companion_mass > 3 M☉ a flag_quality (výběr podle popisu na Zenodu = počet
  v abstraktu). Nový typ „Kandidát z Gaia (spící, nepotvrzený)“; vzdálenost 1/paralaxa (všech 389 má chybu pod 100 %)


### Vesmír – galaxie (jen lokální verze, větev `lokalni`; `pipeline/galaxie_lv.py` → `galaxie-lv.json`)
- **Local Volume Database** (Pace et al., https://github.com/apace7/local_volume_database, **CC0**): galaxie Místní
  skupiny a Místního objemu – vzdálenosti s metodou a citací, M_V, poloměr polovičního světla, zploštění, PA u trpaslíků.
- **Updated Nearby Galaxy Catalog** (Karachentsev et al. 2013, AJ 145, 101; VizieR J/AJ/145/101): doplnění velkých
  galaxií do ~36 mil. ly, průměr a26 (Holmbergova izofota), b/a, sklon, typ T.
- **PGC / HyperLEDA** (Paturel et al. 2003; VizieR VII/237, přes CDS XMatch): natočení hlavní osy (PA) u 665 galaxií,
  kde ho LVDB nemá.

### Vesmír – fotky galaxií pro 3D vzhled (`pipeline/galaxie_foto.py` → `lokalni/galaxie-foto/`, **jen na PC, na GitHub ne**)
- Výřezy **CDS hips2fits** („This research made use of hips2fits, a service provided by CDS.“): **Pan-STARRS DR1**
  barevný (`CDS/P/PanSTARRS/DR1/color-z-zg-g`; Chambers et al. 2016, arXiv:1612.05560) pro dekl. ≥ −29,5° a galaxie
  < 30′, jinak **DSS2** barevný (STScI/NASA, barvy CDS – viz „Výřezy oblohy“ výše). Podmínky užití Pan-STARRS a DSS
  pro zveřejnění neověřené – fotky se nikam nenahrávají.
- Hvězdy popředí k zamaskování: **Gaia DR3** (Gaia Collaboration 2023; © ESA/Gaia/DPAC, CC BY-SA 3.0 IGO) – VizieR
  I/355/gaiadr3, u obřích polí (LMC, SMC, zorné pole > 6°) asynchronní dotaz do archivu ESA (gea.esac.esa.int, G < 13;
  synchronní dotaz se u ~38 tis. řádků uřízl). Popředí = ϖ/σ > 5 a ϖ > 0,1 mas, nebo vlastní pohyb > 3 mas/r (> 5σ).
- **3D tvar je model** (`src/universe/cloudWorker.ts`): každý pixel uvnitř clony (1,25 × poloměr) = paprsek ze Slunce,
  bod na něm podle hustoty modelu – exponenciální disk (Holmbergův poloměr ≈ 4 délkové škály, výška 0,1 škály,
  u nepravidelných 0,35) + výduť, eliptické a sféroidální jako zploštělý Plummerův sféroid. Sklon z UNGC, jinak
  z b/a (q₀ = 0,2). Ze Slunce (tlačítko „Jak ze Země“) oblak odpovídá fotce, z jiných úhlů je dopočtený – karta to říká.
  Průvodci v zorném poli (NGC 5195 u M 51) se z fotky vyříznou (jádro 0,7 poloměru) a kreslí se vlastním oblakem.
- Trpasličí galaxie bez fotky: procedurální Plummerův oblak z poloměru polovičního světla, zploštění a PA (LVDB).
- **12. 10. 2026 – realističtější vzhled** (verze 3 fotek, všech 680 přegenerováno z cache + nové výřezy):
  - Přednostně **SDSS DR9** barevný (HiPS `CDS/P/SDSS9/color`, hips2fits), když pokrývá celé pole (mimo pokrytí vrací
    hips2fits bílé nebo černé pole → Pan-STARRS → DSS2). SDSS má přirozené barvy a hladký vzhled galaxií. Citace SDSS:
    „Funding for SDSS-III has been provided by the Alfred P. Sloan Foundation, the Participating Institutions, the National
    Science Foundation, and the U.S. Department of Energy Office of Science“ (sdss.org – podmínky ověřit, fotky se
    nenahrávají). Výřez DESI Legacy Surveys DR10 (HiPS barevný) zkoušen na M 51 – zeleně tyrkysový, nepoužit.
  - Jemnější výřezy: 1024 px od 3′, 2048 px od 10′ (dřív 512 px do 8′).
  - Jas: asinh na **průměru kanálů** (dřív na nejjasnějším kanálu → červené prachové pásy jasné), β = 0,12, normování na
    99,7. percentil; barva z výřezu **před** odečtením pozadí (odečtení po kanálech ve slabých částech převracelo barvy),
    sytost 0,85. β je v `index.json` (`asinh_b`).
  - Aplikace roztažení vrátí (inverze asinh) a použije mírnější (β 0,35), dynamiku řeší **HDR** (`src/universe/post.ts`:
    poloplovoucí buffer, bloom nad 0,9, měkké rameno křivky nad 0,6) – jádro se nepřepálí a vnitřek má kontrast.
  - **Prach** je model z fotky: blok tmavší než rozmazané okolí (~3 % clony) – pod 0,3 vždy, pod 0,7 jen když je zároveň
    červenější (poměr R/B proti okolí); hvězdy za ním dostanou barvu okolí a prach v tenké vrstvě (0,35 výšky disku)
    pohltí po kanálech přesně ln(okolí/pozorované) → ze Země oblak sedí s fotkou, z boku je tmavý pás.
  - Hloubka na paprsku: kolem mediánu rozdělení (± 0,15 kvantilu), okno ± 6 výšek kolem roviny disku; paprsek mimo obrys
    disku (halo, výduť) kolem bodu nejblíž středu; u sféroidů celé rozdělení. Modré bloky v tenčí vrstvě (0,4 výšky),
    žluté v tlustší (do 1,2).
  - Jas oblaku podle střední povrchové jasnosti uvnitř Holmbergova poloměru (μ = M + 2,5 log(π a b) + 21,57; 22,5 mag/″²
    → 1, exponent 0,6, meze 0,25–1,6) – fotky jsou normované každá zvlášť.
  - Jednotlivé jasné hvězdy zblízka (asi každý čtvrtý blok, svítivost s mocninným rozdělením, jas ~1/d²) jsou ilustrace.
  - Galaxie bez a26 z UNGC (za hranicí ~36 mil. ly, např. NGC 4565, NGC 1023): průměr **D25 z PGC** (Paturel et al.
    2003, VizieR VII/237, logD25 v 0,1′; ze stejného párování CDS XMatch jako PA) – 80 galaxií, v kartě označeno.

### Vesmír – kosmická pavučina (jen lokální verze; `pipeline/pavucina.py` → `pavucina.json`, `pavucina.bin.gz`)
- **2M++ katalog** (Lavaux & Hudson 2011, MNRAS 416, 2840; VizieR J/MNRAS/416/2840): 67 083 galaxií (bez naklonovaných
  posuvů a umělých galaxií v zóně vyhýbání, bez galaxií do 11 Mpc). Vzdálenost **jen z rudého posuvu**: rychlost
  v soustavě Místní skupiny (apex 316 km/s k l = 93°, b = −4°, Karachentsev & Makarov 1996) / H0 = 73; členové skupin
  2M++ na průměrné rychlosti skupiny (potlačení „Božích prstů“).
- **Hustota 2M++** (Carrick et al. 2015, MNRAS 450, 317; cosmicflows.iap.fr, 136 MB): 257³, ±200 Mpc/h, vyhlazeno
  4 Mpc/h. **Pořadí os ověřeno na kupách** (Coma, Perseus, Panna, Norma): `d[i, j, k]` = X, Y, Z – stránka ke stažení
  má pravdu, README ne. Z hustoty 250 tis. bodů „mlhy“ (δ > 0, váha δ^1,5), h = 0,73.
- **Cosmicflows-4 skupiny** (Tully et al. 2023, ApJ 944, 94; VizieR J/ApJ/944/94/groups): 37 733 skupin, vzdálenost
  z DMzp, medián chyby 23 %. **Chyba souřadnic v tabulce skupin** (zjištěno 11. 10.): u 158 z 38 053 skupin leží
  GLON/GLAT (i RA/Dec) víc než 5° od průměrného směru členů z tabulky galaxií (kupa v Panně, 1PGC 41220: RA 220,8°,
  Dec −23,9° místo ~187°, +12°, odchylka 72°); ostatních 37 828 skupin do 1°. U těch 158 se bere průměrný směr členů
  (`group_lb` v pavucina.py). Do 11. 10. byly tyto skupiny (a popisky kup Panna, Vývěva) ve špatném směru.
- **Rychlostní pole CF4 – toky** (Courtois et al. 2023, A&A 670, L15, arXiv:2211.16390; projets.ip2i.in2p3.fr/cosmicflows,
  CF4_new_64-z008_velocity.fits 3,2 MB + _velocity_cube_error.fits 2,1 MB, staženo 11. 10.): 64³, hodnoty × 52 = km/s
  (stránka projektu). **Ověřeno:** složka v[k] míří podél osy k pole (−div v koreluje s hustotou téhož běhu 0,997,
  jiné přiřazení ≤ 0,79); pole [SGX, SGY, SGZ] bez převrácení (korelace hustoty CF4 64³ s hustotou 2M++ 0,39, ze 48
  orientací další nejlepší 0,13); krabice 1000 Mpc/h (korelace s 2M++ má maximum 950–1000 Mpc/h; věta v článku
  „64³ … about 8 h⁻¹ Mpc per voxel“ k této mřížce nesedí). Místní skupina v poli 550 km/s k l = 298°, b = 39°.
  Proudnice (Dupuy & Courtois 2023: RK4 po směru rychlosti): 4 166 čar od semínek po 20 Mpc/h do 200 Mpc/h, krok
  2 Mpc/h, konec u rychlosti < 40 km/s, zacyklení nebo za 260 Mpc/h; barva = povodí semínka. **Kontrola:** konce proudnic
  povodí leží u atraktorů tab. A.1 (do 30 Mpc/h: Zajíc 90 %, Herkules 80 %, Laniakea a Perseus–Ryby 68 %, Shapley 46 %,
  Apus 31 % – mřížka 64³ je hrubší než 128³ povodí). Jas čáry podle poměru chyby pole a rychlosti.
- **Hustota CF4++** (Courtois, Mould, Hollinger, Dupuy & Zhang 2025, A&A 701, 187; projets.ip2i.in2p3.fr/cosmicflows,
  `CF4pp_mean_std_grids.npz`, 168 MB, staženo 12. 10. 2026; stránka: „If you use this data cite the article above“):
  průměr a rozptyl δ z 10 000 kroků HMC, 128³ přes 1000 Mpc/h, supergalaktické kartézské. **Pořadí os [SGX, SGY, SGZ]**
  podle `retrieve_CF4pp_grid_values.py` a ověřeno: Coma 1,59, Perseus 1,80, Shapley (A3558) 2,04, Herkules (A2151) 2,99,
  Kentaur 1,36 (99. percentil 0,78), prázdnota v Pastýři −0,92; obrácené pořadí dává Shapley 0,07. Mlha z ní jen za
  okrajem 2M++ (204–500 Mpc/h při h = 0,746), 300 tis. bodů, váha δ^1,5 × min(1, δ/2σ).
- **Povodí přitažlivosti** (Dupuy & Courtois 2023, A&A, arXiv:2305.02339; projets.ip2i.in2p3.fr/cosmicflows,
  CF4_new_128-z008_BoA.fits): 128³, 1000 Mpc/h, H0 = 74,6. Štítky 1–6 = Laniakea, Apus, Herkules, Zajíc,
  Perseus–Ryby, Shapley podle tab. A.1 – **ověřeno shodou objemů** (např. Laniakea 4 079 voxelů = 1,9·10⁶ (Mpc/h)³
  jako v tabulce). **Pole je indexované [SGZ, SGY, SGX]** (oprava 11. 10.: jen v tomto pořadí ze 48 možných leží všech
  6 atraktorů tab. A.1 ve svém povodí; dřívější „[SGX, SGY, SGZ] ověřeno na Shapleyho nadkupě“ bylo chybné – povodí
  byla do 11. 10. kreslená prohozená v X a Z). Atraktory z tab. A.1.
  Povrch marching cubes (scikit-image) po vyhlazení σ = 0,7 voxelu. Povodí SDSS (štítky 7–9) vynechána – sahají
  k okraji krychle.
- **Reliktní záření (CMB)** (Planck Collaboration 2020, A&A 641, A1; Planck PR3 2018, mapa SMICA
  `COM_CMB_IQU-smica_2048_R3.00_full`, složka I) přes HiPS CDS `CDS/P/PLANCK/R3/CMB` (HiPS © CNRS/Unistra, ODbL 1.0;
  data © ESA a Planck Collaboration – volně dostupná s uvedením ESA/Planck, **přesné podmínky Planck Legacy Archive
  ověřit** před použitím mimo PC). Výřez hips2fits 4096×2048 CAR v galaktických souřadnicích (střed se zadává v ICRS:
  RA 266,40499°, Dec −28,93617°; ra = dec = 0 dalo pootočenou mapu), staženo 13. 10. 2026. Kontrola: b ±90°, rozptyl
  106 µK (s rovinou Galaxie). Barvy ±300 µK po vzoru map ESA (ilustrační paleta), zbytky popředí podél roviny ponechány.
  Poloměr koule 46,5 mld. ly = zaokrouhlená dnešní vzdálenost místa, odkud záření vyšlo (ΛCDM; závisí na parametrech).
- Licence: katalogy CDS/VizieR; hustota a povodí volně ke stažení se žádostí o citaci (stránky autorů).
- **Popisky známých kup galaxií** (11. 10., `KUPY` v `pavucina.py` → `pavucina.json`, pole `kupy`): 14 kup. Dominantní
  galaxie podle CDS Sesame; **čísla Abell ověřena** kuželovým hledáním v ACO (Abell, Corwin & Olowin 1989, VizieR
  VII/110A, do 4′): Coma 1656, Perseus 426, Kentaur 3526, Hydra 1060, Norma 3627, Lev 1367, Herkules 2151, Ryby 262,
  2199, 3558. Poloha a vzdálenost = skupina CF4, do níž CF4 dominantní galaxii řadí (shoda polohy < 10″, cf4.tsv
  PGC → 1PGC); chyba v kartě je jen statistická (e_DMav). **Kontrola s literaturou:** Panna CF4 16,2 Mpc × 16,5 ± 1,1
  (Mei et al. 2007, SBF); Pec 19,7 × 20,0 ± 1,4 (Blakeslee et al. 2009). **Norma** v CF4 není (zóna vyhýbání) →
  skupina 2M++ (97 galaxií, průměr 4 889 km/s × 4 871 ± 54 km/s u Woudt et al. 2008, MNRAS 383, 445), vzdálenost
  z rudého posuvu 64 Mpc; „nejhmotnější kupa v oblasti Velkého atraktoru“ = název článku Woudt et al. 2008. Popisy
  krátké, obecně známé (Zwicky 1933 u Comy, Perseus nejjasnější kupa na rentgenové obloze, příslušnost k nadkupám).
  Kupa v Pávu (NGC 6876) vynechána – v CF4 ani v blízkosti skupiny není.
- Magellanova mračna v mapě Galaxie (`src/scene/magellan.ts`; od 23. 12. 2026 z hustoty hvězd Gaia, viz konec souboru): vzdálenosti LVDB (LMC Pietrzyński et al. 2019, SMC
  Cioni et al. 2000), rozměry a sklon UNGC; obří pole LMC/SMC maskovaná hvězdami Gaia DR3 G < 12 ze synchronního
  dotazu do archivu ESA (LMC 22 405 hvězd v kuželu 11,7°). Z fotky SMC vyříznuté 47 Tuc (NGC 104) a NGC 362 –
  polohy z vrstvy hvězdokup (Baumgardt & Vasiliev 2021).

### Výlety po Sluneční soustavě (jen lokální verze; `src/system/tours.ts`, 11. 10. 2026)
- Čísla v textech (poloměr, vzdálenost, oběh, počet měsíců) doplňuje aplikace z vlastních dat (JPL, viz Sluneční soustava).
- Zajímavosti o planetách a Měsíci: **NASA NSSDC Planetary Fact Sheet** (nssdc.gsfc.nasa.gov/planetary/factsheet,
  staženo 11. 10.): teploty (Merkur 167 °C, Venuše 464 °C, Země 15, Mars −65, Uran −195), tlak (Venuše 92, Mars 0,01 bar),
  délka dne (Merkur 4 222,6 h = 176 dní, Mars 24,7 h, Jupiter 9,9 h), rotace pozpátku (Venuše −5 832,5 h = 243 dní,
  Uran), sklon osy (Země 23,4°, Uran 97,8°), hustota Saturnu 687 kg/m³, Jupiter 1 898 × 10²⁴ kg = 2,5× součet ostatních
  planet (768,6), Pluto: sklon 17,2°, výstřednost 0,244, přísluní 4 436,8 × Neptun 4 471,1 mil. km; prstence u všech
  čtyř obřích planet.
- Měsíce: **NASA Science – „10 Things: Our Solar System's Most Marvelous Moons“** (Io nejaktivnější sopečné těleso, slapy
  až 100 m; Europa slaný oceán, možná 2× víc vody než pozemské oceány, Europa Clipper start 14. 10. 2024; Titan jediný
  měsíc s hustou atmosférou; Triton zpětný oběh, možná zachycený z Kuiperova pásu, gejzíry, Voyager 2 1989). Ganymed
  největší a Charon přes polovinu Pluta – z poloměrů v datech. Triton: sklon dráhy v datech 129° (zpětný oběh).
- Výlety se sondami: události přímo z časové osy JPL Horizons (sondy.json). U průletů kamera ukáže planetu k datu;
  polohy planet jsou z přibližných elementů (do ~4′), takže sonda může planetu zdánlivě minout o ~1–2 mil. km.

### 3D modely sond (jen lokální verze; `pipeline/sondy_3d.py` → `public/models/sondy/`, 11. 10. 2026)
- **Voyager** – NASA Science 3D Resources (science.nasa.gov/resource/voyager-3d-model), oba Voyagery jsou stejné konstrukce.
- **New Horizons** – NASA Science 3D Resources (science.nasa.gov/resource/new-horizons-3d-model, NASA VTAD 2019).
- **Pioneer 10** – NASA 3D Resources (github.com/nasa/NASA-3D-Resources, „3D Models/Pioneer 10“); Pioneer 11 má stejnou
  konstrukci, kreslí se týmž modelem (v kartě uvedeno).
- Licence: NASA 3D Resources „free to download and use“, bez autorských práv (NASA); v kartě sondy uveden zdroj.
- Měřítko: jednotky modelů jsou metry – anténa Pioneeru 2,74 m (skutečně 2,74 m), Voyageru 3,81 m (3,66 m), New Horizons
  1,89 m (2,1 m); kreslí se ve skutečné velikosti. Natočení: anténa k Zemi k danému datu (sondy drží spojení se Zemí,
  Pioneery rotují kolem osy antény); u Pioneeru je osa antény v modelu −Z, u ostatních +Y (ověřeno pohledem: k Zemi
  míří vydutá strana s ozařovačem). Skutečná orientace sond v daný den není k dispozici – toto je přiblížení.
- Převod @gltf-transform/cli: bez komprese Draco, textury WebP ≤ 1024 px (celkem 1,6 MB).
- **Mléčná dráha ve Vesmíru – umělecké ztvárnění** (12. 10. 2026, `pipeline/mlecna_draha_obraz.py` →
  `public/textures/galaxie/mlecna-draha-{2k,4k}.jpg` + `public/data/mlecna-draha-obraz.json`): ESA „The best Milky Way map,
  by Gaia“ (ESA505408), Wikimedia Commons, 5000 × 5000 px, SHA-1 6b2bd3e0…; © ESA/Gaia/DPAC, **CC BY-SA 3.0 IGO** (úpravy:
  pootočení o 5,81°, výřez, zmenšení – výsledek pod stejnou licencí). Umělecké ztvárnění, ne fotografie; pohled od severního
  galaktického pólu. Měřítko z verze se šipkou „You are here!“ (ESA506075, stejný výřez): hrot šipky (Slunce) (2605, 3545) px,
  střed výdutě (těžiště nejjasnějších 0,1 % pixelů) (2498,5; 2498,7) px → 1 051,7 px = R0 8,15 kpc → 7,75 pc/px, obrázek
  126 000 ly napříč. Orientace ověřena: bližší konec příčky na straně l > 0 (jako Wegg & Gerhard 2013). Ve Vesmíru nahrazuje
  body kulisy z mapy Galaxie (ta zůstává v pohledu Mléčná dráha).
- **Jas procedurálních trpaslíků ve Vesmíru** (12. 10. 2026): podle střední povrchové jasnosti μ = M_V + 2,5 log10(2π r_h²)
  + 21,57 mag/″² (r_h v pc, LVDB); zeslabení 10^(−0,4 (μ − 23)) v mezích 0,08–1; Plummer ořezaný na 4 r_h (dřív 6).
  Sagittarius (M_V −13,5, r_h 2,6 kpc, McConnachie 2012): μ ≈ 27 → 8 % jasu; rozměr zůstává podle katalogu (je skutečně
  velký, ~10 kpc, ale řídký a slabý).
- **Výseče DESI DR1 – pozorovatelný vesmír, bod B** (13. 10. 2026, `pipeline/desi_dr1.py` → `lokalni/desi/` jen na PC,
  na GitHub ne): DESI Data Release 1 (DESI Collaboration 2025, arXiv:2503.14745; AJ 171, 285), data.desi.lbl.gov,
  **CC BY 4.0** – citovat článek DR1, uvést úpravy a text „This research used data obtained with the Dark Energy
  Spectroscopic Instrument (DESI).“ (data.desi.lbl.gov/doc/acknowledgments/). Staženo 2,1 GB (velikosti souborů sedí
  se serverem): katalogy LSS v1.5 „clustering“ BGS_ANY (z 0,01–0,5), LRG (0,4–1,1), ELG_LOPnotqso (0,8–1,6), sever
  i jih = 10,03 mil. galaxií; kvasary z `QSO_cat_iron_cumulative_v0.fits` (ZWARN = 0, SPECTYPE = QSO, unikátní TARGETID)
  = 1,50 mil. (z do 6,1; 99 % pod 3,5). Úpravy: vzdálenost z rudého posuvu jako souřadnicová vzdálenost v Planck 2018
  (astropy Planck18), bez oprav na vlastní pohyby; kvantování poloh 0,8 mil. ly; mlha z přehustoty δ (sousedé v kouli
  ¾ velikosti sprajtu proti NX, normováno mediánem v pásmech z) – vizualizace, ne měření. n(z) kvasarů odhadnuto
  z počtů a podílu oblohy 0,324 (buňky ~1 čtv. stupně). Pozor: 2M++ má vzdálenosti s H0 = 73, DESI s 67,66 → v překryvu
  ~8 % rozdíl; DESI se při zapnuté pavučině blíž než ~2 mld. ly tlumí.
- **Model FLAMINGO – pozorovatelný vesmír, bod C** (13. 10. 2026, `pipeline/flamingo_stahni.py` + `flamingo_model.py` →
  `lokalni/flamingo/` jen na PC): **model, ne pozorování.** Simulace FLAMINGO L2p8_m9 (Schaye et al. 2023, MNRAS 526,
  4978; Kugel et al. 2023, MNRAS 526, 6103), světelný kužel hal pozorovatele 0 (Helly et al. 2026, Astronomy and
  Computing 57, 101159), dataweb.cosma.dur.ac.uk:8443/flamingo, čteno službou hdfstream. **Licence není uvedená**, jen
  povinné poděkování: „We acknowledge the Virgo Consortium for making their simulation data available. The FLAMINGO
  simulations were performed using the Durham Memory Intensive system managed by the Institute for Computational
  Cosmology on behalf of the STFC DiRAC facility (www.dirac.ac.uk).“ → jen pro PC; na web jen po dotazu u autorů.
  Vzorek 8 000 008 z 11 626 207 786 hal (úseky po 8 sousedních halech s náhodným začátkem, server neumí krok ≠ 1),
  153 MB; nejvzdálenější hala vzorku z = 11,2 (~32 mld. ly). Maska: vyřazeno blíž než 2 mld. ly a na obloze DESI
  (33,5 % oblohy, buňky ~1 čtv. stupně) do z = 3,5 → 5 684 697 hal. Natočení vůči naší obloze libovolné (osy simulace
  = galaktické osy). Vzorek je řídký (střední vzdálenost ~600 mil. ly) → vlákna pavučiny v modelu vidět nejsou, je to
  zrnitá výplň.
- **Model pavučiny FLAMINGO – opakovaná periodická krychle** (14. 10. 2026, `pipeline/flamingo_pavucina.py` →
  `lokalni/flamingo-pavucina/` jen na PC; nahradil řídký vzorek ze světelného kuželu výše, ten se v aplikaci už
  nepoužívá): **model / ilustrace.** FLAMINGO L1_m9 (krychle 1000 Mpc = 3,26 mld. ly, periodická), katalog SOAP
  (HBT-HERONS) snímek 77 = z 0; staženy celé sloupce InputHalos/HaloCentre, BoundSubhalo/StellarMass a TotalMass
  (15 329 653 subhal). Body: 1,5 mil. náhodně vybraných z 9,4 mil. galaxií s hvězdnou hmotností ≥ 10⁹ M☉. Mlha:
  hmota všech subhal na periodické mřížce 128³ (CIC, Gauss σ 6 Mpc), log(1 + δ). V aplikaci se krychle opakuje
  v mřížce až k okraji 46,5 mld. ly (vlákna navazují bez švů, struktura se opakuje každých 3,26 mld. ly); všude stav
  z = 0 (ve skutečnosti je dál mladší vesmír). Licence a poděkování jako u FLAMINGO výše.

### Snímky nových teleskopů v kartách (`pipeline/snimky.py` → `snimky.json`, 23. 12. 2026)
- 59 ručně vybraných snímků u 52 objektů, jen odkazy na soubory Wikimedia Commons; autora a licenci ukazuje karta.
- **Roman** (NASA, STScI, Caltech/IPAC; public domain): první snímky zveřejněné 7. 12. 2026 –
  https://www.stsci.edu/roman/news-and-events/roman-first-images
- **Webb** (ESA/Webb, NASA, CSA, STScI; CC BY 4.0, část public domain): datum zveřejnění z esawebb.org.
- **Euclid** (ESA/Euclid/Euclid Consortium/NASA; CC BY-SA 3.0 IGO). **Rubin** (NSF–DOE Vera C. Rubin Observatory; CC BY 4.0).

### Aktualizace dat 23. 12. 2026
- NASA Exoplanet Archive 6 488 planet / 4 877 soustav; JPL SBDB 1 604 870 těles, vzorek 3 230; LVDB **v1.1.3** (2. 12. 2026),
  1 355 galaxií; Wikidata (obrázky 1 908 bez jasných hvězd a sond, jména IAU). ATNF 2.9.0 a galstreams 1.2 beze změny.

### 3D modely mlhovin ze snímků Romanu (`pipeline/roman_wcs.py`, `pipeline/roman_modely.py` → `modely.json`, `model-*.bin.gz`; 23. 12. 2026)
- **Rekonstrukce:** směr a barva každého bodu jsou ze snímku, hloubka z literatury, jinak předpoklad. Co je co, říká karta objektu.
- Snímky: NASA, STScI, Caltech/IPAC (Roman, 7. 12. 2026), public domain; jádro mlhoviny Carina ESO/J. Emerson/M. Irwin/J. Lewis
  (VISTA, eso1828b), **CC BY 4.0**. Souřadnice snímků dopočtené z hvězd 2MASS (IRSA): zbytková chyba Orion 1,0″, Carina 0,65″, VISTA 1,2″.
- **Orion a Běžící muž:** Pabst et al. 2020 (A&A 639, A2, ověřeno v článku: bublina M 42 poloměr 1 360″, střed −520″/−550″ od θ¹ Ori C;
  M 43 150″; NGC 1977 500″ ≈ 1 pc; rozpínání 13, 6 a 1,5 km/s), O'Dell et al. 2021 (arXiv:2101.02801), Abel et al. 2004
  (astro-ph/0404399). Odhad: tvar stěny mezi změřenými body, výška schodu Bright Bar 0,2 pc (schod popisují Wen & O'Dell 1995,
  ApJ 438, 784; výšku jsme v dostupném textu nenašli), hloubka hvězd, tloušťka mračna.
- **Carina a NGC 3324:** Göppl & Preibisch 2022 (arXiv:2201.09097), Rebolledo et al. 2021 (arXiv:2012.14872), vzdálenost Hunt & Reffert 2023.
  Obrys bubliny Gum 31 je odečtený ze snímku. Předpoklad: hloubka plynu, mísa kolem hvězdokup, zvlnění. **Pruh mezi snímky Romanu
  a VISTA nezabral ani jeden** – slabý opar v něm je dopočtený z okolí.
- **Jádro Galaxie:** ze snímku nic. Lipman et al. 2026 (ApJ 1002, 24, tab. 1), Battersby et al. 2025 (arXiv:2410.17332), Schödel et al. 2014
  (A&A 566, A47), Launhardt et al. 2002 (A&A 384, 112). Jednotlivé hvězdy a tvar uvnitř mračen jsou náhodné, barvy ilustrační.
- **β Carinae zblízka:** ilustrace. Pole koronografu 0,14–0,45″ (arXiv:2607.12805, 2608.17348), zvětšené 4 000×.

### Magellanova mračna z hvězd Gaia (`pipeline/magellan_gaia_stahni.py`, `pipeline/magellan_gaia.py` → `magellan.json`, `magellan-*.bin.gz`)
- Počty hvězd Gaia DR3 v buňkách HEALPix 0,11°: LMC 7,7 mil., SMC 1,5 mil. **ESA/Gaia/DPAC, CC BY-SA 3.0 IGO.** Nahrazuje fotku DSS.
- Hloubka je model: LMC disk se sklonem 34,08° a uzlovou přímkou 309,92° (Luri et al. 2021, A&A 649, A7), tloušťka odhad. SMC protažené
  směrem k nám, východ a severovýchod blíž: Ripepi et al. 2017 (arXiv:1707.04500) mají cefeidy přes 25–30 kpc, nejvýchodnější o víc než
  8 kpc blíž než střed. Model je mírnější (±7 kpc), velikost je předpoklad.

### Galaxie ve Vesmíru na webu (`pipeline/galaxie_web.py` → `public/data/galaxie-web/`, `src/universe/diskModel.ts`)
- 47 fotek **SDSS** (výřezy CDS hips2fits, HiPS CDS s licencí ODbL 1.0; data SDSS public domain, obrázky CC BY,
  sdss.org/collaboration/image-use-policy). DSS a Pan-STARRS na web nejdou. Galaxie bez fotky mají **model**: typ, průměr, sklon
  a natočení z katalogu, u části výduť a ramena změřená na snímku.
- Podíl výdutě podle typu: mediány v pásmu K, Graham & Worley 2008 (arXiv:0805.3565), tab. 4 – ověřeno v článku.
- Úhel ramen podle typu je **odhad** (přímka 6° + 2,3° × T): že pozdější typy mají ramena otevřenější, uvádí Kennicutt 1981
  (AJ 86, 1847), jeho čísla po typech se nepodařilo ověřit.
- NGC 5195 se u M 51 kreslí ve vzdálenosti M 51 (katalog ji má o 70 kpc dál jinou metodou, obě galaxie se přitom dotýkají);
  při přeletu přímo k ní se plynule vrátí na místo z katalogu.

### Snímky 3D objektů s volnou licencí (`pipeline/galaxie_volne.py`, `sloupy.py`, `roman_modely.py`; 25. 12. 2026)
Podmínky ověřené 25. 12. 2026 na stránkách autorů. Autor a licence jsou v kartě každého objektu.
- **DESI Legacy Imaging Surveys DR10**, **CC BY 4.0** (legacysurvey.org/acknowledgment), výřezy HiPS CDS (ODbL 1.0): 23 galaxií. U NGC 4236, 6503,
  2787 a UGC 7699 chybí pásmo → ze snímku je jas, barva je typická.
- **ESO**, **CC BY 4.0** (eso.org/public/outreach/copyright): M 33 eso1424a, M 83 eso0825a, NGC 6744 eso1118a, NGC 5128 eso1221a, NGC 4945 eso0931a,
  NGC 55 eso0914a, NGC 253 eso1152a (ESO/INAF-VST, A. Grado, L. Limatola), NGC 247 eso1107a, NGC 3621 eso1104a (ESO a Joe DePasquale).
- **WISE a GALEX** (NASA/JPL-Caltech, public domain; HiPS CDS ODbL 1.0): M 31, NGC 6946, IC 342. Rozložení světla změřené, **barvy skládané**.
- **Webb** (**CC BY 4.0**, esawebb.org/copyright): Sloupy stvoření weic2216b (NASA, ESA, CSA, STScI; J. DePasquale, A. Koekemoer, A. Pagan), Kosmické
  útesy weic2205a (NASA, ESA, CSA, STScI) – z něj jen jemná kresba, barva a jas zůstávají z Romanu.
- Polohu snímků ESO a Webbu udávají jejich metadata AVM; kontrola: natočení galaxií ze snímků souhlasí s katalogem.
