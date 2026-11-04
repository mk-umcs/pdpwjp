# Zadania z odczytu i zapisu danych wektorowych

## Zadanie 1 &mdash; Null Island
Napisz program, który tworzy plik Shapefile `null_island.shp` zawierający jeden obiekt &mdash; punkt o współrzędnych (0, 0) w układzie WGS84 (EPSG:4326). Plik ma mieć dwa pola tekstowe:
- `name` z wartością `"Null Island"`,
- `wikipedia_url` z wartością `"https://en.wikipedia.org/wiki/Null_Island"`.


## Zadanie 2 &mdash; siatka
Napisz program, który tworzy siatkę komórek o rozmiarze 5&deg; &times; 5&deg; pokrywającą obszar Europy i zapisuje ją do pliku `europe_grid.gpkg` w formacie GeoPackage.

Przyjmij następujący zasięg jako stałe w kodzie: długość geograficzna od -25&deg; do 40&deg;, szerokość geograficzna od 35&deg; do 72&deg;. Użyj układu współrzędnych WGS84 (EPSG:4326).

Każda komórka siatki powinna być prostokątem. Nadaj każdej komórce atrybuty: `row` i `col` (indeks wiersza i kolumny, licząc od 0, od południa na północ i od zachodu na wschód), `lon_min` i `lat_min` (współrzędne lewego dolnego rogu komórki) oraz `cell_id` &mdash; string w formacie `R02_C04`.

Do tworzenia geometrii możesz użyć `shapely.geometry.box`.

Popraw program tak, żeby umożliwiał w jakiś sposób podanie rozmiaru komórek oraz zasięgu siatki (np. za pomocą argumentów wiersza polecenia).


## Zadanie 3 &mdash; kontynenty
Napisz program, który wczytuje plik Shapefile [`ne_10m_admin_0_countries/ne_10m_admin_0_countries.shp`](https://box.pionier.net.pl/d/e1146147050143a89687/?p=%2Fwektorowe%2Fne_10m_admin_0_countries) i zapisuje jego zawartość do osobnych plików Shapefile &mdash; po jednym na każdy kontynent.

Pogrupuj kraje według wartości pola `CONTINENT`. Dla każdej grupy utwórz osobny plik Shapefile o nazwie w stylu `south_america.shp` (małe litery, spacje zamienione na podkreślniki). Każdy plik powinien zawierać te same pola co plik źródłowy i zachować oryginalny układ współrzędnych. Schemat pliku wyjściowego skopiuj ze schematu pliku źródłowego.


## Zadanie 4 &mdash; strefy czasowe
Napisz program, który dla zadanego punktu (lon, lat) wyznacza strefę czasową, a następnie zapisuje do pliku GeoPackage wszystkie kraje, które leżą w tej strefie. Informacja o strefach czasowych znajduje się w plikach w katalogu [`tz`](https://box.pionier.net.pl/d/e1146147050143a89687/?p=%2Fwektorowe%2Ftz).

Strefę czasową wyznacz, wczytując plik Shapefile ze strefami czasowymi i sprawdzając, który wielokąt zawiera zadany punkt. Na podstawie informacji z pliku [`ne_10m_admin_0_countries/ne_10m_admin_0_countries.shp`](https://box.pionier.net.pl/d/e1146147050143a89687/?p=%2Fwektorowe%2Fne_10m_admin_0_countries) wybierz te kraje, które leżą w wybranej strefie. Wynik zapisz do pliku `countries_in_{zone}.gpkg`, zachowując oryginalne pola i układ współrzędnych z pliku z krajami.  Fragment `{zone}` w nazwie pliku wynikowego ma być wartością pola `ZONE` odpowiedniej strefy z pliku ze strefami.

**Uwaga:**

- Plik ze strefami czasowymi nie ma topologii zgodnej z plikiem z państwami. Oznacza to, że państwa leżące na brzegu strefy mogą według danych częściowo wychodzić poza strefę. Poza tym państwa graniczące ze strefą mogą według danych częściowo znajdować się wewnątrz strefy. Zastanów się jak można rozwiązać ten problem.

- Dodatkowo istnieją państwa leżące w wielu strefach. W pliku wynikowym ma być tylko ta część państwa, która leży wewnątrz zadanej strefy.

## Zadanie 5 &mdash; miejscowości z powiatu
Napisz program, który filtruje dane z pliku [`ms_M1_UrzedoweNazwyMiejscowosci.gml`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Fwektorowe%2Fms_M1_UrzedoweNazwyMiejscowosci.gml) i zapisuje wybrane miejscowości do pliku w zadanym formacie. Program przyjmuje trzy argumenty z wiersza poleceń: format pliku wynikowego (`shp`, `gml` lub `json`, bez rozróżniania wielkości liter), nazwę województwa oraz nazwę powiatu (porównanie bez rozróżniania wielkości liter). Z pliku źródłowego wybierz wyłącznie miasta (odpowiednia wartość pola `RODZAJOBIEKTU`) należące do podanego powiatu i województwa. Plik wynikowy powinien zawierać tylko dwa pola: `nazwa` (z wartości pola `NAZWAGLOWNA`) i `gmina` (z wartości pola `GMINA`). Jako nazwę pliku wynikowego oraz nazwę warstwy (w przypadku formatów, które ją obsługują) użyj nazwy podanego powiatu.

Napisz wersję, która wymaga wyłącznie nazwy powiatu. Jeżeli taka sama nazwa występuje w wielu województwach, to program wyświetla tylko nazwy tych województw i kończy działanie.


## Zadanie 6 &mdash; Shapefile z danych Nominatim
Napisz program, który przyjmuje w argumencie wiersza poleceń nazwę obiektu geograficznego, wysyła ją do serwisu Nominatim przy użyciu biblioteki `geopy` i zapisuje wynik do pliku Shapefile.

Wywołaj metodę `geocode`, przekazując parametr `geometry` z wartością `"geojson"`. Typ geometrii pliku wynikowego powinien odpowiadać typowi geometrii zwróconej przez Nominatim. Plik wynikowy ma zawierać pola: `osm_id`, `osm_type`, `category`, `type` oraz `display_name` &mdash; wypełnione wartościami z odpowiedzi serwisu. Jako nazwę pliku wynikowego użyj nazwy zadanego obiektu (ze spacjami zamienionymi na znaki podkreślenia i samymi małymi literami).

- [dokumentacja GeoPy](https://geopy.readthedocs.io/)