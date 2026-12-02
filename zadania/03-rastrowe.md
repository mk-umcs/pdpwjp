# Zadania z odczytu i zapisu danych rastrowych

Przykładowe pliki z danymi znajdują się w katalogu [`rastrowe`](https://box.pionier.net.pl/d/e1146147050143a89687/?p=%2Frastrowe).

**Założenia dotyczące georeferencji**

W zadaniach 1&ndash;6, 14 i 19 możesz założyć, że siatka rastra jest zgodna z osiami układu współrzędnych, tzn.:

- każda komórka rastra opisuje prostokąt, którego boki są równoległe do osi układu współrzędnych (przekształcenie afiniczne nie zawiera obrotu ani ścinania),
- współrzędne na osi OX rosną w kierunku wschodnim, a na osi OY &mdash; w kierunku północnym,
- indeksy kolumn rastra rosną od zachodu na wschód, a indeksy wierszy &mdash; od północy na południe.

Oznacza to, że w przekształceniu afinicznym określającym georeferencję rastra współczynniki odpowiadające za zmianę współrzędnej x wraz ze zmianą indeksu wiersza oraz za zmianę współrzędnej y wraz ze zmianą indeksu kolumny są równe zero. Współczynnik określający zmianę współrzędnej x wraz ze zmianą indeksu kolumny jest dodatni, a współczynnik określający zmianę współrzędnej y wraz ze zmianą indeksu wiersza &mdash; ujemny.

Jeżeli w zadaniu nie podano inaczej, tworzony na podstawie rastra wejściowego raster wynikowy ma mieć takie same wymiary i georeferencję (układ współrzędnych i przekształcenie afiniczne).


(raster-info)=
## Zadanie 1 &mdash; informacje o rastrze
Napisz program, który dla pobranej od użytkownika nazwy pliku z rastrowymi danymi przestrzennymi wyświetli następujące informacje:

- format pliku (nazwę sterownika użytego do jego otwarcia),
- układ współrzędnych,
- rozmiar komórki (szerokość i wysokość w jednostkach układu współrzędnych),
- współrzędne lewego górnego wierzchołka rastra,
- liczbę kanałów,
- wymiary rastra (liczbę kolumn i wierszy),
- wartość oznaczającą brak danych (*nodata*) dla każdego kanału.

Jeżeli w pliku nie ma informacji o układzie współrzędnych lub nie jest ustawiona wartość *nodata* dla któregoś kanału, to program ma wyświetlić informację o tym. Jeżeli pliku nie udało się otworzyć, to program wyświetla tylko komunikat o błędzie i kończy działanie.


(raster-extent)=
## Zadanie 2 &mdash; zasięg przestrzenny rastra
Napisz program, który dla pobranej od użytkownika nazwy pliku z rastrowymi danymi przestrzennymi wyświetli współrzędne północnej, południowej, wschodniej i zachodniej krawędzi obszaru opisywanego przez raster (odpowiednie minimalne i maksymalne wartości współrzędnych x i y).


(raster-cell-by-index)=
## Zadanie 3 &mdash; odczyt danych z komórki o zadanych indeksach
Napisz program, który pobiera od użytkownika nazwę pliku z rastrowymi danymi przestrzennymi oraz indeksy wiersza i kolumny wybranej komórki rastra (liczone od 0). Program wyświetla wartości wszystkich kanałów w wybranej komórce oraz współrzędne środka komórki w układzie współrzędnych użytym w pliku.

Jeżeli indeksy są spoza poprawnego zakresu, to program wyświetla komunikat o błędzie.


(point-in-raster)=
## Zadanie 4 &mdash; punkt w obrębie rastra
Napisz program, który pobiera od użytkownika nazwę pliku z rastrowymi danymi przestrzennymi oraz współrzędne punktu w układzie współrzędnych użytym w pliku. Program wyświetla informację o tym, czy obszar opisywany przez raster zawiera zadany punkt.


(raster-cell-by-coords)=
## Zadanie 5 &mdash; odczyt danych dla punktu o zadanych współrzędnych
Zmodyfikuj program z [poprzedniego zadania](#point-in-raster) tak, żeby w przypadku gdy zadany punkt leży w obrębie rastra, wyświetlał również wartości wszystkich kanałów w komórce odpowiadającej temu punktowi.


(raster-overlap)=
## Zadanie 6 &mdash; nakładanie się obszarów rastrów
Napisz program, który dla dwóch pobranych od użytkownika nazw plików z rastrowymi danymi przestrzennymi sprawdzi, czy obszary opisywane przez te rastry przynajmniej częściowo się pokrywają (czy mają część wspólną o niezerowym polu powierzchni).

Możesz założyć, że oba pliki używają tego samego układu współrzędnych &mdash; program nie musi tego sprawdzać. Do sprawdzenia, czy obszary się pokrywają, użyj tylko przekształceń afinicznych i wymiarów rastrów (nie odczytuj wartości komórek).


(nodata-count)=
## Zadanie 7 &mdash; liczba komórek bez danych
Napisz program, który dla zadanego pliku wyświetli liczbę komórek z wartością *nodata*. Jeżeli plik ma więcej niż jeden kanał, to program ma zapytać użytkownika, dla którego kanału wyświetlić informację.

Program ma wyświetlić komunikat w postaci:

```
Wartość nodata nie jest ustawiona w zadanym pliku.
```

lub

```
Wartość nodata ustawiona na -9999.0. Liczba komórek z tą wartością to 508960.
```

Wartości `-9999.0` i `508960` są wartościami przykładowymi.


(merge-rgb-bands)=
## Zadanie 8 &mdash; tworzenie rastra wielokanałowego
Napisz program, który z trzech jednokanałowych plików rastrowych z wartościami typu `uint8` (8-bitowe liczby całkowite bez znaku, typ `Byte`) tworzy jeden plik GeoTIFF z trzema kanałami. Pliki wejściowe mogą mieć różne formaty. Nazwy plików wejściowych i pliku wynikowego pobierane są od użytkownika.

W pliku wynikowym kolejne kanały mają zawierać dane z kolejnych plików wejściowych. Dane georeferencyjne mają zostać skopiowane z pierwszego pliku wejściowego, a wartość *nodata* ma nie być ustawiona.

Jeżeli wymiary rastrów w plikach wejściowych są różne, typ danych w którymś pliku jest inny niż `uint8` lub któryś plik ma inną liczbę kanałów niż jeden, to program wyświetla komunikat o błędzie i kończy działanie.

Możesz przetestować program na plikach [`earth_2400_r.tif`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Frastrowe%2Fearth_2400_r.tif&dl=1), [`earth_2400_g.tif`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Frastrowe%2Fearth_2400_g.tif&dl=1) i [`earth_2400_b.tif`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Frastrowe%2Fearth_2400_b.tif&dl=1).


(rgb-grayscale)=
## Zadanie 9 &mdash; obraz w skali szarości
Napisz program, który pobiera od użytkownika nazwę pliku rastrowego z trzema kanałami RGB oraz nazwę pliku wynikowego. Program tworzy obraz w skali szarości i zapisuje go do pliku w tym samym formacie, również z trzema kanałami RGB.

Dla każdej komórki rastra wynikowego wartości we wszystkich trzech kanałach mają być takie same &mdash; równe średniej arytmetycznej z trzech wartości tej komórki w pliku wejściowym, zaokrąglonej do liczby całkowitej.

Możesz przetestować program na pliku utworzonym w [poprzednim zadaniu](#merge-rgb-bands).


(fahrenheit-to-celsius)=
## Zadanie 10 &mdash; przeliczanie jednostek temperatury
Napisz program, który na podstawie pliku rastrowego z temperaturą w stopniach Fahrenheita tworzy plik rastrowy z temperaturą w stopniach Celsjusza. Możesz założyć, że plik wejściowy nie zawiera komórek z wartością *nodata*.

Możesz przetestować program na pliku [`temp_f.tif`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Frastrowe%2Ftemp_f.tif&dl=1).


(temperature-difference)=
## Zadanie 11 &mdash; zmiana temperatury
W plikach [`temp1.tif`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Frastrowe%2Ftemp1.tif&dl=1) i [`temp2.tif`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Frastrowe%2Ftemp2.tif&dl=1) przechowywane są temperatury powietrza na tym samym obszarze, ale w różnych momentach.

Napisz program, który dla dwóch takich plików tworzy plik rastrowy z różnicą temperatur (wartości dodatnie tam, gdzie temperatura wzrosła, a ujemne tam, gdzie zmalała). Nazwy plików pobierane są od użytkownika.

Możesz założyć, że rastry wejściowe mają takie same wymiary i georeferencję oraz nie zawierają komórek z wartością *nodata*.


(elevation-classes)=
## Zadanie 12 &mdash; klasyfikacja na podstawie wysokości
Napisz program, który na podstawie pliku rastrowego z numerycznym modelem terenu tworzy plik rastrowy z klasyfikacją komórek na podstawie wysokości. Przyjmij następujące wartości w pliku wynikowym:

- `1` &mdash; dla terenów poniżej 200 m n.p.m. (niziny),
- `2` &mdash; dla terenów od 200 do 500 m n.p.m. włącznie (wyżyny),
- `3` &mdash; dla terenów powyżej 500 m n.p.m. (góry).

Na razie nie uwzględniaj możliwości wystąpienia wartości *nodata* (przyjmij, że wszystkie komórki zawierają wysokości). Nazwy plików wejściowego i wynikowego pobierane są od użytkownika.

Przetestuj program na pliku [`polska_dem_200.tif`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Frastrowe%2Fpolska_dem_200.tif&dl=1).


(elevation-classes-nodata)=
## Zadanie 13 &mdash; klasyfikacja z uwzględnieniem braku danych
Zmodyfikuj program z [poprzedniego zadania](#elevation-classes) tak, żeby uwzględniał komórki z wartością *nodata* w pliku wejściowym. Komórki te mają mieć w pliku wynikowym wartość `0`. Ustaw wartość *nodata* pliku wynikowego na `0`.


(land-use-stats)=
## Zadanie 14 &mdash; powierzchnia i wysokość terenów wybranej kategorii
W pliku [`land_use.tif`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Frastrowe%2Fland_use.tif&dl=1) znajdują się informacje o strukturze użytkowania ziemi. Wartości komórek rastra odpowiadają następującym kategoriom:

| Wartość | Kategoria |
| --- | --- |
| 1 | Evergreen Needleleaf Forest |
| 2 | Evergreen Broadleaf Forest |
| 3 | Deciduous Needleleaf Forest |
| 4 | Deciduous Broadleaf Forest |
| 5 | Mixed Forest |
| 6 | Closed Shrublands |
| 7 | Open Shrublands |
| 8 | Woody Savannah |
| 9 | Savannahs |
| 10 | Grasslands |
| 11 | Permanent Wetlands |
| 12 | Croplands |
| 13 | Urban and Built-Up |
| 14 | Cropland / Natural Vegetation |
| 15 | Snow and Ice |
| 16 | Barren or Sparsely Vegetated |
| 17 | Water Bodies |

Napisz program, który wyświetli użytkownikowi powyższe kategorie, a następnie dla wybranej przez użytkownika kategorii wyświetli:

- powierzchnię zajmowaną przez obszary należące do tej kategorii (w km²),
- maksymalną wysokość, na jakiej występują obszary należące do tej kategorii (na podstawie danych z pliku [`polska_dem_200.tif`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Frastrowe%2Fpolska_dem_200.tif&dl=1)).

Możesz założyć, że oba rastry mają takie same wymiary i georeferencję, a jednostką układu współrzędnych jest metr. Powierzchnię wyznacz na podstawie liczby komórek i pola powierzchni pojedynczej komórki w układzie współrzędnych rastra. Przy wyznaczaniu maksymalnej wysokości nie uwzględniaj komórek, dla których nie ma danych o wysokości.


(elevation-above-threshold)=
## Zadanie 15 &mdash; procent obszaru powyżej zadanej wysokości
Napisz program, który pobiera od użytkownika nazwę pliku z numerycznym modelem terenu oraz wysokość, a następnie wyświetla informację o tym, jaki procent obszaru opisywanego przez raster znajduje się powyżej zadanej wysokości (procent powierzchni oblicz na podstawie liczby komórek). Jeżeli w pliku jest ustawiona wartość *nodata*, to program wyświetla dwie wartości:

- procent względem liczby wszystkich komórek rastra,
- procent względem liczby komórek, dla których są dane.

**Uwaga:** program ma poprawnie obsługiwać także przypadek, w którym wartość *nodata* jest większa od zadanej przez użytkownika wysokości. Komórek z wartością *nodata* nie zaliczaj do komórek znajdujących się powyżej zadanej wysokości.


(raster-value-range)=
## Zadanie 16 &mdash; wybór wartości z zadanego przedziału
Napisz program, który pobiera od użytkownika nazwę istniejącego jednokanałowego pliku rastrowego, nazwę pliku wynikowego oraz dwie liczby rzeczywiste określające krańce przedziału domkniętego. Program tworzy plik wynikowy &mdash; kopię pliku wejściowego, w której wartości spoza zadanego przedziału zostały zastąpione wartością *nodata*.

Wartość *nodata* ma zostać skopiowana z pliku wejściowego. Jeżeli nie jest w nim ustawiona, to wartość tę pobierz od użytkownika i ustaw ją jako wartość *nodata* pliku wynikowego.


(compare-rasters)=
## Zadanie 17 &mdash; porównywanie danych rastrowych
Pliki [`slope_arcgis.tif`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Frastrowe%2Fslope_arcgis.tif&dl=1) i [`slope_qgis.tif`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Frastrowe%2Fslope_qgis.tif&dl=1) są wynikami operacji *slope* (obliczania nachylenia) dla tego samego numerycznego modelu terenu. Pierwszy jest wynikiem działania programu ArcGIS, a drugi &mdash; programu QGIS (korzystającego w tym przypadku z biblioteki GDAL).

Napisz program, który dla dwóch zadanych plików sprawdzi, czy dane rastrowe są identyczne, tzn. czy rastry mają takie same wymiary i liczbę kanałów oraz takie same wartości w odpowiadających sobie komórkach. Jeżeli wymiary i liczba kanałów się zgadzają, ale wartości komórek są różne, to program ma wyświetlić największą wartość bezwzględną różnicy wartości odpowiadających sobie komórek.


(temperature-extrapolation)=
## Zadanie 18 &mdash; ekstrapolacja temperatury
Napisz program, który na podstawie dwóch plików rastrowych z temperaturami z dwóch kolejnych momentów tworzy trzeci plik rastrowy za pomocą ekstrapolacji liniowej. Przyjmij, że różnica temperatur między plikiem wynikowym a drugim plikiem wejściowym ma być dla każdej komórki taka sama jak różnica między drugim a pierwszym plikiem wejściowym. Np. jeżeli w pierwszym pliku temperatura dla danej komórki wynosi 23 stopnie, a w drugim 20,5 stopnia, to w pliku wynikowym ma wynosić 18 stopni.

Jeżeli dla danej komórki w którymkolwiek z plików wejściowych nie ma danych (*nodata*), to w pliku wynikowym komórka ta również ma mieć wartość *nodata*.

Oprócz tego program ma wyświetlić następujące informacje o rastrze wynikowym:

- minimalną temperaturę,
- średnią temperaturę,
- maksymalną temperaturę,
- procent obszaru, dla którego nie ma danych (*nodata*),
- procent obszaru z temperaturą nieprzekraczającą 20 stopni,
- procent obszaru z temperaturą powyżej 20 stopni.

Przy obliczaniu minimalnej, średniej i maksymalnej temperatury uwzględniaj tylko komórki, dla których są dane. Wszystkie procenty obliczaj względem liczby wszystkich komórek rastra, a nie tylko komórek, dla których są dane.

Program ma sprawdzić, czy wymiary rastrów i dane georeferencyjne (układ współrzędnych oraz przekształcenie afiniczne) w obu plikach wejściowych są takie same. Typy danych w plikach wejściowych mogą być różne. Plik wynikowy ma być plikiem GeoTIFF z wartościami typu `float32`, georeferencją skopiowaną z plików wejściowych oraz wartością *nodata* ustawioną na `-9999.0` niezależnie od wartości *nodata* w plikach wejściowych.

Możesz przetestować program na plikach [`temp1_nodata.tif`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Frastrowe%2Ftemp1_nodata.tif&dl=1) i [`temp2_nodata.tif`](https://box.pionier.net.pl/d/e1146147050143a89687/files/?p=%2Frastrowe%2Ftemp2_nodata.tif&dl=1).


(south-facing-slopes)=
## Zadanie 19 &mdash; wyznaczanie południowych stoków
Napisz program, który na podstawie pliku rastrowego z numerycznym modelem terenu klasyfikuje komórki pod względem tego, czy leżą na południowym stoku. Przyjmij uproszczone kryterium: komórka leży na południowym stoku, jeżeli jej wysokość jest mniejsza od wysokości komórki sąsiadującej z nią od północy (z poprzedniego wiersza) i większa od wysokości komórki sąsiadującej z nią od południa (z następnego wiersza).

Dla komórek w pierwszym i ostatnim wierszu rastra uwzględnij tylko istniejącego sąsiada &mdash; odpowiednio od południa i od północy. W pliku wynikowym wartość `1` ma oznaczać komórkę na południowym stoku, a wartość `0` &mdash; pozostałe komórki.

Możesz założyć, że plik wejściowy nie zawiera komórek z wartością *nodata*. Nazwy plików wejściowego i wynikowego pobierane są od użytkownika.


(raster-smoothing)=
## Zadanie 20 &mdash; wygładzanie rastra
Napisz program wygładzający dane w zadanym pliku rastrowym. Wygładzanie ma polegać na zastąpieniu wartości każdej komórki nieleżącej na brzegu rastra średnią arytmetyczną wartości pięciu komórek &mdash; danej komórki i czterech komórek przylegających do niej bokiem.

Wszystkie średnie obliczaj na podstawie pierwotnych wartości komórek, a nie wartości już zmodyfikowanych. Wartości komórek brzegowych pozostaw bez zmian. Wygładzanie wykonaj niezależnie dla każdego kanału.

Możesz założyć, że plik nie zawiera komórek z wartością *nodata*.

Plik z wygładzonym rastrem ma zastąpić plik oryginalny.


(raster-smoothing-edges)=
## Zadanie 21 &mdash; wygładzanie rastra z uwzględnieniem komórek brzegowych
Zmodyfikuj program z [poprzedniego zadania](#raster-smoothing) tak, żeby wygładzanie obejmowało również komórki leżące na brzegu rastra. Podobnie jak dla pozostałych komórek, średnią obliczaj na podstawie wartości danej komórki i wartości wszystkich istniejących komórek przylegających do niej bokiem &mdash; dla komórek brzegowych nieleżących w rogach będzie to średnia z czterech wartości, a dla komórek leżących w rogach rastra średnia z trzech wartości.
