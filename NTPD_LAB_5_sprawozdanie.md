# Sprawozdanie nr 5
![PBS WTIiE logo CMYK poziom PL-01.png](https://pbs.edu.pl/upload/media/default/0001/01/b6cecfbda538ed95961609f41725eeecb1c0aaff.svg) <br>
**Nazwa ćwiczenia:** Serverless deployment – chmura vs on premise <br>
**Przedmiot:** Nowoczesne techniki przetwarzania danych [LAB]<br>
**Student grupa:** Szymon Piórkowski, gr. I<br>
**Data ćwiczeń:** 08.04.2026 r. <br>
**Data oddania sprawozdania:** 08.04.2026 r. <br>

## 1. Cel ćwiczenia
Celem ćwiczenia było wdrożenie modelu ML na Google Cloud run oraz porównanie zalet i wad wdrożeń serverless w chmurze z tradycyjnymi wdrożeniami na własnym serwerze.

## 2. Przebieg ćwiczenia

### **Część właściwa zadania**

### Zadanie 1: Przygotowanie lokalnego środowiska
1. Zainstaluj wszystkie niezbędne narzędzia (Python, Docker, pakiet gcloud). Skorzystaj się z aplikacji 
API z poprzednich zajęć. Sprawdź również plik Dockerfile, który będzie budować obraz z Twoją 
aplikacją. Zaprojektuj minimalny plik „.dockerignore”, aby uniknąć kopiowania zbędnych plików; 

Przygotowano środowisko lokalne do pracy. Zainstalowano wymagane narzędzia, takie jak Python, Docker oraz pakiet gcloud. Wykorzystano aplikację API stworzoną podczas poprzednich zajęć. Przygotowano również plik `.dockerignore`, który wyklucza zbędne pliki i katalogi co zmniejsza rozmiar obrazu Docker i przyspiesza proces budowania:

```
__pycache__/
*.pyc
*.pyo
*.pyd
.venv/
venv/
.env
.git
.gitignore
.idea/
.vscode/
data/
mlruns/
*.db
```

2. Stwórz konto w Google Run Cloud lub Render;

Stworzono konto w Google Cloud oraz skonfigurowano projekt o nazwie ntpd-lab05:
![Zrzut ekranu 2026-04-05 004218.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-05%20004218.png)


### Zadanie 2A: Publikacja obrazu w Google Container Registry / Artifact Registry
1. Skonfiguruj narzędzie gcloud do pracy z Twoim projektem. Postępuj zgodnie z dokumentacją 
Google Cloud:

Zainicjalizowano konfiguracje `glocud`:

```bash
gcloud init
```
![Zrzut ekranu 2026-04-06 203119.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20203119.png)

Przeprowadzono proces logowania użytkownika:

```bash
gcloud auth login
```
![Zrzut ekranu 2026-04-06 203231.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20203231.png)

Ustawiono aktywny projekt, w którym będą tworzone zasoby oraz wykonywane operacje:

```bash
gcloud config set project ntpd-lab05
```
![Zrzut ekranu 2026-04-06 203311.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20203311.png)

2. Włącz Google Container Registery (lub Artifactor Registery) w panelu Google Cloud lub z linii poleceń: 

Włączono usługę Artifact Registry, która umożliwia przechowywanie i zarządzanie obrazami Docker:

```bash
gcloud services enable artifactregistry.googleapis.com
```

![Zrzut ekranu 2026-04-06 204002.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20204002.png)


3. Zaloguj się do rejestru:

Skonfigurowano autoryzację Dockera: 

```bash
gcloud auth configure-docker
```


![Zrzut ekranu 2026-04-06 204120.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20204120.png)


Dodatkowo skonfigurowano autoryzację dla konkretnego regionu Artifact Registry:

```bash
gcloud auth configure-docker europe-central2-docker.pkg.dev
```

![Zrzut ekranu 2026-04-06 205716.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20205716.png)

4. Zbuduj i wypchnij Docker obraz (Możesz dodać tag w stylu gcr.io/<YOUR_PROJECT_ID>/my-mlapp:v1); 

Zbudowano obraz Docker na podstawie pliku Dockerfile:

```bash
docker build -t iris-api .
```
![Zrzut ekranu 2026-04-06 204218.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20204218.png)

W kolejnym kroku utworozno repozytorium w Artifact Registry, które będzie przechowywać obrazy Docker:

```bash
gcloud artifacts repositories create iris-repository --repository-format=docker --location=europe-central2
```

![Zrzut ekranu 2026-04-06 205252.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20205252.png)

Następnie nadano obrazowi odpowiedni tag, który wskazuje lokalizację repozytorium:

```bash
docker tag iris-api europe-central2-docker.pkg.dev/ntpdlab05/iris-repository/iris-api:v1
```
![Zrzut ekranu 2026-04-06 205457.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20205457.png)

Na końcu obraz został przesłany do Artifact Registry:

```bash
docker push europe-central2-docker.pkg.dev/ntpdlab05/iris-repository/iris-api:v1
```
![Zrzut ekranu 2026-04-06 205851.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20205851.png)



### Zadanie 3A: Wdrożenie aplikacji na Google Cloud Run  
1. Utwórz usługę w Google Cloud Run, korzystając z obrazu z rejestru; Skonfiguruj zmienne środowiskowe (jeśli są potrzebne) oraz skalowanie; 

Wdrożono usługę na Google Cloud Run wykorzystując opublikowany obraz. Usługa jest publicznie dostępna:

```bash
gcloud run deploy iris-api --image europe-central2-docker.pkg.dev/ntpdlab05/iris-repository/iris-api:v1 --platform managed --region europe-central2 --allow-unauthenticated
```
![Zrzut ekranu 2026-04-06 211123.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20211123.png)

Po wdrożeniu usługi przeprowadzono test działania endpointu `/health` w celu sprawdzenia, czy usługa jest dostępna i działa poprawnie:

```bash
curl --ssl-no-revoke https://iris-api-233339644288.europe-central2.run.app/health
```
![Zrzut ekranu 2026-04-06 211331.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20211331.png)


2. Przetestuj działanie usługi i wywołanie endpointu `/predict`; 

Zweryfikowano poprawność działania logiki aplikacji poprzez wywołanie endpointu `/predict` z przykładowymi danymi wejściowymi:

```bash
curl --ssl-no-revoke -X POST "https://iris-api-233339644288.europe-central2.run.app/predict" -H "Content-Type: application/json" -d "{\"sepal_length\":5.1,\"sepal_width\":3.5,\"petal_length\":1.4,\"petal_width\":0.2}"
```
![Zrzut ekranu 2026-04-06 211433.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20211433.png)

### Zadanie 4: Porównanie zalet i wad wdrożeń serverless vs własny serwer  

Przygotuj krótką analizę zalet i wad wdrożeń serverless (np. Google Cloud Run, Render) w 
porównaniu do wdrożeń na własnym serwerze;

#### Serverless:
**Zalety:**
* szybkie wdrożenie aplikacji (proces sprowadza się do kilku komend)
* brak konieczności zarządzania infrastrukturą serwerową
* automatyczne skalowanie w zależności od obciążenia
* wbudowana obsługa HTTPS
* płatność tylko za rzeczywiste wykorzystanie zasobów

**Wady:**
* brak kontroli nad środowiskiem uruchomieniowym
* ograniczenia czasowe na wykonanie funkcji (np. limit czasu wykonania)
* zależność od dostawcy chmury
* prywatność danych i bezpieczeństwo (dane przechowywane na serwerach dostawcy)

#### Własny serwer:
**Zalety:**
* pełna kontrola nad środowiskiem uruchomieniowym
* brak ograniczeń czasowych na wykonanie aplikacji
* możliwość wyboru dowolnej technologii i konfiguracji serwera
* większa prywatność danych (dane przechowywane na własnym serwerze)

**Wady:**
* konieczność zarządzania i utrzymania infrastruktury serwerowej
* brak automatycznego skalowania (konieczność ręcznej konfiguracji skalowania)
* dłuższy czas wdrożenia aplikacji
* stałe koszty związane z utrzymaniem serwera, niezależnie od obciążenia

### Zadanie 5: Konfiguracja środowiska i obsługa zmiennych konfiguracyjnych w Google Cloud Run / Render

1. Rozszerz istniejącą aplikację o obsługę zmiennej środowiskowej (np. klucz API do zewnętrznego 
serwisu, nazwa bazy danych albo dowolna inna dana konfiguracyjna); 

Dodano obsługę zmiennych środowiskowych w aplikacji, które mogą byc konfigurowane podczas wdrożenia. Utworzono endpoint `/config`, który zwraca aktualne wartości zmiennych środowiskowych: 

```python
import os

@app.get("/config")
def config():
    return {
        "app_mode": os.getenv("APP_MODE", "default"),
        "model_version": os.getenv("MODEL_VERSION", "v1"),
    }
```

Zbudowano nową wersję obrazu Docker, która zawiera obsługę zmiennych środowiskowych:

```bash
docker build -t iris-api .
```

![Zrzut ekranu 2026-04-06 212033.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20212033.png)

Następnie nadano nowy tag wskazujący repozytorium w Artifact Registry:

```bash
docker tag iris-api europe-central2-docker.pkg.dev/ntpdlab05/iris-repository/iris-api:v2
```
![Zrzut ekranu 2026-04-06 212044.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20212044.png)

Opublikowano obraz w rejestrze Artifact Registry:

```bash
docker push europe-central2-docker.pkg.dev/ntpdlab05/iris-repository/iris-api:v2
```
![Zrzut ekranu 2026-04-06 212059.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20212059.png)

2. Zdefiniuj zmienną w konfiguracji usługi Cloud Run tak, aby nie była ona “zaszyta” w kodzie 
(Render -> w ustawieniach Web Service -> Environment); 

Wdrożono nową wersję usługi na Google Cloud, tym razem przekazując zmienne środowiskowe `APP_MODE` oraz `MODEL_VERSION` podczas wdrożenia:

```bash
gcloud run deploy iris-api --image europe-central2-docker.pkg.dev/ntpdlab05/iris-repository/iris-api:v2 --region europe-central2 --set-env-vars APP_MODE=production,MODEL_VERSION=v2 --allow-unauthenticated
```
![Zrzut ekranu 2026-04-06 212203.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20212203.png)

Sprawdzono, czy aplikacja poprawnie realizuje predykcje po wprowadzeniu zmian:
```bash
curl --ssl-no-revoke -X POST "https://iris-api-233339644288.europe-central2.run.app/predict" -H "Content-Type: application/json" -d "{\"sepal_length\":5.1,\"sepal_width\":3.5,\"petal_length\":1.4,\"petal_width\":0.2}"
```

![Zrzut ekranu 2026-04-06 212239.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20212239.png)

3. Zademonstruj, że aplikacja poprawnie korzysta z tej zmiennej środowiskowej podczas działania na Cloud Run; 

Wywołano endpoint `/config`, aby zweryfikować, że aplikacja poprawnie odczytuje i zwraca wartości zmiennych środowiskowych:

```bash
curl --ssl-no-revoke https://iris-api-233339644288.europe-central2.run.app/config
```
![Zrzut ekranu 2026-04-06 212213.png](Zrzuty%20ekranu/Zrzut%20ekranu%202026-04-06%20212213.png)

## 3. Wnioski

* Zrealizowano pełny proces wdrożenia aplikacji API w modelu serverless z wykorzystaniem Google Cloud Run oraz Artifact Registry.
* Zastosowanie podejścia serverless upraszcza proces wdrożenia aplikacji, eliminując konieczność zarządzania infrastrukturą serwerową. Dzięki temu możliwe jest szybkie i efektywne wdrożenie aplikacji.
* Wykorzystanie zmiennych środowiskowych pozwala oddzielić konfigurację od kodu aplikacji, co zwiększa elastyczność i ułatwia zarządzanie różnymi środowiskami. 
* Podejścia chmurowę są bardziej wygodne i efektywne dla prostych aplikacji API oraz projektów wymagających szybkiego wdrożenia. Z kolei własny serwer zapewnia większą kontrolę nad środowiskiem jednak wymaga większego nakładu pracy i zarządzania infrastrukturą. 