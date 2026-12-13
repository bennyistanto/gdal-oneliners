# Glossary of the Bahasa Indonesia edition

The general terms are those of the two reviewed Indonesian editions, *pygrass-climate-analysis* (review 2026-11-30) and
*postgis-crop-insurance* (review 2026-12-02), so that the OSGeo Indonesia tutorials speak the same language. Where the two
differ, the later one counts: `file` (not `berkas`), `Periksa sebelum lanjut` (not `Lihat dulu sebelum lanjut`), and the decimal comma. The terms for GDAL and cartography were added with Chapters 0 to 17 (2026-12-04) and were corrected after the review of all chapters on the same day.

## Conventions

- **Plain, literal language** (the author's rule, 2026-12-04): no idioms, metaphors, jokes or persons made of things, in titles and in the text, in both languages.
  If the English is figurative, make the English plain first, then translate it.
- Prose numbers: decimal comma, thousands dot (0,05; 4.455). Values that the reader must find in an output, and everything
  in backticks, stay as printed (`0.000556`). Version numbers keep dots (GDAL 3.12.3).
- Coordinates in prose: 98,6 BT; 2,8 LU; 7 LS. Numbers that the reader types into a command keep the point: (-74.0, 40.7).
- "ledger Lnn" stays literal (the render filter links it).
- `Anda` for the reader, `kita` for what reader and author do together, `saya` for the author.
- Words of the command line stay English and in backticks: `hillshade`, `clip`, `--overwrite`.
- A file made by a line keeps its English name, also in Indonesian sentences.
- The ending *-nya* with a hyphen after words that are still English: `environment-nya`, `zip-nya`, `tile-nya`, `driver-nya`, `mask-nya`, `font-nya`.
  Without a hyphen after words that are used like Indonesian ones: `filenya`, `layernya`, `foldernya`, `servernya`, `rasternya`, `gridnya`.
- *antar* is joined to the next word: `antarhalte`, `antargaris`. No space before `%` in prose: 99%.
- A part of an island that is also the name of a province: `Jawa bagian timur` (the region), `Jawa Timur` (the province).

## General terms

| English | Indonesian |
|---|---|
| Look before moving on | Periksa sebelum lanjut |
| Learning objectives / Before running | Tujuan pembelajaran / Sebelum menjalankan |
| Warm-up / Try it yourself / Troubleshooting / What comes next | Pemanasan / Coba sendiri / Pemecahan masalah / Selanjutnya |
| Symptom / Cause / Fix | Gejala / Penyebab / Solusi |
| file / folder / environment / layer / grid / tile / band | file / folder / environment / layer / grid / tile / band |
| command line / line (of commands) | baris perintah / baris |
| input / output / option / default | masukan / keluaran / opsi / nilai bawaan |
| error (message, wrong value) / warning | galat / peringatan |
| database / query / column / row | basis data / kueri / kolom / baris |
| browser / phone / e-mail | peramban / ponsel / surel |
| keep (rows, shapes: a filter) / store, save | mempertahankan / menyimpan |
| loop | perulangan (*loop*) |

## Maps and GDAL

| English | Indonesian |
|---|---|
| raster / vector / cell / pixel | raster / vektor / sel / piksel (cells on the ground, pixels in a picture) |
| shape / point / line / polygon | bentuk / titik / garis / poligon |
| "no data" | "tanpa data" |
| relief / height / shade | relief / ketinggian / bayangan |
| slope / aspect / ridge / valley | kemiringan, lereng / arah lereng / punggungan / lembah |
| contour line | garis kontur |
| crater, caldera / rim / steep slopes | kawah / bibir kawah / lereng curam |
| coordinate system / projection / datum | sistem koordinat / proyeksi / datum |
| mosaic | mosaik |
| band, near infrared, short-wave infrared | band, inframerah dekat, inframerah gelombang pendek |
| natural colours / plants, greenness | warna alami / tumbuhan atau vegetasi, kehijauan |
| box (bounding box) / outline / border | kotak / garis luar / batas |
| smooth, sharpen / very small areas (groups of cells) | haluskan, pertajam / area yang sangat kecil, bintik kecil |
| convex hull | *convex hull* (poligon cembung terkecil) |
| grid of hexagons | grid segi enam |
| ground control points | titik kontrol tanah (*ground control points*, GCP) |
| scan | hasil pindai |
| district (layer `district`) | kabupaten (the first time: kabupaten dan kota) |
| town | kota |
| the introduction (sections 1 to 9 of Chapter 0) / the collection / case | pengantar / koleksi / kasus |
| common problems with files | masalah umum pada file |
| noise | derau |
| antipode / opposite point (Chapter 1) | antipode / titik di seberang |
| source, steps, destination (of a line) | sumber, langkah, tujuan |
| classic programs / provisional | program klasik / bersifat sementara |
| clone, fork, bug, backtick | *clone*, *fork*, *bug*, *backtick* (italic) |
| to unpack (a zip) / to crash | mengekstrak / berhenti mendadak (*crash*) |
| equal-area / conformal / gnomonic projection | proyeksi sama luas / konform / gnomonik |
| ellipsoid / globe (the thing) / the Earth as a ball | elipsoid / bola dunia / bola |
| to stretch, to cut (a map) | meregangkan, memotong |
| net (of triangles, in geometry) / ring / ruler | jaring-jaring / cincin / penggaris |
| error in sizes, in shapes | kesalahan ukuran, kesalahan bentuk |
| the shortest way, a path (not a road) | jalur terpendek, jalur (*jalan* only for a road) |
| ballpark (PROJ) | *ballpark*, perkiraan kasar |
| Mecca / China / Great Britain | Makkah / Tiongkok / Britania Raya |
| ocean: Pacific, Indian, Atlantic | Samudra Pasifik, Hindia, Atlantik |
| overlap (of two shapes) | bagian yang bertumpukan |
| Borneo (island) / its Indonesian part | Pulau Kalimantan / Kalimantan |
| star chart / constellation / constellation lines | peta bintang / rasi (bintang) / garis rasi |
| right ascension / declination / magnitude / colour index | asensio rekta / deklinasi / magnitudo / indeks warna |
| local sidereal time / hour angle / meridian / zenith | waktu sideris lokal / sudut jam / meridian / zenit |
| altitude, azimuth (of a star) / horizon | ketinggian, azimut / cakrawala |
| to rise, to set (stars) | terbit, terbenam |
| light year / parsec / precession | tahun cahaya / parsek / presesi |
| Milky Way / plane of the galaxy / Southern Cross / North Star | Bima Sakti / bidang galaksi / Salib Selatan / Bintang Utara |
| sphere (in calculations) / disc / buffer | bola / cakram / *buffer* |
| reprojection / extent | proyeksi ulang / cakupan |
| depth section / cross-section / plate (Chapters 4, 9, 17) | penampang / penampang / lempeng |
| tropical cyclone, storm / track / storm strength (Chapter 5) | siklon tropis, badai / lintasan / kekuatan badai |
| timetable / route / trip / departure / interval (Chapter 6) | jadwal / rute / perjalanan / keberangkatan / jarak waktu |
| bus stop / station (GTFS) / train graph | halte / stasiun / grafik perjalanan kereta |
| gap / overlap / neighbours (Chapter 7) | celah / tumpang tindih / tetangga, bertetangga |
| distance to the coast / middle line / Voronoi diagram (Chapters 8, 11) | jarak ke laut / garis tengah / diagram Voronoi |
| profile line / summit / hollow, hole / short line downhill (Chapters 9, 10) | garis profil / puncak / cekungan, lubang / goresan, *hachure* |
| hue / brightness / front, eddy (Chapter 11) | rona / terang / front, pusaran |
| line of sight / observer / panorama / chain of summits (Chapter 12) | garis pandang / pengamat / panorama / rangkaian puncak |
| dekad / rainy season, dry season / circular chart (Chapter 13) | dasarian / musim hujan, musim kemarau / diagram melingkar (not *diagram lingkaran*, a pie chart) |
| thin plate spline / control point / points that were kept back (Chapter 14) | *thin plate spline* / titik kontrol / titik yang disisihkan |
| clear day / strip (of harvest, of land) / canal | hari cerah / jalur / kanal |
| ray (a part of a circle) | juring |
| shelter / safe place / open sea / village (Chapter 15) | selter / tempat aman / laut lepas / kelurahan |
| assumption / combination (in the code: `world`) / uncertain | asumsi / kombinasi / tidak pasti |
| command file (`.gdalg.json`, Chapter 16; in the outputs: *recipe*) | file perintah |
| up to date / aftershock / exit code | mutakhir / gempa susulan / *exit code* |
| map sheet / graticule / scale bar / legend, key / font (Chapter 17) | lembar peta / gratikul / skala batang / legenda / font |
| base line, advance (of a letter) / curve, arc | garis dasar, lebar huruf / lengkungan, busur |
| credit line of Copernicus DEM | stays in English, as the licence gives it |

## Corrections from the earlier reviews that apply here, too

| Not | But |
|---|---|
| tidak biasa (unusual) | tidak lazim |
| usang (out of date) | tidak mutakhir; "never old" = selalu mutakhir |
| mengganti file (overwrite) | menimpa file |
| bertemu, menyentuh (meets, touches: in a figurative sense) | dipakai bersama, digabungkan, memengaruhi |
| di atas (over an area) | untuk, pada, di ("di atas" only for drawing on top, or higher) |
| menggambarkan (draws) | menggambar, menampilkan, memvisualisasikan ("menggambarkan" = describes) |
| menyalakan (a setting) | mengaktifkan |
| Harapkan ... (Expect ...) | Seharusnya ..., Hasilnya kemungkinan ... |
| biaya (of computing) | beban waktu |
| berjalan (running sum, running mean) | kumulatif; bergerak (a sliding window) |
| menurut konstruksinya (by construction) | secara definisi |
| sebuah file mengetahui ... (knows) | memuat, menyimpan, mencatat |
| menginginkan (a program wants) | memerlukan, memakai, meminta |
| dengan tangan (by hand) | secara manual (but an old map *digambar dengan tangan*) |
| langkah (a sudden change of values between cells) | lompatan (*langkah* = a step of a procedure) |
| tercermin (mirrored) | terbalik seperti di cermin |
| hitungan (a count) | jumlah, jumlah kejadian |
| kueri di dalamnya (inner query) | subkueri |
| masker (mask of clouds) | mask |
| muka (face of a solid) | bidang (*sisi* = the side of a triangle) |
| lebih awal daripada UTC (ahead of) | lebih cepat daripada UTC |
| hanya menyimpan (keep only, when reading from the web) | hanya mengambil |
| mengurus (take care of) | menangani |
| Chili | Cile |
