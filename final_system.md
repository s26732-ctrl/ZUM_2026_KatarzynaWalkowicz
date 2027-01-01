# Finalny system

## Wybór

* Nazwa systemu: ResNet-18 + Image Augmentation + SGD-SVM (rozszerzenie C).
* Uzasadnienie wyboru na podstawie validation (jakość, koszt, ryzyka):

  Jakość: Podejście C uzyskało najwyższą wartość głównej metryki Macro F1 (0.3959) w porównaniu z podejściem pretrained B (0.3926), baseline A (0.1213) oraz trivial baseline (0.0276).
  Względem podejścia B odnotowano poprawę F1 dla 7 spośród 12 klas oraz wzrost liczby poprawnych predykcji o 33. Model uzyskał również najwyższe accuracy i macro recall.

  Koszt: Szacowany całkowity koszt obliczeniowy eksperymentu wzrósł z 54.80 do 97.16 minut, jednak dodatkowy koszt wynika głównie z ekstrakcji cech obrazów po augmentacji oraz treningu klasyfikatora.
  Augmentacja nie jest stosowana podczas predykcji, a architektura encodera, wymiar reprezentacji i rozmiar klasyfikatora pozostają niezmienione względem podejścia B.

  Ryzyko: Uzyskana poprawa skuteczności jest niewielka, a jej istotność statystyczna nie została wykazana. Analiza błędów nie potwierdziła jednoznacznego wzrostu odporności na potencjalnie problematyczne warunki występujące na zdjęciach z fotopułapek.
  Mimo tych ograniczeń podejście C zostało wybrane ze względu na najwyższą wartość metryki głównej przy zachowaniu takiej samej złożoności architektury systemu podczas predykcji.
  
* Wynik na validation (metryka główna i pomocnicze):
  * Macro F1: 0.3958689139
  * Accuracy: 0.5261741683
  * Macro precision: 0.4676837562
  * Macro recall: 0.3718163398

## Zapis systemu

1. Model: 

Zamrożony encoder ResNet-18 pretrained na zbiorze ImageNet-1K oraz klasyfikator liniowy SGD-SVM ze standaryzacją cech.

2. Zapisany model / checkpoint / rewizja modelu zewnętrznego, jeśli dotyczy:

* Klasyfikator: `results/final_system/resnet18_augmented_sgd_svm.joblib`
* Rozmiar klasyfikatora: 38.47 KiB.
* SHA-256 klasyfikatora: `9070be89372d31f98cc60e7bf153c0ebe48464b8387928f98891e94fb05ba040`
* Oryginalny plik klasyfikatora na Google Drive: `MyDrive/Biome-Health-Project/models/resnet18_augmented_sgd_svm.joblib`
* Model zewnętrzny: `torchvision.models.resnet18`
* Wersja wag: `ResNet18_Weights.IMAGENET1K_V1`
* Checkpoint: `resnet18-f37072fd.pth`
* Źródło wag: https://download.pytorch.org/models/resnet18-f37072fd.pth
* SHA-256 checkpointu: `f37072fd47e89c5e827621c5baffa7500819f7896bbacec160b1a16c560e07ec`

Dokładny checkpoint zidentyfikowano na podstawie wersji wag, nazwy pliku, źródła oraz pełnej sumy kontrolnej SHA-256. Nie ustalono odrębnego identyfikatora commita procesu pretrainingu.
Zachowano dokładną kopię klasyfikatora wytrenowanego w Zadaniu 4. Zgodność potwierdzono poprzez porównanie sum kontrolnych plików oraz wszystkich 4088 predykcji na validation.

3. Preprocessing:

* korekta orientacji obrazu na podstawie metadanych EXIF
* konwersja do RGB
* skalowanie do 256×256 pikseli z zachowaniem proporcji, czarnym paddingiem i interpolacją LANCZOS
* zapis obrazów w formacie JPEG, quality=85
* zastosowanie `ResNet18_Weights.IMAGENET1K_V1.transforms()`:
* skalowanie do 256 pikseli
* centralne kadrowanie do 224×224 pikseli
* konwersja do tensora
* normalizacja:
  * mean: [0.485, 0.456, 0.406]
  * std: [0.229, 0.224, 0.225]
* standaryzacja wyekstrahowanych cech za pomocą zapisanego StandardScaler, fitowanego wyłącznie na danych treningowych

Podczas predykcji nie jest stosowana augmentacja danych.

4. Reprezentacja:

Wektor 512 cech wyekstrahowanych za pomocą zamrożonego encodera ResNet-18 z końcową warstwą klasyfikacyjną zastąpioną przez `nn.Identity()`. Encoder pracuje w trybie ewaluacji, bez obliczania gradientów. Liczba zamrożonych parametrów encodera: 11 176 512. Liczba trenowanych parametrów encodera: 0.

5. Sposób agregacji reprezentacji (na przykład pooling), jeśli dotyczy: Global Average Pooling

6. Klasyfikator trenowany na frozen features, jeśli dotyczy:

Pipeline składający się z:
* StandardScaler
* SGDClassifier z funkcją straty `hinge` (liniowy SVM)

StandardScaler i klasyfikator dopasowano do 33 908 przykładów treningowych, obejmujących 16 954 oryginalne obrazy oraz 16 954 dodatkowych wariantów po augmentacji. Liczba parametrów klasyfikatora: 6156. Liczba wykonanych iteracji treningowych: 787.

7. Hiperparametry:

StandardScaler:
* `copy=True`
* `with_mean=True`
* `with_std=True`

SGDClassifier:
* `loss="hinge"`
* `penalty="l2"`
* `alpha=0.0001`
* `max_iter=3000`
* `tol=0.001`
* `random_state=21`
* `learning_rate="optimal"`
* `fit_intercept=True`
* `shuffle=True`
* `average=False`
* `class_weight=None`
* `early_stopping=False`
* `n_iter_no_change=5`
* `warm_start=False`

Pozostałe parametry zachowano zgodnie z domyślną konfiguracją SGDClassifier w scikit-learn 1.6.1.

Augmentacja zastosowana wyłącznie podczas przygotowania danych treningowych w zadaniu 4:
* RandomHorizontalFlip: p=0.5
* ColorJitter: brightness=0.2, contrast=0.2, saturation=0.1
* jeden dodatkowy wariant każdego obrazu treningowego
* deterministyczna strategia losowości: SEED + indeks obrazu

Ekstrakcja cech podczas ewaluacji:
* batch_size=64
* num_workers=2

8. Próg decyzyjny, jeśli istnieje:

Nie zostanie zastosowany dodatkowy próg decyzyjny. Klasa przewidywana jest za pomocą metody `predict()` zapisanego klasyfikatora, na podstawie najwyższej wartości funkcji decyzyjnej.

9. Seed: 21

10. Wersje bibliotek (albo odwołanie do pliku środowiska):

* Python: 3.13.18
* NumPy: 2.4.6
* pandas: 2.2.3
* PyTorch: 2.14.1+cu130
* torchvision: 0.29.1+cu130
* scikit-learn: 1.6.1
* joblib: 1.6.0

Pozostałe zależności zapisano w `requirements.txt`

11. Wersja danych i podziału (commit albo wersja plików w `splits/` użytych do finalnego systemu):

* Zbiór danych: Biome Health Project Maasai Mara 2018
* Źródło: https://lila.science/datasets/biome-health-project-maasai-mara
* Wersja metadanych: `2025.11.16.00`
* SHA-256 pliku metadanych: `a9c98e2de89282495795742cc85b36788f2ffa46c68b5d9fd4f89d98f5af8a73`
* Wersja podziału: commit `d740d326bca36dcadc6ded0d26dd9d67a943dad6` (tag `task-1`)
* Pliki podziału:
  * `splits/train_ids.csv`
  * `splits/validation_ids.csv`
  * `splits/test_ids.csv`
* Jednostka generalizacji: lokalizacja fotopułapki.

  | Zbiór | Liczba obrazów | Liczba lokalizacji |
  |---|---:|---:|
  | Train | 16954 | 123 |
  | Validation | 4088 | 26 |
  | Final test | 3747 | 27 |

Potwierdzono zgodność wszystkich trzech plików podziału z ich oryginalnymi wersjami z tagu `task-1`.

## Przechowywanie i uruchomienie

* Gdzie są duże pliki modelu (na przykład wagi) i jak je wczytać:

Wagi encodera ResNet-18 pobierane są automatycznie z oficjalnego źródła za pomocą biblioteki torchvision przy użyciu `ResNet18_Weights.IMAGENET1K_V1`. Wagi nie są przechowywane w repozytorium. Wytrenowany klasyfikator wraz ze StandardScaler znajduje się w `results/final_system/resnet18_augmented_sgd_svm.joblib` i jest wczytywany za pomocą `joblib.load()`

* Notebook albo skrypt, który uruchomi final test: `notebooks/05_final_analysis.ipynb`
* Potwierdzam, że system nie był trenowany ponownie po wyborze na validation: [tak]
