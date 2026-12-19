# Projekt końcowy ZUM 2026/2027

To repozytorium rozwijasz przez cały semestr. Górna część tego pliku mówi, jak pracować. Dolna część to dokumentacja Twojego projektu, którą uzupełniasz w kolejnych zadaniach.

## Jak pracować z tym repozytorium

### Co robisz

Przeprowadzasz jeden wiarygodny eksperyment nadzorowanej klasyfikacji jednolabelowej. Każdy przykład ma dokładnie jedną klasę docelową. Pracujesz na tekście, obrazie, audio albo danych multimodalnych. Projekt jest indywidualny.

Projekt ma trzy poziomy:
1. **Poziom A. Punkt odniesienia.** Prosty, sensowny baseline.
2. **Poziom B. Podejście pretrained.** Co najmniej jedno podejście pretrained. Dobrym pierwszym krokiem jest zamrożony encoder i prosty klasyfikator. Fine tuning nie jest obowiązkowy.
3. **Poziom C. Jedno uzasadnione rozszerzenie.** Odpowiada na to samo pytanie projektu i nie zmienia zmiennej docelowej ani problemu klasyfikacyjnego.

Pełne zasady są w pliku [PROJECT_RULES.md](PROJECT_RULES.md). Przeczytaj je przed zgłoszeniem tematu.

### Od czego zacząć

1. Utwórz własne repozytorium z tego szablonu: wybierz „Use this template”, a następnie „Create a new repository”.
2. Nazwij repozytorium `ZUM_2026_ImięNazwisko`.
3. Repozytorium może być publiczne albo prywatne. Jeśli jest prywatne, dodaj konto prowadzącej wskazane na platformie kursu. Jeśli Twoje dane zawierają informacje osobowe albo wrażliwe, przeczytaj najpierw zasadę o prywatności w [zasadach projektu](PROJECT_RULES.md).
4. Przeczytaj [instrukcję zgłoszenia tematu](assignments/00_topic_submission.md) i zgłoś temat.

### Kolejność i terminy

Wszystkie terminy przypadają w niedzielę o godzinie 23:59. Wszystko oddajesz na platformie kursu.

| Etap | Instrukcja | Termin | Punkty | Co oddajesz |
|---|---|---|---|---|
| Zgłoszenie tematu | [00_topic_submission.md](assignments/00_topic_submission.md) | 21 października 2026 | 0, obowiązkowe | wypełniony szablon zgłoszenia |
| Zadanie 1 | [01_data_and_protocol.md](assignments/01_data_and_protocol.md) | 8 listopada 2026 | 15 | link do repozytorium i tag `task-1` |
| Akceptacja artykułu spoza listy | [scientific_paper_review.md](assignments/scientific_paper_review.md) | 22 listopada 2026 | 0, obowiązkowe dla źródeł spoza listy | pełny opis bibliograficzny oraz DOI albo oficjalny link |
| Zadanie 2 | [02_baseline.md](assignments/02_baseline.md) | 29 listopada 2026 | 15 | link i tag `task-2` |
| Artykuł naukowy | [scientific_paper_review.md](assignments/scientific_paper_review.md) | 6 grudnia 2026 | 10, poza projektem | plik PDF albo Markdown |
| Zadanie 3 | [03_pretrained.md](assignments/03_pretrained.md) | 20 grudnia 2026 | 20 | link i tag `task-3` |
| Zadanie 4 | [04_extension.md](assignments/04_extension.md) | 17 stycznia 2027 | 20 | link i tag `task-4` |
| Zadanie 5 | [05_final_evaluation.md](assignments/05_final_evaluation.md) | 31 stycznia 2027 | 30 | link oraz tagi `final-freeze` i `task-5` |

Projekt jest wart 100 punktów. Artykuł jest osobnym zadaniem za 10 punktów.

### Final test w skrócie

1. Final test wydzielasz w Zadaniu 1 i od razu go zamrażasz.
2. Do końca Zadania 4 nie uruchamiasz na nim żadnego modelu. Wszystkie porównania i wybór systemu robisz na validation.
3. W Zadaniu 5 wybierasz dokładnie jeden finalny system, zapisujesz go w `final_system.md` i tworzysz tag `final-freeze`.
4. Nie trenujesz systemu ponownie na `train + validation` ani na żadnym większym zbiorze.
5. Dopiero potem uruchamiasz final test, jeden raz, tylko dla tego systemu. Wynik testu nie może zmienić systemu.

Szczegóły są w [zasadach projektu](PROJECT_RULES.md), w części „Zasady final test”.

### Tagi Git

Każde oddanie wskazuje commit oznaczony tagiem. Oceniamy stan repozytorium z tego commita.

```bash
git add .
git commit -m "Zadanie 1: protokół i podział danych"
git tag -a task-1 -m "Zadanie 1"
git push origin main
git push origin task-1
```

Polecenie `git ls-remote --tags origin` pokazuje, czy tag jest już na GitHub. Tag możesz też utworzyć na stronie GitHub w zakładce Releases. Nie przesuwaj i nie usuwaj tagów po oddaniu.

### Gdzie co zapisujesz

| Miejsce | Co tam trafia |
|---|---|
| `README.md`, część dolna | dokumentacja projektu |
| `notebooks/` | notebooki kolejnych etapów |
| `src/` | kod wspólny dla notebooków (opcjonalnie) |
| `splits/` | identyfikatory przykładów train, validation i final test ([opis formatu](splits/README.md)) |
| `results/` | metryki i predykcje na validation, dziennik eksperymentów, wynik final test (dopiero po `final-freeze`); [opis układu](results/README.md) |
| `final_system.md` | zapis finalnego systemu (Zadanie 5); [szablon](templates/final_system_template.md) |
| `data/sample/` | mała próbka danych, jeśli licencja i zasady prywatności na to pozwalają |
| `templates/` | szablony do skopiowania |

### Czego nie wrzucasz

* pełnych zbiorów danych;
* dużych wag modeli i checkpointów (przechowujesz je poza repozytorium i opisujesz, gdzie są);
* danych, próbek ani identyfikatorów umożliwiających identyfikację osób;
* haseł, tokenów i kluczy API;
* plików tymczasowych środowiska.

Plik `.gitignore` blokuje typowe przypadki, ale to Ty odpowiadasz za zawartość repozytorium.

### Jak oceniamy

Liczy się poprawność metodologiczna, uzasadnienie decyzji i jakość analizy. Wysokość wyniku nie jest sama w sobie kryterium. Projekt z niższym F1, wykonany poprawnie i dobrze przeanalizowany, może dostać więcej punktów niż projekt z bardzo wysokim wynikiem uzyskanym przy wycieku danych. Kryteria każdego zadania są w jego instrukcji, a rubryka ogólna w [zasadach projektu](PROJECT_RULES.md).

---

# Dokumentacja projektu

Uzupełniaj sekcje w zadaniach podanych w nawiasach. Zastępuj teksty w nawiasach kwadratowych.

## Informacje ogólne

* Tytuł: Klasyfikacja gatunków dzikich zwierząt na podstawie obrazów z wykorzystaniem klasycznych metod uczenia maszynowego oraz transfer learningu
* Autor: Katarzyna Wałkowicz
* Modalność: obraz
* Problem klasyfikacji: Jednoetykietowa klasyfikacja zdjęć z fotopułapek do jednej z 12 klas gatunków dzikich zwierząt

## Problem i pytanie eksperymentalne (Zadanie 1)

Celem projektu jest automatyczna klasyfikacja gatunków dzikich zwierząt na podstawie zdjęć wykonanych przez fotopułapki. Główne pytanie eksperymentalne dotyczy tego, czy wykorzystanie reprezentacji cech z modelu ResNet-18 poprawia jakość klasyfikacji w porównaniu z klasycznym podejściem HOG + SVM oraz jaki wpływ na wyniki ma zastosowanie augmentacji danych.

Modele będą oceniane na zdjęciach pochodzących z lokalizacji fotopułapek niewykorzystanych podczas treningu, co pozwoli sprawdzić zdolność generalizacji na nowe lokalizacje.

## Dane i licencja (Zadanie 1)

Źródło danych: Biome Health Project Maasai Mara 2018, udostępniony przez LILA Science
https://lila.science/datasets/biome-health-project-maasai-mara

Licencja: Community Data License Agreement – Permissive, Version 1.0 (CDLA-Permissive-1.0).

Oryginalny zbiór zawiera 37 075 zdjęć i 100 kategorii. Po wykluczeniu zdjęć wieloetykietowych zostało 34 915 obrazów jednoetykietowych. Do projektu wybrano 12 klas gatunków dzikich zwierząt, obejmujących finalnie 24 789 zdjęć.
Wybrane klasy: baboon, buffalo, elephant, gazelle_thomsons, giraffe, hyena_spotted, impala, jackal, topi, warthog, wildebeest, zebra.

Etykiety gatunków oraz identyfikatory lokalizacji fotopułapek pochodzą z metadanych zbioru.
Metadane pobierane są za pomocą skryptu src/metadata_loader.py, a zdjęcia za pomocą src/image_downloader.py. Pełny zbiór zdjęć nie jest przechowywany w repozytorium. W katalogu data/sample/ znajduje się 10 przykładowych obrazów.

## Protokół (Zadanie 1)

* Jednostka generalizacji: Lokalizacja fotopułapki, identyfikowana na podstawie metadanych. Celem jest klasyfikacja zdjęć pochodzących z lokalizacji niewystępujących w zbiorze treningowym
* Podział: Grupowy podział danych z wykorzystaniem GroupShuffleSplit, według identyfikatorów lokalizacji fotopułapek. Żadna lokalizacja nie występuje w więcej niż jednym zbiorze. Wszystkie 12 klas są reprezentowane w train, validation i final test.
* Metryka główna i pomocnicze: Macro F1 jako metryka główna, ponieważ uwzględnia jakość klasyfikacji każdej klasy niezależnie od liczby jej przykładów. Metryki pomocnicze: accuracy, macro precision, macro recall oraz macierz pomyłek do analizy błędów.
* Seed: 21
* Final test: zamrożony w commicie z tagiem `task-1`, identyfikatory w `splits/`. Jeśli podział był później poprawiany, podaj commit poprawionej wersji i opisz zmianę w dzienniku zmian.

| Zbiór | Liczba przykładów | Liczba niezależnych jednostek |
|---|---|---|
| train |16 954 |123 |
| validation |4 088 |26 |
| final test |3 747 |27 |

## Wyniki (Zadania 2 do 5)

W Zadaniu 3 wykorzystano model ResNet-18 z wagami `ResNet18_Weights.IMAGENET1K_V1`, udostępnionymi przez bibliotekę torchvision. Celem pretrainingu była nadzorowana klasyfikacja obrazów do 1000 kategorii zbioru ImageNet-1K.

ResNet-18 jest konwolucyjną siecią neuronową wykorzystującą połączenia rezydualne. W projekcie usunięto końcową warstwę klasyfikacyjną, wykorzystując wektor 512 cech uzyskany po global average pooling jako reprezentację obrazu.

Wszystkie parametry encodera zostały zamrożone. Na zbiorze train dopasowano wyłącznie StandardScaler oraz klasyfikator SGD-SVM, zachowując konfigurację hiperparametrów z Zadania 2.

Limit długości sekwencji wejściowej nie dotyczy wykorzystanego modelu obrazowego. Zgodnie z preprocessingiem przypisanym do wag pretrained, obrazy wejściowe mają rozmiar 224×224 pikseli i trzy kanały RGB. W podejściu HOG wykorzystywano obrazy w skali szarości o rozmiarze 128×128 pikseli. Różnice wynikają ze specyfiki zastosowanych metod ekstrakcji cech.

Źródło opisu modelu i wag:
https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.resnet18.html

**Plan eksperymentu - rozszerzenie C (Zadanie 4)**

Wybór i uzasadnienie rozszerzenia:

Jako rozszerzenie podejścia pretrained B wybrano klasyczną augmentację obrazów treningowych. W Zadaniu 3 wykorzystanie reprezentacji z modelu ResNet-18 pozwoliło zwiększyć wartość Macro F1 z 0.1213 do 0.3926 względem podejścia bazowego HOG + SGD-SVM. Pomimo poprawy wyników dla wszystkich 12 klas, analiza błędów wskazała na potencjalne trudności związane ze zmiennymi warunkami oświetlenia, ograniczoną widocznością zwierząt oraz dominacją tła na zdjęciach. Zastosowanie augmentacji ma na celu zwiększenie różnorodności danych treningowych i potencjalną poprawę zdolności generalizacji modelu

Dla każdego obrazu treningowego zostanie wygenerowany jeden dodatkowy wariant z wykorzystaniem następujących transformacji:
- odbicie poziome (RandomHorizontalFlip, p=0.5)
- zmiana jasności (ColorJitter, brightness=0.2)
- zmiana kontrastu (ColorJitter, contrast=0.2);
- zmiana nasycenia kolorów (ColorJitter, saturation=0.1).

Liczba przykładów treningowych wzrośnie z 16 954 do 33 908, przy zachowaniu proporcji klas. Encoder, sposób ekstrakcji cech, konfiguracja klasyfikatora, podział danych, metryki oraz seed pozostaną takie same jak w podejściu B. Augmentacja będzie stosowana wyłącznie na zbiorze train.

Hipoteza badawcza:

Zastosowanie augmentacji obrazów treningowych przed ekstrakcją cech za pomocą zamrożonego modelu ResNet-18 poprawi jakość klasyfikacji gatunków dzikich zwierząt na zdjęciach pochodzących z lokalizacji fotopułapek niewykorzystywanych podczas treningu.

Kryterium sukcesu:

Hipoteza zostanie uznana za potwierdzoną w ramach przeprowadzonego eksperymentu, jeżeli podejście C uzyska wyższą wartość Macro F1 na zbiorze validation niż podejście pretrained B bez augmentacji danych (Macro F1: 0.3926). Dodatkowo przeanalizowane zostaną metryki pomocnicze, wyniki dla poszczególnych klas oraz zmiany w błędach klasyfikacji.

Wyniki na validation:


| **Podejście** | **Zadanie** | **Metryka główna** | **Metryki pomocnicze** | **Czas i sprzęt** | **Uwagi** |
| --- | --- | --- | --- | --- | --- |
| Trivial baseline (DummyClassifier) | 2 | Macro F1: 0.0276 | Accuracy: 0.1989; Precision macro: 0.0166; Recall macro: 0.0833 | Trening: 0.017488 s, Google Colab CPU | Strategia most_frequent, przewidywanie wyłącznie klasy wildebeest |
| Baseline (HOG + SGD-SVM) | 2 | Macro F1: 0.1213 | Accuracy: 0.2407; Precision macro: 0.2012; Recall macro: 0.1220 | Trening klasyfikatora: 24 min 34 s, Google Colab CPU | Niska skuteczność, częste przewidywanie klas gazelle_thomsons i wildebeest |
| Podejście pretrained (ResNet-18 + SGD-SVM) | 3 | Macro F1: 0.3926 | Accuracy: 0.5181; Precision macro: 0.4757; Recall macro: 0.3670 | Ekstrakcja cech: 53 min 37 s (Tesla T4); trening klasyfikatora: 70.78 s (CPU), Google Colab | Poprawa F1 dla wszystkich 12 klas, wzrost Macro F1 o 223.57% względem baseline A |
| Rozszerzenie | 4 | | | | |

Podejście pretrained poprawiło wartość Macro F1 z 0.1213 do 0.3926 względem podejścia HOG + SGD-SVM. Poprawę F1 zaobserwowano dla wszystkich 12 klas. Model B poprawnie sklasyfikował 1454 obrazy błędnie sklasyfikowane przez model A, jednocześnie wprowadzając 320 nowych błędów. Oba modele błędnie sklasyfikowały 1650 obrazów.

Wszystkie podejścia oceniono na tym samym zbiorze validation, obejmującym 4088 obrazów z 26 lokalizacji fotopułapek.

Wynik na final test, wyłącznie dla finalnego systemu i dopiero po utworzeniu tagu `final-freeze`:

| System | Metryka główna | Metryki pomocnicze |
|---|---|---|
| [nazwa z `final_system.md`] | | |

## Finalny system (Zadanie 5)

Pełny zapis jest w `final_system.md`. [Krótkie uzasadnienie wyboru na podstawie validation.]


## Reprodukcja

Projekt realizowany jest w Pythonie 3.13.18, w środowisku Google Colab. Kroki:

1. Sklonowanie repozytorium.
2. Instalacja zależności z `requirements.txt`.
3. Pobranie metadanych za pomocą `src/metadata_loader.py`.
4. Uruchomienie `notebooks/01_data_and_protocol.ipynb` w celu analizy danych i weryfikacji podziału.
5. Pobranie zdjęć za pomocą `src/image_downloader.py`.
6. Uruchomienie `notebooks/02_baseline.ipynb` w celu przygotowania trivial baseline, ekstrakcji cech HOG, trenowania modelu bazowego i ewaluacji na validation.
7. Uruchomienie `notebooks/03_pretrained.ipynb` w środowisku z dostępem do GPU w celu ekstrakcji cech za pomocą zamrożonego ResNet-18, trenowania klasyfikatora, ewaluacji na validation oraz porównania z podejściem bazowym.

Identyfikatory podziału train/validation/test znajdują się w `splits/`.

Wyniki Zadań 2 i 3 zapisano w `results/validation/`, a szczegóły eksperymentów w `results/experiment_log.md`.

Wyekstrahowane cechy oraz wytrenowane klasyfikatory przechowywane są poza repozytorium, na Google Drive, w katalogu `MyDrive/Biome-Health-Project/`. Cechy ResNet-18 znajdują się w podkatalogu `resnet18_features/`, a wytrenowany klasyfikator w `models/resnet18_sgd_svm.joblib`.

Wagi zamrożonego encodera ResNet-18 pobierane są automatycznie za pomocą biblioteki torchvision.

Eksperyment B przeprowadzono z wykorzystaniem GPU Tesla T4, CPU x86_64 (2 logiczne rdzenie) oraz środowiska z 12.67 GiB RAM. Ekstrakcja cech odbywała się z batch size=64 i num_workers=2. Łączny zmierzony czas obliczeń wyniósł 54 min 48 s, a szczytowa alokacja pamięci GPU podczas ekstrakcji cech wyniosła 508.31 MiB.

Zbiór final test nie był wykorzystywany do trenowania, wyboru ani ewaluacji modeli.


## Ograniczenia

Nierównomierna liczba zdjęć poszczególnych gatunków i lokalizacji, możliwe podobieństwo kolejnych zdjęć z tej samej fotopułapki oraz różnice w warunkach oświetlenia, jakości i tle obrazów. Podział według lokalizacji fotopułapki ogranicza ryzyko wycieku informacji pomiędzy zbiorami.

W przypadku podejścia pretrained dodatkowym ograniczeniem jest różnica pomiędzy domeną danych wykorzystanych podczas pretrainingu (ImageNet-1K) a domeną zdjęć z fotopułapek. Globalna reprezentacja obrazu może być podatna na wpływ tła, szczególnie gdy zwierzę zajmuje niewielką część zdjęcia. Centralne kadrowanie obrazów może dodatkowo prowadzić do utraty istotnych informacji znajdujących się przy krawędziach.

## Dziennik zmian

| Data | Zadanie | Co zmieniono i dlaczego |
|---|---|---|
|2026-11-06 |Zadanie 1 |Wybrano 12 klas, przeanalizowano dane, przygotowano grupowy podział train/validation/test według lokalizacji fotopułapek oraz skrypty pobierania danych |
| 2026-11-24 | Zadanie 2 | Przygotowano reprezentację HOG, wytrenowano model bazowy SGD-SVM, przeprowadzono ewaluację na validation oraz analizę błędów. Zapisano metryki, predykcje i dziennik eksperymentów. |
| 2026-12-16 | Zadanie 2 – uzupełnienie | Uzupełniono metryki pomocnicze, czas treningu, predykcje oraz dokumentację DummyClassifier zgodnie z uwagami prowadzącego. |
| 2026-12-16 | Zadanie 3 | Wykorzystano zamrożony encoder ResNet-18 pretrained na ImageNet-1K, wytrenowano klasyfikator SGD-SVM, przeprowadzono ewaluację na validation, porównanie z baseline A oraz analizę błędów. Zapisano metryki, predykcje i koszty obliczeniowe. |
| 2026-12-19 | Zadanie 4 - plan eksperymentu | Uzasadniono wybór augmentacji obrazów jako rozszerzenia podejścia pretrained, określono hipotezę badawczą, kryterium sukcesu oraz planowaną konfigurację eksperymentu przed jego uruchomieniem. |

## Licencja projektu

Dane wykorzystano zgodnie z licencją CDLA-Permissive-1.0.

W projekcie wykorzystano model ResNet-18 z wagami `ResNet18_Weights.IMAGENET1K_V1`, udostępnionymi za pośrednictwem biblioteki torchvision.

Model wykorzystywany jest w celach edukacyjnych i badawczych. Wagi pretrained nie są rozpowszechniane w repozytorium i pobierane są bezpośrednio z oficjalnego źródła.

Dokumentacja modelu:
https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.resnet18.html

Informacje dotyczące warunków wykorzystania modeli pretrained:
https://docs.pytorch.org/vision/stable/models.html

W dokumentacji wykorzystanego checkpointu ResNet-18 nie podano odrębnej, jednoznacznej licencji wag. Wagi nie są rozpowszechniane w repozytorium i pobierane są bezpośrednio z oficjalnego źródła torchvision.
