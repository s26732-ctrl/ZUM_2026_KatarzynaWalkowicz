# Dziennik eksperymentów

## Wpis: DummyClassifier — trivial baseline

* **Data:** 24.11.2026 (uzupełnienie dokumentacji: 16.12.2026)
* **Zadanie:** 2 - baseline model
* **Poziom (A, B albo C):** A - trivial baseline
* **Cel albo hipoteza:** Wyznaczenie podstawowego punktu odniesienia dla oceny skuteczności modeli wykorzystujących reprezentacje cech obrazów.
* **Reprezentacja i preprocessing:** Brak ekstrakcji cech obrazów. Wykorzystano pomocnicze wektory zerowe, ponieważ klasyfikator nie korzysta z informacji o zawartości obrazów.
* **Model i hiperparametry:** DummyClassifier ze strategią `most_frequent`, przewidujący najliczniejszą klasę ze zbioru train (wildebeest).
* **Co jest zamrożone, a co trenowane:** Brak trenowanej reprezentacji. Klasyfikator wyznacza najliczniejszą klasę na podstawie etykiet ze zbioru train.
* **Sposób wyboru hiperparametrów (na validation albo walidacją krzyżową w obrębie train):** Strategia ustalona z góry. Nie przeprowadzano strojenia hiperparametrów.
* **Seed:** 21 (seed protokołu podziału danych; klasyfikator deterministyczny).
* **Wynik na validation (metryka główna i pomocnicze):** Macro F1 = 0.027647; accuracy = 0.198875; macro precision = 0.016573; macro recall = 0.083333.
* **Koszt (czas, sprzęt, pamięć):** Trening 0.017488 s. Środowisko Google Colab, CPU. Szczytowe zużycie pamięci nie było mierzone. Zachowano oryginalny czas treningu z Zadania 2.
* **Pliki z wynikami w 'results/':** `validation/dummy_metrics.json`, `validation/dummy_predictions.csv`.
* **Commit:** `d1f3715`
* **Wnioski:** Klasyfikator przewiduje wyłącznie klasę wildebeest, co prowadzi do bardzo niskiej wartości Macro F1. Wyniki stanowią punkt odniesienia dla oceny skuteczności modeli wykorzystujących cechy obrazów. Metryki i predykcje odtworzono podczas uzupełniania dokumentacji Zadania 2, potwierdzając zgodność z oryginalnymi wynikami oraz identyczność zbioru validation.

## Wpis: HOG + SGD-SVM — baseline A

* **Data:** 24.11.2026
* **Zadanie:** 2 - baseline model
* **Poziom (A, B albo C):** A
* **Cel albo hipoteza:** Sprawdzenie skuteczności klasycznego modelu liniowego SVM opartego na cechach HOG w klasyfikacji 12 gatunków zwierząt na zdjęciach z fotopułapek.
* **Reprezentacja i preprocessing:** Obrazy przeskalowane do 256×256 z zachowaniem proporcji i paddingiem. Ekstrakcja cech HOG z obrazów w skali szarości 128×128.. Standaryzacja cech przez StandardScaler.
* **Model i hiperparametry:** SGDClassifier z funkcją straty ‘hinge’ (liniowy SVM), ‘alpha=0.0001’, ‘max_iter=3000’, ‘tol=0.001’, ‘random_state=21’.
* **Co jest zamrożone, a co trenowane:** Reprezentacja HOG bez uczenia parametrów. Trenowany jest StandardScaler oraz klasyfikator liniowy na zbiorze train.
* **Sposób wyboru hiperparametrów (na validation albo walidacją krzyżową w obrębie train):** Wybór konfiguracji na podstawie wyników na zbiorze validation. Zbiór final test pozostaje niewykorzystany.
* **Seed:** 21
* **Wynik na validation (metryka główna i pomocnicze):** Macro F1 = 0.1213; accuracy = 0.2407; macro precision = 0.2012; macro recall = 0.1220.
* **Koszt (czas, sprzęt, pamięć):** Trening 1474 s (24 min 34 s). Środowisko Google Colab:
CPU: x86_64; Logical CPU cores: 2; Total RAM (GB): 12.67; Available RAM (GB): 10.05. Szczytowe zużycie pamięci nie było mierzone.
* **Pliki z wynikami w 'results/':** 'validation/baseline_a_metrics.json', 'validation/baseline_a_predictions.csv'.
* **Commit:** '106ea7d'
* **Wnioski:** Model osiąga niską skuteczność klasyfikacji, szczególnie dla części gatunków. Predykcje koncentrują się na kilku klasach, m.in. gazelle_thomsons i wildebeest. Analiza błędów wskazuje na trudności związane z małymi lub częściowo zasłoniętymi zwierzętami, dominacją tła oraz ograniczeniami reprezentacji HOG.

## Wpis: ResNet-18 + SGD-SVM — pretrained B

* **Data:** 15.12.2026
* **Zadanie:** 3 - pretrained model
* **Poziom (A, B albo C):** B
* **Cel albo hipoteza:** Sprawdzenie, czy wykorzystanie reprezentacji cech z zamrożonego modelu ResNet-18 pretrained na zbiorze ImageNet-1K poprawia skuteczność klasyfikacji 12 gatunków zwierząt na zdjęciach z fotopułapek w porównaniu z klasyczną reprezentacją HOG.
* **Reprezentacja i preprocessing:** Obrazy przeskalowane do 256×256 z zachowaniem proporcji i paddingiem. Konwersja do RGB, skalowanie do 256 pikseli z interpolacją biliniową, centralne kadrowanie do 224×224 oraz normalizacja zgodna z wymaganiami wag pretrained (mean: [0.485, 0.456, 0.406], std: [0.229, 0.224, 0.225]). Ekstrakcja cech za pomocą ResNet-18 z usuniętą końcową warstwą klasyfikacyjną. Reprezentacja w postaci wektora 512 cech uzyskanego po global average pooling. Standaryzacja cech przez StandardScaler. Nie stosowano augmentacji danych.
* **Model i hiperparametry:** ResNet-18 z biblioteki torchvision, z wagami `ResNet18_Weights.IMAGENET1K_V1` (checkpoint `resnet18-f37072fd.pth`), uzyskanymi w ramach nadzorowanego uczenia na zbiorze ImageNet-1K. Klasyfikator SGDClassifier z funkcją straty `hinge` (liniowy SVM), `alpha=0.0001`, `max_iter=3000`, `tol=0.001`, `random_state=21`. Źródło modelu i wag: https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.resnet18.html
* **Co jest zamrożone, a co trenowane:** Wszystkie parametry encodera ResNet-18 są zamrożone (11 176 512 zamrożonych parametrów, 0 trenowanych parametrów encodera). Ekstrakcję cech przeprowadzono w trybie ewaluacji, bez obliczania gradientów i aktualizacji wag. StandardScaler oraz klasyfikator liniowy dopasowano wyłącznie na zbiorze train.
* **Sposób wyboru hiperparametrów (na validation albo walidacją krzyżową w obrębie train):** Zachowano konfigurację klasyfikatora wybraną w Zadaniu 2, aby umożliwić porównanie reprezentacji HOG i ResNet-18 przy identycznych hiperparametrach klasyfikatora. Nie przeprowadzano dodatkowego strojenia hiperparametrów. Wykorzystano identyczny podział danych i metryki ewaluacji jak w podejściu A. Zbiór final test pozostaje niewykorzystany.
* **Seed:** 21
* **Wynik na validation (metryka główna i pomocnicze):** Macro F1 = 0.3926; accuracy = 0.5181; macro precision = 0.4757; macro recall = 0.3670.
* **Koszt (czas, sprzęt, pamięć):** Ekstrakcja cech train: 2599.97 s; ekstrakcja cech validation: 617.13 s; łączny czas ekstrakcji cech: 3217.11 s (53 min 37 s). Trening klasyfikatora: 70.78 s; predykcja na validation: 0.0195 s. Łączny zmierzony czas obliczeń: 3287.90 s (54 min 48 s). Środowisko Google Colab: GPU Tesla T4; CPU x86_64; Logical CPU cores: 2; Total RAM: 12.67 GiB. Ekstrakcja cech: batch_size=64, num_workers=2. Szczytowa alokacja pamięci GPU podczas ekstrakcji cech: 508.31 MiB. Szczytowe zużycie pamięci RAM nie było mierzone.
* **Pliki z wynikami w 'results/':** `validation/pretrained_b_metrics.json`, `validation/pretrained_b_predictions.csv`.
* **Commit:** `ec823ad`
* **Wnioski:** Wykorzystanie reprezentacji ResNet-18 pozwoliło zwiększyć Macro F1 z 0.1213 do 0.3926 (wzrost względny o 223.57%). Poprawę F1 uzyskano dla wszystkich 12 klas. Model B poprawnie sklasyfikował 1454 obrazy błędnie sklasyfikowane przez model A, jednocześnie wprowadzając 320 nowych błędów. Oba modele błędnie sklasyfikowały 1650 obrazów. Analiza błędów wskazuje na potencjalne trudności związane z niewielkim rozmiarem zwierząt na zdjęciach, dominacją tła, częściowym zasłonięciem zwierząt, słabym oświetleniem oraz podobieństwem wizualnym gatunków. Dodatkowym ograniczeniem może być centralne kadrowanie obrazów, prowadzące do utraty informacji przy ich krawędziach. W kolejnym zadaniu zostanie zbadany wpływ augmentacji na skuteczność klasyfikacji.
