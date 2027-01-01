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

## Wpis: ResNet-18 + augmentacja obrazów + SGD-SVM — extension C

* **Data:** 19.12.2026
* **Zadanie:** 4 - extension
* **Poziom (A, B albo C):** C
* **Cel albo hipoteza:** Sprawdzenie, czy zastosowanie augmentacji obrazów treningowych pozwala poprawić skuteczność klasyfikacji 12 gatunków zwierząt na zdjęciach z fotopułapek względem podejścia B, wykorzystującego reprezentację cech z zamrożonego modelu ResNet-18. Jako kryterium sukcesu przyjęto uzyskanie wyższej wartości Macro F1 na zbiorze validation niż w podejściu B. Hipotezę i kryterium sukcesu zapisano przed przeprowadzeniem eksperymentu (commit `b3d664e`).
* **Reprezentacja i preprocessing:** Zachowano preprocessing i reprezentację cech z podejścia B. Przed preprocessingiem wymaganym przez ResNet-18 zastosowano augmentację obrazów wyłącznie ze zbioru train: `RandomHorizontalFlip(p=0.5)` oraz `ColorJitter(brightness=0.2, contrast=0.2, saturation=0.1)`. Dla każdego obrazu treningowego wygenerowano jeden dodatkowy wariant, zwiększając liczbę przykładów treningowych z 16 954 do 33 908 przy zachowaniu pierwotnych proporcji klas. Cechy obrazów po augmentacji wyekstrahowano za pomocą zamrożonego modelu ResNet-18 z usuniętą końcową warstwą klasyfikacyjną. Reprezentacja w postaci wektora 512 cech uzyskanego po global average pooling. Wykorzystano wcześniej zapisane cechy oryginalnych obrazów ze zbiorów train i validation. Standaryzacja cech przez StandardScaler. Nie stosowano augmentacji zbioru validation.
* **Model i hiperparametry:** ResNet-18 z biblioteki torchvision, z wagami `ResNet18_Weights.IMAGENET1K_V1` (checkpoint `resnet18-f37072fd.pth`), uzyskanymi w ramach nadzorowanego uczenia na zbiorze ImageNet-1K. Klasyfikator SGDClassifier z funkcją straty `hinge` (liniowy SVM), `alpha=0.0001`, `max_iter=3000`, `tol=0.001`, `random_state=21`. Źródło modelu i wag: https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.resnet18.html
* **Co jest zamrożone, a co trenowane:** Wszystkie parametry encodera ResNet-18 są zamrożone (11 176 512 zamrożonych parametrów, 0 trenowanych parametrów encodera). Ekstrakcję dodatkowych cech przeprowadzono w trybie ewaluacji, bez obliczania gradientów i aktualizacji wag. StandardScaler oraz klasyfikator liniowy dopasowano od nowa wyłącznie na rozszerzonym zbiorze train. Liczba parametrów klasyfikatora pozostała niezmieniona (6156).
* **Sposób wyboru hiperparametrów (na validation albo walidacją krzyżową w obrębie train):** Zachowano konfigurację klasyfikatora oraz encodera z podejścia B, aby umożliwić porównanie skuteczności klasyfikacji z zastosowaniem augmentacji i bez niej. Konfigurację augmentacji ustalono przed przeprowadzeniem eksperymentu. Nie przeprowadzano dodatkowego strojenia hiperparametrów. Wykorzystano identyczny podział danych i metryki ewaluacji jak w podejściach A i B. Zbiór final test pozostaje niewykorzystany.
* **Seed:** 21. Augmentację przeprowadzono w sposób deterministyczny, wykorzystując seed wyznaczany indywidualnie dla każdego obrazu (`SEED + idx`).
* **Wynik na validation (metryka główna i pomocnicze):** Macro F1 = 0.3959; accuracy = 0.5262; macro precision = 0.4677; macro recall = 0.3718.
* **Koszt (czas, sprzęt, pamięć):** Ekstrakcja cech obrazów train po augmentacji: 2465.60 s; łączny czas ekstrakcji cech oryginalnych obrazów train, obrazów po augmentacji oraz obrazów validation: 5682.71 s. Trening klasyfikatora: 146.87 s; predykcja na validation: 0.0283 s. Dodatkowy czas obliczeń przy wykorzystaniu wcześniej zapisanych cech: 43.54 min. Szacowany całkowity czas obliczeń: 5829.61 s (97.16 min), obliczony na podstawie pomiarów z podejść B i C. Środowisko Google Colab: GPU Tesla T4; CPU x86_64; Logical CPU cores: 2; Total RAM: 12.67 GiB. Ekstrakcja cech: batch_size=64, num_workers=2. Szczytowa alokacja pamięci GPU podczas ekstrakcji cech obrazów po augmentacji: 497.44 MiB. Szczytowe zużycie pamięci RAM nie było mierzone. Rozmiar zapisanego klasyfikatora pozostał niezmieniony względem podejścia B (38.47 KiB). Po resecie środowiska Colab pliki wynikowe odtworzono na CPU na podstawie zapisanych cech i wytrenowanego klasyfikatora, bez ponownego treningu ani ekstrakcji cech. Czasy treningu i predykcji odtworzono z dokładnością dostępną w oryginalnych outputach notebooka.
* **Pliki z wynikami w 'results/':** `validation/extension_c_metrics.json`, `validation/extension_c_predictions.csv`.
* **Commit:** `33c716b`
* **Wnioski:** Zastosowanie augmentacji obrazów treningowych pozwoliło zwiększyć Macro F1 z 0.3926 do 0.3959 (wzrost względny o 0.82%), spełniając ustalone przed eksperymentem kryterium sukcesu. Poprawę F1 uzyskano dla 7 spośród 12 klas, natomiast dla pozostałych 5 klas odnotowano pogorszenie wyników. Model C poprawnie sklasyfikował 238 obrazów błędnie sklasyfikowanych przez model B, jednocześnie wprowadzając 205 nowych błędów. Oba modele błędnie sklasyfikowały 1732 obrazy. Analiza błędów nie wykazała jednoznacznego wzorca wskazującego na zwiększoną odporność modelu na konkretne warunki występujące na zdjęciach z fotopułapek. Uzyskana poprawa skuteczności była niewielka w stosunku do wzrostu szacowanego całkowitego kosztu obliczeniowego (77.30%). Przeprowadzony eksperyment nie pozwala określić indywidualnego wpływu poszczególnych transformacji ani rozdzielić wpływu zwiększonej różnorodności obrazów od wpływu podwojenia liczby przykładów treningowych. Nie oceniano istotności statystycznej uzyskanej poprawy ani stabilności wyników dla innych konfiguracji augmentacji i seedów. Wyniki nie dowodzą ogólnej skuteczności augmentacji obrazów ani poprawy skuteczności klasyfikacji na niezależnym zbiorze final test.

## Wpis: ResNet-18 + Image Augmentation + SGD-SVM — final evaluation

* **Data:** 02.01.2027
* **Zadanie:** 5 - final evaluation
* **Poziom (A, B albo C):** C
* **Cel albo hipoteza:** Niezależna ocena skuteczności systemu wybranego na validation oraz jego zdolności do generalizacji na nowe lokalizacje fotopułapek.
* **Reprezentacja i preprocessing:** Zachowano reprezentację 512 cech wyekstrahowanych za pomocą zamrożonego ResNet-18 oraz identyczny preprocessing jak w Zadaniu 4. Podczas ewaluacji nie stosowano augmentacji danych. Szczegółowa konfiguracja znajduje się w `final_system.md`.
* **Model i hiperparametry:** Oryginalny klasyfikator SGD-SVM wraz ze StandardScaler, wytrenowany w Zadaniu 4 i zapisany w `results/final_system/resnet18_augmented_sgd_svm.joblib`. Encoder ResNet-18 z wagami `ResNet18_Weights.IMAGENET1K_V1`. Nie zmieniano hiperparametrów ani konfiguracji systemu.
* **Co jest zamrożone, a co trenowane:** Zamrożono cały system, obejmujący encoder, StandardScaler i klasyfikator. Nie trenowano ponownie żadnego komponentu.
* **Sposób wyboru hiperparametrów (na validation albo walidacją krzyżową w obrębie train):** Nie przeprowadzano dodatkowego strojenia hiperparametrów. System C wybrano na podstawie wyników validation. System zapisano i zamrożono w commicie `f6699b5` oznaczonym tagiem `final-freeze`, przed wykorzystaniem final test.
* **Seed:** 21
* **Wynik na validation (metryka główna i pomocnicze):** Macro F1 = 0.3959; accuracy = 0.5262; macro precision = 0.4677; macro recall = 0.3718.
* **Wynik na final test (metryka główna i pomocnicze):** Macro F1 = 0.3421; accuracy = 0.4726; macro precision = 0.3999; macro recall = 0.3299. Ewaluacja obejmowała 3747 obrazów z 27 niezależnych lokalizacji fotopułapek.
* **Koszt (czas, sprzęt, pamięć):** Ekstrakcja cech final test: 15.50 s; predykcja klasyfikatora: 0.0179 s; łączny zmierzony czas inference: 15.51 s (średnio 4.14 ms na obraz). Środowisko Google Colab: GPU Tesla T4; CPU x86_64; Logical CPU cores: 2; Total RAM: 12.67 GiB. Szczytowa alokacja pamięci GPU: 497.44 MiB. Rozmiar klasyfikatora: 38.47 KiB; rozmiar checkpointu encodera: 44.66 MiB. Pomiar inference nie obejmuje pobierania i wstępnego skalowania obrazów.
* **Pliki z wynikami w 'results/':** `final_test/final_test_metrics.json`, `final_test/final_test_predictions.csv`.
* **Commit:** `96a66bd`
* **Wnioski:** Wartość Macro F1 na final test spadła o 13.59% względem validation. Pogorszenie F1 odnotowano dla 9 spośród 12 klas. Analiza błędów wskazała na potencjalne trudności związane z ograniczoną widocznością zwierząt, oświetleniem, podobieństwem gatunków i dominacją tła. Accuracy w poszczególnych lokalizacjach testowych wynosiło od 4.76% do 81.96%, wskazując na znaczne zróżnicowanie skuteczności. Wynik potwierdza pewną zdolność generalizacji systemu, ale nie dowodzi jego przewagi nad pozostałymi podejściami na final test ani skuteczności poza analizowanym zbiorem danych. System nie został zmodyfikowany po ewaluacji.
