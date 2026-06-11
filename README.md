# Verstappi.pl — System monitorowania ruchu drogowego w czasie rzeczywistym

> Projekt zespołowy — rozpoznawanie i zliczanie pojazdów z kamer drogowych przy użyciu modelu YOLOv8, z agregacją danych w MongoDB i prezentacją wyników w aplikacji webowej zabezpieczonej Keycloakiem. Całość wdrożona na klastrze Kubernetes.

---

## Spis treści

1. [Opis systemu](#1-opis-systemu)
2. [Architektura](#2-architektura)
3. [Komponenty](#3-komponenty)
   - [Detektor](#31-detektor)
   - [Backend (API)](#32-backend-api)
   - [Frontend](#33-frontend)
   - [Baza danych (MongoDB)](#34-baza-danych-mongodb)
   - [Keycloak (autoryzacja)](#35-keycloak-autoryzacja)
   - [NGINX Ingress & cert-manager](#36-nginx-ingress--cert-manager)
4. [Model YOLOv8 — opis i warianty](#4-model-yolov8--opis-i-warianty)
5. [Modele danych (MongoDB)](#5-modele-danych-mongodb)
6. [API — dokumentacja endpointów](#6-api--dokumentacja-endpointów)
   - [HLS Player (hls.js)](#61-frontend--hls-player-hlsjs)
   - [Wykresy (Recharts)](#62-frontend--wykresy-recharts)
7. [Wdrożenie na Kubernetes](#7-wdrożenie-na-kubernetes)
8. [Przewodnik dewelopera](#8-przewodnik-dewelopera)
9. [Zmienne środowiskowe](#9-zmienne-środowiskowe)
10. [Stos technologiczny](#10-stos-technologiczny)

---

## 1. Opis systemu

Verstappi.pl to zaawansowany system analizy ruchu drogowego pracujący w czasie rzeczywistym, przeznaczony do monitorowania natężenia ruchu pojazdów na drogach za pomocą współczesnych algorytmów sztucznej inteligencji. System automatycznie przetwarza transmisję wideo ze źródła HLS (HTTP Live Streaming), co pozwala na elastyczną integrację z różnymi typami kamer i systemów nadzoru.

Architektura opiera się na trzech głównych etapach:

1. **Akwizycja danych**: Kamera drogowa transmituje strumień wideo za pośrednictwem protokołu HLS. Dedykowany moduł Detektora pobiera klatki z tego strumienia przy zachowaniu minimalnych opóźnień.

2. **Przetwarzanie**: Co każdą klatkę wideo model **YOLOv8m** (zaawansowana sieć neuronowa do detekcji obiektów) identyfikuje pojazdy (samochody, motocykle, autobusy, ciężarówki) i śledzi ich ruchy pomiędzy kolejnymi klatkami. System wykrywa moment, kiedy pojazd przekracza wirtualną linię rozdzielającą dwa kierunki ruchu, co umożliwia zliczanie przepływu pojazdów w każdym kierunku.

3. **Agregacja i prezentacja**: Zliczone dane są automatycznie zagregowane co 10 minut i zapisywane do bazy danych MongoDB poprzez bezpieczne REST API. Zalogowani użytkownicy mogą przeglądać interaktywne wykresy i statystyki z intuicyjnym podziałem czasowym: lata → miesiące → dni → interwały 10-minutowe, co umożliwia analizę trendów na wielu poziomach szczegółowości.

---

## 2. Architektura

```
Kamera HLS ──► Detektor (YOLOv8m + VLC/FFmpeg)
                        │ POST /api/traffic  (X-Detector-Token)
                        ▼
               Backend Flask API ──► MongoDB 7.0
                        │
               NGINX Ingress (verstappi.pl)
                /api  ──► Backend :5000
                /     ──► Frontend :3000
                /keycloak ──► Keycloak :8080
                        │
               Frontend (Next.js 16)
                 - Keycloak JWT auth
                 - HLS player (hls.js)
                 - Wykresy (Recharts)
```

Wszystkie komponenty działają jako pody w klastrze **Kubernetes** na serwerze VPS OVH, co zapewnia wysoką dostępność, elastyczną skalowność i automatyczne zarządzanie zasobami. Certyfikaty TLS są wystawiane automatycznie przez **cert-manager** (Let's Encrypt), co eliminuje konieczność ręcznego odnawiana certyfikatów i gwarantuje bezpieczne połączenie HTTPS dla wszystkich klientów.

Dane Keycloaka i bazy MongoDB są utrwalane na wolumenach PersistentVolume, co oznacza że mogą być bezpiecznie przechowywane nawet jeśli pody zostają wznowione lub przeniesione na inne węzły klastra. Taka architektura gwarantuje:

- **Niezawodność**: Utrata pojedynczego węzła nie powoduje utraty danych
- **Odporność**: System automatycznie restartuje poddziałające komponenty
- **Skalowalność**: Łatwo można dodać więcej mocy obliczeniowej bez przerw w usłudze
- **Automatyzacja**: Kubernetes zarządza deploymentem, aktualizacjami i rozdzielaniem obciążenia

---

## 3. Komponenty

### 3.1 Detektor

**Lokalizacja:** `backend/detector/`

Detektor to autonomiczny proces Pythona odpowiedzialny za całą logikę przetwarzania obrazu wideo. Jest to serce systemu — komponenta która łączy pobieranie danych wideo z analitycznymi możliwościami sztucznej inteligencji. Detektor działa w trybie ciągłym, przetwarzając każdą klatkę wideo i generując statystyki przepływu ruchu.

Kluczowe funkcjonalności Detektora:

- **Pobieranie klatek**: Ze strumienia HLS (dwa tryby: `--reader vlc` lub `--reader ffmpeg`) — obsługuje automatyczne reconnecty przy utracie połączenia
- **Detekcja i śledzenie**: Uruchomienie modelu `yolov8m.pt` w trybie śledzenia (`model.track(...)`) — każdy pojazd otrzymuje unikalny identyfikator (track_id) dla śledzenia jego ruchu
- **Zliczanie pojazdów**: Automatyczne liczenie pojazdów przekraczających wirtualną linię poprzeczną (zdefiniowaną punktami `lane_a` i `lane_b`)
- **Agregacja danych**: Zbieranie statystyk przez 10 minut i wysyłanie zagregowanych wyników do backendu przez HTTP POST z bezpiecznym nagłówkiem autoryzacji
- **Logowanie i monitowanie**: Prowadzenie szczegółowych logów operacyjnych pozwalających na diagnozę problemów w przypadku awarii

**Czytniki strumienia:**

Detektor obsługuje dwie różne metody pobierania klatek z strumienia HLS, które mają różne charakterystyki wydajności i niezawodności:

| Czytnik | Klasa                | Opis                                                                                                                      |
| ------- | -------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| VLC     | `VLCStreamReader`    | Pobiera klatki snapchotami przez `libvlc`; odporny na przerwy w strumieniu; utrzymuje deque ostatnich N poprawnych klatek. Lepszy dla niezawodnych kamer, niższe opóźnienie przy mniejszym zużyciu CPU |
| FFmpeg  | `FFmpegStreamReader` | Pipe `stdout` z procesu `ffmpeg`; niższe opóźnienie; wymaga obecności `ffmpeg` w `$PATH`. Lepszy dla zaawansowanego przetwarzania wideo, wspiera wielu kodeków |

Wybór czytnika zależy od specyfiki wdrożenia — VLC jest bardziej stabilny dla prostych scenariuszy, FFmpeg oferuje lepsze opcje konfiguracji dla zaawansowanych użytkowników.

**Logika zliczania pojazdów:**

System zliczania pojazdów opiera się na koncepcji wirtualnej linii pośrodku drogi. Linia ta wyznacza granicę między dwoma kierunkami ruchu, a każdy pojazd przekraczający tę linię jest rejestrowany i liczony:

```
lane_mid_y = (lane_a.y + lane_b.y) // 2

Pojazd wjeżdżający (In):  poprzednia pozycja y < lane_mid_y < aktualna y
Pojazd wyjeżdżający (Out): poprzednia pozycja y > lane_mid_y > aktualna y
```

Każdy track_id jest rejestrowany tylko raz, aby uniknąć wielokrotnego liczenia tego samego pojazdu. To jest kluczowe — bez tego mechanizmu jeden pojazd mógłby być liczony wielokrotnie w każdej klatce. Zliczanie odbywa się wyłącznie dla `mid_x > max_x` (500 px), co eliminuje pojazdy bardzo daleko od kamery i szumy z odległych obiektów, które mogą być niedokładnie wykrywane. Dzięki temu statystyki są bardziej miarodajne i skupiają się na pojazdach rzeczywiście wpływających na przepływność pasa drogowego.

```python
results = model.track(frame, persist=True, classes=[2,3,5,7], conf=0.3, verbose=False)
```

```python
mid_x, mid_y = (x1+x2)//2, (y1+y2)//2

if track_id in last_position and cls in allowed and mid_x > max_x:
  last_x, last_y = last_position[track_id]

if mid_y > lane_mid_y > last_y:
  if track_id not in vehicles[vehicleIds_key]:
    vehicles[vehicleIn_key] += 1
    vehicles[vehicleIds_key].add(track_id)

    elif mid_y < lane_mid_y < last_y:
      if track_id not in vehicles[vehicleIds_key]:
        vehicles[vehicleOut_key] += 1
        vehicles[vehicleIds_key].add(track_id)

        last_position[track_id] = (mid_x, mid_y)
```

**Klasy COCO używane przez detektor:**

| ID klasy COCO | Typ pojazdu           |
| ------------- | --------------------- |
| 2             | car (samochód)        |
| 3             | motorcycle (motocykl) |
| 5             | bus (autobus)         |
| 7             | truck (ciężarówka)    |

**Zależności Pythona (`detector/requirements.txt`):**

```
ultralytics==8.3.228
numpy==2.2.6
opencv-python-headless==4.10.0.84
python-vlc==3.0.21203
lap>=0.5.12
mongoengine==0.29.1
```

---

### 3.2 Backend (API)

**Lokalizacja:** `backend/app/`  
**Framework:** Flask + MongoEngine  
**Port:** `5000`  
**Obraz Docker:** `underwoodsteam/prod-backend:latest`

Backend jest aplikacją Flask udostępniającą REST API do zapisu i odczytu danych o ruchu drogowym. Pełni rolę centralnego hub'u integracyjnego między Detektorem a bazą danych, a także między Frontend'em a magazynem danych.

Autoryzacja dostępu do endpointu zapisu (wysłanego przez Detektor) odbywa się przez nagłówek `X-Detector-Token` (shared secret), co zapewnia że tylko zatwierdzony Detektor może przesyłać dane. Endpointy odczytu (dostępne dla aplikacji webowej) chronione są przez JWT Keycloaka weryfikowany po stronie Frontend'u, co umożliwia zniwelowanie ryzyka przecieków danych.

Każda operacja backend'u (zarówno zapis jak i odczyt) jest logowana do kolekcji MongoDB z unikalnym identyfikatorem transakcji (`uuid7`), co umożliwia pełną audytorię i diagnozę problemów. Backend automatycznie agreguje dane co 24 godziny, tworząc dzienne podsumowania aby optymalizować zapytania dla analiz długoterminowych.

---

### 3.3 Frontend

**Lokalizacja:** `frontend/`  
**Framework:** Next.js 16 + React 19 + TypeScript  
**Port:** `3000`  
**Obraz Docker:** `underwoodsteam/prod-frontend:latest`

Aplikacja webowa to nowoczesna, responsywna aplikacja Single Page Application (SPA) umożliwiająca użytkownikom intuicyjny dostęp do danych z systemu. Interfejs został zaprojektowany z myślą o łatwości użytkowania zarówno na komputerach stacjonarnych jak i urządzeniach mobilnych.

Dostępne widoki oferują wielopoziomową hierarchię nawigacji:

| Ścieżka                          | Widok        | Opis                                             |
| -------------------------------- | ------------ | ------------------------------------------------ |
| `/`                              | `Main`       | Strona główna — przekierowanie do `/logged-user` gdy zalogowany, lub do logowania gdy niezalogowany |
| `/logged-user`                   | `LoggedUser` | Główny pulpit nawigacyjny z listą dostępnych lat i podglądem na żywo strumienia kamerowego |
| `/analysis/[year]`               | `Year`       | Analiza roczna — interaktywny wykres przepływu z możliwością szybkiego przejścia do dowolnego miesiąca |
| `/analysis/[year]/[month]`       | `Month`      | Analiza miesięczna — wykres z kafelkami reprezentującymi każdy dzień |
| `/analysis/[year]/[month]/[day]` | `Day`        | Analiza dzienna — szczegółowe wykresy z rozdzielczością 10-minutowych interwałów |
| `/help`                          | `Help`       | Strona pomocy i dokumentacji dla użytkowników końcowych |

Frontend komunikuje się z backendem poprzez bezpieczne HTTPS żądania, zawsze dołączając token JWT z Keycloaka. Aplikacja automatycznie odświeża token przed jego wygaśnięciem, co eliminuje niespodziewane wylogowania użytkownika.

**Kluczowe biblioteki:**

Frontend wykorzystuje popularne i dobrze utrzymywane biblioteki open-source:

| Biblioteka    | Wersja | Zastosowanie                                             |
| ------------- | ------ | -------------------------------------------------------- |
| `next`        | 16.1.1 | Framework SSR/CSR umożliwiający szybkie ładowanie stron i SEO |
| `react`       | 19.2.3 | Biblioteka UI React — fundacja aplikacji |
| `keycloak-js` | 26.2.1 | Integracja z systemem autoryzacji Keycloak (OIDC) |
| `hls.js`      | 1.6.15 | Odtwarzacz HLS — fallback dla browsers bez natywnego wsparcia dla HLS |
| `recharts`    | 3.6.0  | Biblioteka wykresów liniowych i słupkowych — responsywna, łatwa w konfiguracji |
| `axios`       | 1.13.2 | HTTP client — wysyłanie żądań do backendu z automatycznym obsługiwaniem błędów |

**Autoryzacja Keycloak:**

System autoryzacji opiera się na bezpiecznym protokole OIDC (OpenID Connect):

```typescript
// frontend/src/app/keycloak.ts
export const keycloak = new Keycloak({
  url: "https://verstappi.pl:31514/keycloak",
  realm: "RealtimeTraffic",
  clientId: "VerstappiClient",
});
```

Przed każdym wywołaniem API token JWT jest automatycznie odświeżany za pomocą `keycloak.updateToken(30)`, co oznacza że token będzie odświeżony jeśli jego okres ważności wynosi poniżej 30 sekund. Token jest następnie przesyłany w nagłówku `Authorization: Bearer <token>` w każdym żądaniu HTTP, pozwalając backendowi na weryfikację tożsamości użytkownika i jego uprawnień. Ten mechanizm zapewnia bezpieczeństwo — jeśli token zostanie skompromitowany, jego okres ważności jest ograniczony, a używykownik nie musi zmieniać hasła.

---

### 3.4 Baza danych (MongoDB)

**Wersja:** MongoDB 7.0  
**Typ wdrożenia:** Kubernetes `StatefulSet` (1 replika)  
**Port:** `27017`  
**Utrwalanie danych:** `PersistentVolumeClaim`

MongoDB jest sercem systemu przechowywania danych, odpowiedzialnym za magazynowanie wszystkich statystyk ruchu drogowego. Został wdrożony jako `StatefulSet` na Kubernetesie, co zapewnia że dane pozostają konsystentne nawet jeśli pod zostanie wznowiony lub przeniesiony na inny węzeł klastra.

MongoDB przechowuje trzy główne kolekcje:

- **`traffic`** — surowe odczyty co 10 minut z Detektora. Każdy dokument zawiera zliczenia pojazdów dla każdej z 4 kategorii w każdym kierunku
- **`daily_traffic`** — zagregowane dane dobowe (generowane automatycznie o 00:00 każdego dnia). Zawierają podsumowania dla całego dnia, co przyspiesza zapytania dla analiz długoterminowych
- **`logs`** — logi aplikacyjne z backendu (service, level, message, transactionId). Służą diagnostyce i monitorowaniu systemu, umożliwiając szybkie identyfikowanie problemów

Połączenie do bazy danych jest konfigurowane przez zmienne środowiskowe `DB_HOST`, `DB_USER`, `DB_PASSWORD` które są wstrzykiwane przez Kubernetes Secret. Dzięki temu dane dostępowe nie są przechowywane w kodzie aplikacji.

---

### 3.5 Keycloak (autoryzacja)

**Wersja:** `quay.io/keycloak/keycloak:26.4.6`  
**Port:** `8080`  
**Tryb uruchomienia:** `start-dev`  
**Realm:** `RealtimeTraffic`  
**Client:** `VerstappiClient`

Keycloak pełni rolę centralnego systemu zarządzania tożsamością (Identity Provider — IdP) dla całej aplikacji. Implementuje protokół OIDC/OAuth2, co oznacza że jest kompatybilny z zaawansowanymi mechanizmami autoryzacji i może być łatwo zintegrowany z przyszłymi aplikacjami klienckich.

Dane konfiguracyjne Keycloaka (użytkownicy, role, ustawienia realm'u) są utrwalane na wolumenie PVC (`/opt/keycloak/data`), co zapewnia że konfiguracja przetrwa ewentualny restart podu. Keycloak jest wystawiony za NGINX Ingress pod ścieżką `/keycloak`, co umożliwia dostęp do serwera zarządzania Keycloakiem z portu 80/443 zamiast portu 8080 wewnętrznego. To upraszcza konfigurację dla administratorów i użytkowników.

---

### 3.6 NGINX Ingress & cert-manager

**Plik:** `certmanager/ingress.yml`

NGINX Ingress Controller pełni rolę reverse proxy'a kierującego cały ruch przychodzący na domenę `verstappi.pl` do odpowiednich serwisów wewnątrz klastra. Umożliwia to wystawienie całej aplikacji publicznej za jedna domenę z jednym certyfikatem TLS, zamiast otwierania wielu portów na firewall'u.

| Ścieżka          | Serwis             | Port | Opis |
| ---------------- | ------------------ | ---- | ---- |
| `/api/(.*)`      | `backend-service`  | 5000 | Żądania API dla detektora i frontendu |
| `/keycloak/(.*)` | `keycloak-service` | 8080 | Serwer Keycloaka do zarządzania użytkownikami |
| `/(.*)`          | `frontend-service` | 3000 | Domyślna ruta — aplikacja webowa |

Certyfikat TLS dla domeny `verstappi.pl` jest automatycznie wystawiany i odnawiany przez **cert-manager** z użyciem ClusterIssuer `letsencrypt-prod`. To oznacza że system automatycznie obsługuje cały proces uzyskiwania certyfikatu, konfiguracji HTTPS i odnowienia go na 30 dni przed wygaśnięciem — administrator nie musi nic robić ręcznie.

---

## 4. Model YOLOv8 — opis i warianty

### Czym jest YOLO?

**YOLO** (You Only Look Once) to rodzina modeli do detekcji obiektów w czasie rzeczywistym, opracowana przez badaczy z UC Berkeley. Nazwa pochodzi od głównej ideacji architektury — model patrzy na obraz tylko raz (passes), w przeciwieństwie do podejść wieloetapowych.

W odróżnieniu od tradycyjnych podejść dwuetapowych (np. R-CNN, które najpierw proponują potencjalne regiony zawierające obiekty, a następnie klasyfikują każdy region), YOLO wykonuje detekcję w jednym przejściu przez sieć neuronową. Obraz jest dzielony na siatkę (grid), a dla każdej komórki siatki model przewiduje:
- Współrzędne bounding boxów dla obiektów
- Klasy obiektów (np. "samochód", "motocykl", "osoba")
- Pewność że obiekt istnieje w tej komórce

To podejście zapewnia bardzo wysoką szybkość działania — modele YOLO mogą przetwarzać 30-60 klatek na sekundę na typowym GPU, przy zachowaniu dobrej dokładności.

**YOLOv8** (Ultralytics, 2023) to ósma generacja architektury YOLO, wprowadzająca znaczące ulepszenia względem poprzednich wersji:

- nową głowicę detekcyjną **anchor-free** (bez predefiniowanych kotwic) — upraszcza to model i zmniejsza liczbę hiperparametrów
- modularne bloki **C2f** (Cross Stage Partial with 2 bottlenecks) — lepsze ekstrakcja cech
- ujednolicone API dla detekcji, segmentacji, klasyfikacji i śledzenia obiektów — możliwość wykonywania różnych zadań z tym samym kodem
- wbudowany tracker **BoT-SORT** / **ByteTrack** (`model.track()`) — automatyczne śledzenie obiektów między klatkami

### Warianty YOLOv8

Ultralytics oferuje pięć rozmiarów modelu o rosnącej złożoności, pozwalając deweloperom na wybór optymalnego balancsu między dokładnością a szybkością dla ich konkretnego przypadku użycia:

| Wariant    | Plik         | Parametry | GFLOPs | mAP50-95 (COCO) | Prędkość (A100, ms) | Zastosowanie |
| ---------- | ------------ | --------- | ------ | --------------- | ------------------- | ------------ |
| **Nano**   | `yolov8n.pt` | ~3.2 M    | ~8.7   | 37.3            | ~0.99               | Edge devices, mikrokontrolery, Raspberry Pi |
| **Small**  | `yolov8s.pt` | ~11.2 M   | ~28.6  | 44.9            | ~1.20               | Urządzenia mobilne, embedded Linux |
| **Medium** | `yolov8m.pt` | ~25.9 M   | ~78.9  | 50.2            | ~1.83               | **Uniwersalny** — balans szybkość/dokładność |
| **Large**  | `yolov8l.pt` | ~43.7 M   | ~165.2 | 52.9            | ~2.39               | Wysokie wymagania dokładności, mocny GPU |
| **XLarge** | `yolov8x.pt` | ~68.2 M   | ~257.8 | 53.9            | ~3.53               | Batch processing, off-line analysis |

> Wartości mAP i prędkości podane dla obrazów 640×640 na GPU NVIDIA A100. Wyniki mogą się różnić w zależności od sprzętu, kodeków wideo i innych czynników.

### Szczegółowe porównanie

**YOLOv8n (Nano)**

Nano to najmniejszy i najszybszy wariant YOLOv8, dedykowany do urządzeń brzegowych (edge devices) gdzie zasoby są ograniczone. Jest idealny dla Raspberry Pi, mikrokontrolerów, smartfonów, czy IoT urządzeń. Oferuje dokładność wystarczającą do wielu aplikacji, ale może mieć trudności z małymi obiektami lub złymi warunkami oświetleniowymi. Zaleta: wymaga <100 MB pamięci. Wada: najniższa dokładność.

**YOLOv8s (Small)**

Dobry kompromis dla urządzeń mobilnych i embedded Linux systemów. Oferuje znaczną poprawę dokładności względem wariantu `n` (o ~8 punktów mAP) przy umiarkowanym wzroście zużycia zasobów (~330 MB). Nadaje się do prostych scenariuszy nadzoru wideo w czasie rzeczywistym na CPU lub słabszych GPU. Czasami używany w mobilnych aplikacjach.

**YOLOv8m (Medium) ← używany w tym projekcie**

Medium to uniwersalny wariant, wybrany do projektu Verstappi.pl jako optymalny balans między szybkością i dokładnością na GPU. Z mAP50-95 = 50.2 dobrze wykrywa pojazdy różnych rozmiarów (od małych motocykli do dużych ciężarówek) i radzi sobie z nakładaniem się obiektów (gdy pojazdy czściowo się zasłaniają). Wymaga GPU z minimum ~4 GB VRAM do płynnego śledzenia 25 FPS. Parametr `conf=0.3` (próg pewności detekcji) był ustawiony empirycznie — niższe wartości oznaczają że model zgłasza też słabsze detekcje, co zwiększa recall ale może zwiększyć liczbę fałszywych alarmów.

**YOLOv8l (Large)**

Wysoka dokładność (mAP50-95 = 52.9) przy trudnych scenariuszach jak tłum pojazdów, mgła, noc, czy zaśnieżone drogi. Znacznie wyższe wymagania obliczeniowe — potrzebne GPU z minimum ~8 GB VRAM. Zalecany gdy dokładność jest ważniejsza niż szybkość i dostępny jest mocny hardware. Czasy inferencji ~2.4 ms — dla 25 FPS stream'u może to być zupełnie akceptowalne jeśli backend ma wystarczające GPU.

**YOLOv8x (XLarge)**

Największy i najdokładniejszy wariant — zbliżony do state-of-the-art na benchmarkach COCO (mAP50-95 = 53.9). Przeznaczony do systemów off-line, batch processing, czy naukowczych badań. Czas inferencji ~3.5 ms na A100 — dla real-time 25 FPS stream'u mógłby być nieopłacalny bez dodatkowego sprzętu. Wymaga 10+ GB VRAM. Nie zalecany do streamingu real-time bez klasteryzacji GPU lub zmniejszenia rozdzielczości wejściowej.

### Dlaczego YOLOv8m dla tego projektu?

Projekt przetwarza strumień HLS z kamery drogowej (docelowo ~25 FPS, czyli 25 klatek na sekundę). Model musi spełnić kilka wymagań:

1. **Śledzić pojazdy między klatkami (persist tracking)** — każdy pojazd musi być identyfikowany konsystentnie aby możliwe było zrozumienie kierunku ruchu (wjazd vs wyjazd)
2. **Klasyfikować 4 klasy obiektów (2, 3, 5, 7 z COCO)** — samochody, motocykle, autobusy i ciężarówki
3. **Działać w sposób ciągły bez degradacji pamięci** — system musi działać 24/7 bez wycieku pamięci

Model `yolov8m.pt` spełnia wszystkie te wymagania. Oferuje mAP50-95 = **50.2** — to wystarczająca dokładność dla prawie wszystkich warunków drogowych. Czas inferencji wynosi poniżej 2 ms (na GPU), co zostawia wystarczający budżet czasowy:

```
Budżet czasu na klatkę: 1000 ms / 25 FPS = 40 ms
Inferencja modelu: ~1.8 ms
Preprocessing (dekodowanie wideo): ~5 ms
Postprocessing (śledzenie, zliczanie): ~3 ms
Wysyłanie danych: <1 ms
Razem: ~10 ms — pozostaje ~30 ms bufora
```

To oznacza że model Medium nie będzie wąskim gardłem systemu. Może nawet pracować stabilnie przy 40-50 FPS jeśli kamera by to umożliwiała. W porównaniu do Large'a, Medium używa mniej VRAM (25.9M vs 43.7M parametrów), co jest ważne dla kostooptymalizacji infrastruktury GPU.

---

## 5. Modele danych (MongoDB)

MongoDB przechowuje dane w formie dokumentów JSON-owych zamiast tradycyjnych tabel, co oferuje elastyczność w schemacie. Poniżej opisujemy strukturę trzech głównych kolekcji:

### `Traffic` — surowe dane (co 10 minut)

Najszczegółowsza kolekcja zawierająca originalne odczyty z Detektora. Każdy dokument reprezentuje 10-minutowy interwał:

```python
class Traffic(Document):
    time          = DateTimeField(required=True)  # czas okna 10-minutowego, np. 2026-04-15T14:10:00
    carsIn        = IntField(required=True)       # liczba samochodów wjeżdżających
    carsOut       = IntField(required=True)       # liczba samochodów wyjeżdżających
    motorcyclesIn = IntField(required=True)       # liczba motocykli wjeżdżających
    motorcyclesOut= IntField(required=True)       # liczba motocykli wyjeżdżających
    busesIn       = IntField(required=True)       # liczba autobusów wjeżdżających
    busesOut      = IntField(required=True)       # liczba autobusów wyjeżdżających
    trucksIn      = IntField(required=True)       # liczba ciężarówek wjeżdżających
    trucksOut     = IntField(required=True)       # liczba ciężarówek wyjeżdżających
```

Ta kolekcja zawiera najpełne dane i pozwala na analizę z największą rozdzielczością czasową. Dla jednego roku to ~52560 dokumentów (365 dni × 24 godziny × 6 interwałów 10-minutowych).

### `DailyTraffic` — agregat dobowy

Zoptymalizowana kolekcja zawierająca podsumowania dobowe, znacznie zmniejszająca ilość danych dla analiz długoterminowych:

```python
class TrafficData(EmbeddedDocument):
    carsIn, carsOut, motorcyclesIn, motorcyclesOut,
    busesIn, busesOut, trucksIn, trucksOut  # IntField — sumy z całego dnia

class DailyTraffic(Document):
    day     = DateTimeField(required=True)  # data, np. 2026-04-15T00:00:00
    traffic = EmbeddedDocumentField(TrafficData, required=True)  # zagregowane dane
```

Agregat dobowy tworzony jest automatycznie przez backend o północy (gdy `timeStamp.time() == 00:00:00`), sumując wszystkie rekordy `Traffic` z poprzedniego dnia. Dzięki temu:

- Frontend może szybko pobierać wykresy miesięczne i roczne (zamiast agregować 144 dokumentów co zapytanie)
- Zmniejsza się load na bazę danych dla zapytań historycznych
- Ale zachowujemy wszystkie oryginalne dane do szczegółowych analiz

Dla jednego roku to tylko ~365 dokumentów zamiast ~52560.

### `Logs` — logi aplikacyjne

Kolekcja przechowująca szczegółowe logi operacyjne wszystkich komponentów systemu:

```python
class Logs(Document):
    service       = StringField(required=True)        # nazwa usługi, np "backend", "detector"
    type          = StringField(choices=("INFO","WARNING","ERROR","CRITICAL"))
    time          = DateTimeField(required=True)      # kiedy zdarzenie miało miejsce
    message       = StringField(required=True)        # opis zdarzenia
    transactionId = StringField(required=True)        # unikalny ID transakcji dla korelaacji
```

Logi służą diagnostyce i monitorowaniu systemu. Dzięki unikalnym identyfikatorom transakcji (`uuid7`) możliwe jest śledzenie pełnego życia żądania od Frontend'u → Backend → Baza danych. Administrator może szybko identyfikować źródło problemów, analizując sekwencję logów dla danej transakcji.

Przykład: Jeśli Frontend zgłasza że dane dla marca są niedostępne, admin może wyszukać błędy z marca w logach i znaleźć na przykład że baza danych była offline.

---

## 6. API — dokumentacja endpointów

Bazowy URL: `https://verstappi.pl:31514/api`

### `POST /traffic`

Endpoint do zapisu nowych 10-minutowych odczytów z Detektora. Jest to główny punkt wejścia dla danych pochodzących z systemu detekcji wideo. **Backend:** zapisuje rekordy do kolekcji `traffic` w MongoDB.

**Nagłówki:**

```
X-Detector-Token: <DETECTOR_TOKEN>
Content-Type: application/json
```

Token w nagłówku `X-Detector-Token` musi dokładnie zgadzać się z wartością zmiennej środowiskowej `DETECTOR_TOKEN` skonfigurowaną w Kubernetesie. To zapewnia że tylko zatwierdzony Detektor może wysyłać dane — każdy inny źródło zostanie odrzucone z błędem 401.

**Body:**

```json
{
  "timeStamp": "2026-04-15T14:20:00",
  "carsIn": 12,
  "carsOut": 8,
  "motorcyclesIn": 2,
  "motorcyclesOut": 1,
  "busesIn": 1,
  "busesOut": 0,
  "trucksIn": 3,
  "trucksOut": 4
}
```

Pole `timeStamp` powinno być zaokrąglone do pełnego 10-minutowego interwału (np. 14:10:00, 14:20:00, nie 14:17:43).

**Code Backend (zapis):**

```python
@app.route('/traffic', methods=['POST'])
def post_traffic():
    token = request.headers.get("X-Detector-Token")
    if token != os.getenv("DETECTOR_TOKEN"):
        return jsonify({"error": "Unauthorized"}), 401

    payload = request.get_json()
    traffic = Traffic(
        time=datetime.fromisoformat(payload["timeStamp"]),
        carsIn=int(payload["carsIn"]),
        carsOut=int(payload["carsOut"]),
        # ... pozostałe pola
    )
    traffic.save()  # Zapis do MongoDB
    return jsonify({"status": "ok"}), 201
```

**Odpowiedzi:**

| Kod   | Opis                             |
| ----- | -------------------------------- |
| `201` | Dane zapisane pomyślnie — no content returned  |
| `400` | Brakujące wymagane pola lub zły format JSON   |
| `401` | Nieprawidłowy token — Detektor nie uwierzytelniony |
| `500` | Błąd serwera / błąd połączenia z bazą danych |

> Jeśli `timeStamp` wskazuje na północ (`00:00:00`), backend automatycznie tworzy agregat dobowy dla poprzedniego dnia przez uruchomienie procedury agregacji.

---

### `GET /traffic/{year}/{month}/{day}`

Endpoint do pobrania surowych danych dla konkretnego dnia z rozdzielczością 10 minut. Umożliwia Frontend'owi wyświetlenie szczegółowych wykresów z całego dnia. **Backend:** odczytuje z kolekcji `traffic`.

**URL:**
```
GET /traffic/2026/4/15
```

Pobierze wszystkie 144 interwały 10-minutowe z dnia 15 kwietnia 2026.

**Code Backend (odczyt):**

```python
@app.route('/traffic/<year>/<month>/<day>', methods=['GET'])
def get_traffic_day(year, month, day):
    start_time = datetime(int(year), int(month), int(day))
    end_time = start_time + timedelta(days=1)

    data = Traffic.objects(
        time__gte=start_time,
        time__lt=end_time
    ).order_by('time')  # sortowanie po czasie

    result = {entry.time.isoformat(): {...} for entry in data}
    return jsonify({"data": result}), 200
```

**Odpowiedź:**

```json
{
  "data": {
    "2026-04-15T00:10:00": { "carsIn": 100, "carsOut": 95, "motorcyclesIn": 5, ... },
    "2026-04-15T00:20:00": { "carsIn": 105, "carsOut": 102, "motorcyclesIn": 4, ... },
    ...
    "2026-04-15T23:50:00": { "carsIn": 80, "carsOut": 78, "motorcyclesIn": 2, ... }
  }
}
```

Frontend otrzymuje mapę 144 wpisów — dla każdego 10-minutowego okna dane z wszystkich 4 kategorii pojazdów w obu kierunkach.

---

### `GET /traffic/{year}/{month}`

Endpoint do pobrania danych miesięcznych zagregowanych według dni. Pobiera dane z kolekcji `DailyTraffic`, co jest dużo szybsze niż agregacja z `Traffic`.

**URL:**
```
GET /traffic/2026/4
```

**Przykładowa odpowiedź:**

```json
{
  "data": {
    "01": { "carsIn": 25800, "carsOut": 24900, "motorcyclesIn": 1200, "motorcyclesOut": 1150, ... },
    "02": { "carsIn": 26100, "carsOut": 25200, "motorcyclesIn": 1250, "motorcyclesOut": 1180, ... },
    ...
    "30": { "carsIn": 24500, "carsOut": 23800, "motorcyclesIn": 1100, "motorcyclesOut": 1050, ... }
  }
}
```

Każdy klucz to dzień miesiąca (01-31), a wartość to sumaria dla całego tego dnia. Frontend może następnie wyświetlić wykres słupkowy lub liniowy pokazujący trend dla całego miesiąca.

### `GET /traffic/{year}`

Endpoint do pobrania danych rocznych zagregowanych według miesięcy. Zwraca podsumowania dla każdego miesiąca roku.

**URL:**
```
GET /traffic/2026
```

**Przykładowa odpowiedź:**

```json
{
  "data": {
    "01": { "carsIn": 750000, "carsOut": 720000, "motorcyclesIn": 35000, ... },
    "02": { "carsIn": 700000, "carsOut": 680000, "motorcyclesIn": 32000, ... },
    ...
    "12": { "carsIn": 780000, "carsOut": 750000, "motorcyclesIn": 40000, ... }
  }
}
```

Każdy klucz to miesiąc (01-12), a wartość to sumaryczne dane dla całego miesiąca. Na podstawie tych danych Frontend wyświetla wykres trendów rocznych i wskaźniki KPI (Key Performance Indicators) takie jak średnie dzienne przepływy.

## 6.1 Frontend — HLS Player (hls.js)

**Plik:** [frontend/src/components/HlsPlayer.tsx](frontend/src/components/HlsPlayer.tsx)

Komponent HLS Player umożliwia wyświetlenie na żywo strumienia wideo z kamery drogowej bezpośrednio w przeglądarce. Wykorzystuje bibliotekę `hls.js` która jest polyfill'em dla przeglądarek które nie wspierają natywnie protokołu HLS (np. Chrome, Firefox, Edge). Safari i iOS mają natywne wsparcie dla HLS, więc dla tych systemów używamy tagu `<video>` bezpośrednio.

```typescript
import Hls from "hls.js";

export function HlsPlayer({ src }: { src: string }) {
  const videoRef = useRef<HTMLVideoElement>(null);

  useEffect(() => {
    const video = videoRef.current;
    if (Hls.isSupported()) {
      // Dla przeglądarek bez natywnego wsparcia HLS
      const hls = new Hls();
      hls.loadSource(src);
      hls.attachMedia(video);
      return () => hls.destroy();
    } else if (video?.canPlayType("application/vnd.apple.mpegurl")) {
      // Dla Safari/iOS z natywnym wsparciem
      video.src = src;
    }
  }, [src]);

  return <video ref={videoRef} controls style={{ width: "100%" }} />;
}
```

Komponencie automatycznie:
- Wybiera optymalną metodę wyświetlania na podstawie przeglądarki użytkownika
- Obsługuje restart gdy URL strumienia się zmieni
- Czyści zasoby i unsubscribe z event'ów przy unmount
- Wyświetla kontrolki wideo (play/pause, volume, fullscreen)
    }
  }, [src]);

  return <video ref={videoRef} controls style={{ width: "100%" }} />;
}
```

---

## 6.2 Frontend — Wykresy (Recharts)

**Plik:** [frontend/src/components/testChart.tsx](frontend/src/components/testChart.tsx)

Wykresy wykorzystują bibliotekę Recharts — popularną bibliotekę do tworzenia responsywnych i interaktywnych wykresów w React'cie. Komponenty są pełne zautomatyzowane, tzn. automatycznie skalują się do rozmiaru kontenera i obsługują interaktywne hover'owanie.

```typescript
import { LineChart, Line, XAxis, YAxis, Tooltip, CartesianGrid, Legend, ResponsiveContainer } from "recharts";

export function BasicChart({ data }: { data: any[] }) {
  return (
    <ResponsiveContainer width="100%" height={600}>
      <LineChart data={data}>
        <CartesianGrid strokeDasharray="3 3" />
        <XAxis dataKey="name" />
        <YAxis />
        <Tooltip />
        <Legend />
        <Line dataKey="in" stroke="#ef4444" strokeWidth={2} name="Wjeżdżające" />
        <Line dataKey="out" stroke="#22c55e" strokeWidth={2} name="Wyjeżdżające" />
      </LineChart>
    </ResponsiveContainer>
  );
}
```

Komponencie wyświetla:
- **Czerwoną linię** (`#ef4444`) dla pojazdów wjeżdżających
- **Zieloną linię** (`#22c55e`) dla pojazdów wyjeżdżających
- **Siatka tła** dla lepszego odczytywania wartości
- **Legendę** umożliwiającą włączanie/wyłączanie linii
- **Tooltip** przy najechaniu myszą pokazujący dokładne wartości

Wykresy automatycznie dostosowują się do widoczności okna — na urządzeniach mobilnych zmniejszają się proporcjonalnie.

---

## 7. Wdrożenie na Kubernetes

Kubernetes to zaawansowany system do orkiestracji kontenerów, automatyzujący deployowanie, skalowanie i zarządzanie aplikacjami w klastrze. W tym projekcie Kubernetes obsługuje wszystkie komponenty — Detektor, Backend, Frontend, MongoDB i Keycloak.

### Struktura deploymentów

Każdy komponent ma dedykowany folder z plikami konfiguracyjnymi Kubernetesa:

```
backend/deployments/       deployment.yml  configMap.yml  secret.yml  service.yml
frontend/deployments/      deployment.yml  service.yml
database/deployments/      statefulSet.yml configMap.yml  secret.yml  service.yml
keycloak/deployments/      deployment.yml  service.yml  persistentVolume.yml  persistentVolumeClaim.yml
certmanager/               clusterIssuer.yml  ingress.yml
```

Pliki `.yml`:
- **`deployment.yml`** / **`statefulSet.yml`** — definicja poda(ów) i ich konfiguracji
- **`service.yml`** — ekspozycja poda(ów) jako serwisu wewnątrz klastra
- **`configMap.yml`** — zmienne środowiskowe niesensitive (domeny, adresy itp)
- **`secret.yml`** — wrażliwe dane (hasła, tokeny) zakodowane w base64
- **`persistentVolume.yml`** / **`persistentVolumeClaim.yml`** — utrwalanie danych

### Kolejność wdrożenia od zera

Komponent muszą być wdrażane w określonej kolejności ze względu na zależności:

```bash
# 1. Baza danych (wszystko inne zależy od niej)
kubectl apply -f database/deployments/

# 2. Keycloak (backend musi mieć dostęp do autoryzacji, frontend musi mieć dostęp do logowania)
kubectl apply -f keycloak/deployments/

# 3. Backend (frontend i detektor wysyłają żądania do backendu)
kubectl apply -f backend/deployments/

# 4. Frontend (końcowa aplikacja webowa)
kubectl apply -f frontend/deployments/

# 5. Cert-manager (musi istnieć ClusterIssuer zanim Ingress go referencuje)
kubectl apply -f certmanager/clusterIssuer.yml
kubectl apply -f certmanager/ingress.yml
```

Po wykonaniu powyższych poleceń wszystkie pody powinny być running'iem, a aplikacja powinna być dostępna pod `https://verstappi.pl`.

### Pushing do dev

Podczas dewelopmentu chcemy szybko testować zmiany bez czekania na wdrożenie do produkcji. Poniżej opisujemy worklow dla deploymentu do środowiska dev:

Przed uruchomieniem poniższych poleceń upewnij się, że w `(backend/frontend)/deployments/deployment.yml` używasz obrazu `dev` zamiast `prod`:

```yaml
containers:
- image: underwoodsteam/dev-backend:latest  # ← dev zamiast prod
```

Następnie:

```bash
# Zbuduj i wypchnij obraz do Docker Hub (wymaga zalogowania: docker login)
./run-makefile.sh frontend
./run-makefile.sh backend

# Jeśli zmieniono strukturę deployment.yml lub zmienne środowiskowe:
kubectl apply -f <komponent>/deployments/

# Jeśli zmieniono tylko kod (nie deployment struktura):
# - Kubernetes automatycznie pobierze nowy obraz z Docker Hub (image pull policy: Always dla dev)
# - Aby wymusić natychmiastowy restart podów:
kubectl rollout restart deployment backend-deployment
kubectl rollout restart deployment frontend-deployment

# Sprawdzenie statusu:
kubectl get pods
kubectl logs deployment/backend-deployment -f
```

Workflow dla szybkiego developmentu:
1. Edytuj kod lokalnie
2. Commit + push do repo
3. `./run-makefile.sh <component>` — builds, tags i pushes obraz
4. `kubectl rollout restart deployment <component>-deployment` — restartuje pody
5. Pody pobierają nowy obraz z Docker Hub

To pozwala na deployement zmian do klastra w ciągu ~30 sekund po push'ie.

### Sekrety Kubernetes

Sekrety przechowują wrażliwe dane (hasła, tokeny) w Kubernetesie. Są automatycznie wstrzykiwane do podów jako zmienne środowiskowe.

**`mongo-auth`** (database/deployments/secret.yml):

Dane dostępowe do MongoDB:

```
MONGO_INITDB_ROOT_USERNAME=admin           # użytkownik root bazy
MONGO_INITDB_ROOT_PASSWORD=tajnehaslo123   # hasło (wymyśl silne hasło!)
```

Baza danych inicjalizuje się z tymi poświadczeniami przy pierwszym uruchomieniu. Backend i Detektor używają tych zmiennych do połączenia się z bazą.

**`backend-auth`** (backend/deployments/secret.yml):

Token bezpieczeństwa dla Detektora:

```
DETECTOR_TOKEN=tajnehaslodetectora  # Detektor wysyła to w nagłówku X-Detector-Token
```

Tylko żądania z tym tokenem będą akceptowane przez endpoint POST /traffic. Zmień to na unikalny, trudny do zgadnięcia ciąg znaków w produkcji!

**`backend-app-config`** (configMap):

Konfiguracja niesensitive — domeny, adresy itp. (mogą być w configMap zamiast secret):

```
DB_HOST=mongodb-service              # nazwa serwisu MongoDB w k8s
DB_PORT=27017
BACKEND_URL=https://verstappi.pl/api
FRONTEND_URL=https://verstappi.pl
KEYCLOAK_URL=https://verstappi.pl:31514/keycloak
```

Zarówno Backend jak i Detektor wczytują te zmienne przy starcie poda.

---

## 8. Przewodnik dewelopera

Sekcja ta opisuje jak uruchamiać komponenty lokalnie na maszynie dewelopera bez konieczności wdrażania na Kubernetes.

### Lokalne uruchomienie backendu

Backend wymaga:
- Python 3.8+
- Dostępu do bazy MongoDB (lokalnie lub remote)
- Zmiennych środowiskowych skonfigurowanych

```bash
cd backend/app

# Utwórz wirtualne środowisko (zalecane)
python -m venv venv

# Aktywuj venv (na Windows: venv\Scripts\activate)
source venv/bin/activate

# Zainstaluj zależności
pip install -r requirements.txt

# Ustaw zmienne środowiskowe
export DB_HOST=localhost              # lub IP serwera MongoDB
export DB_USER=root                   # użytkownik MongoDB
export DB_PASSWORD=password           # hasło
export DETECTOR_TOKEN=tajnehaslodetectora

# Uruchom backend
flask --app app run --port 5000

# Backend powinien teraz być dostępny na http://localhost:5000
# Spróbuj: curl -X POST http://localhost:5000/traffic ...
```

### Lokalne uruchomienie detektora

Detektor wymaga GPU (NVIDIA z CUDA) aby pracować płynnie. Na CPU będzie bardzo wolny (~0.1 FPS).

```bash
cd backend/detector/app

# Zainstaluj zależności
pip install -r requirements.txt

# Opracja 1: Z czytnikiem VLC (domyślny)
python main.py --reader vlc

# Operacja 2: Z czytnikiem FFmpeg (wymaga zainstalowanego ffmpeg)
python main.py --reader ffmpeg

# Operacja 3: Własny URL strumienia HLS
python main.py --reader ffmpeg --url https://kamera.example.com/stream.m3u8
```

> Model `yolov8m.pt` (~52 MB) musi znajdować się w katalogu roboczym lub zostanie automatycznie pobrany przez bibliotekę `ultralytics` przy pierwszym uruchomieniu (zajmie to ~1 minutę).

**Troubleshooting:**

- **`No GPU found`** — Upewnij się że masz zainstalowany NVIDIA Driver i CUDA toolkit. Na CPU Detektor będzie pracował <1 FPS.
- **`FFmpeg not found`** — Zainstaluj ffmpeg: `apt-get install ffmpeg` (Linux) lub pobierz z ffmpeg.org (Windows)
- **`Connection refused`** — Upewnij się że Backend słucha na `http://localhost:5000` lub zmień URL w Detektorem.

### Lokalne uruchomienie frontendu

Frontend jest aplikacją Next.js, wymaga Node.js 16+.

```bash
cd frontend

# Zainstaluj zależności
npm install

# Uruchom dev serwer (z hot reload'em)
npm run dev

# Frontend powinien być dostępny na http://localhost:3000
# Będzie się automatycznie aktualizować przy każdej zmianie kodu
```

**Pliki konfiguracyjne:**

- **`.env.local`** — zmienne środowiskowe lokalne (nie commituj do repo!)
  ```
  NEXT_PUBLIC_API_URL=http://localhost:5000/api
  NEXT_PUBLIC_KEYCLOAK_URL=http://localhost:8080
  ```

- **`next.config.ts`** — konfiguracja Next.js (rewrites, redirects, itp.)
- **`tsconfig.json`** — konfiguracja TypeScript compiler'a

**Debugging:**

- Otwórz DevTools (F12) aby zobaczyć logi konsolowe i network'owe
- Sprawdzaj zakładkę Network aby widzieć żądania do backendu
- Next.js dev serwer wyświetla błędy kompilacji bezpośrednio w przeglądarce

### Budowanie obrazów Docker

Każdy komponent ma dedykowany `Dockerfile` opisujący jak zbudować obraz kontenera:

```bash
# Backend
docker build -t underwoodsteam/dev-backend:latest backend/
docker push underwoodsteam/dev-backend:latest

# Frontend
docker build -t underwoodsteam/dev-frontend:latest frontend/
docker push underwoodsteam/dev-frontend:latest

# Detektor
docker build -t underwoodsteam/dev-detector:latest backend/detector/
docker push underwoodsteam/dev-detector:latest
```

**Uwagi:**

- Zmień `dev` na `prod` dla obrazów produkcyjnych
- `docker push` wymaga zalogowania w Docker Hub: `docker login`
- Każdy `docker build` pobiera świeżą kopię kodu z repo (jeśli używasz GitHub Actions)
- Tag `:latest` oznacza najnowszą wersję — zmień na konkretny numer wersji dla produkcji

---

## 9. Zmienne środowiskowe

Poniżej pełna lista zmiennych środowiskowych używanych w systemie:

| Zmienna          | Serwis            | Opis                                            | Przykład |
| ---------------- | ----------------- | ----------------------------------------------- | -------- |
| `DB_HOST`        | backend, detector | Hostname serwera MongoDB (nazwa serwisu k8s lub IP)          | `mongodb-service` lub `10.0.0.15` |
| `DB_PORT`        | backend, detector | Port MongoDB (domyślnie 27017)                  | `27017` |
| `DB_USER`        | backend, detector | Użytkownik MongoDB (ustawiony przy inicjalizacji)           | `admin` |
| `DB_PASSWORD`    | backend, detector | Hasło MongoDB (ustawione przy inicjalizacji)               | `tajnehaslo123` |
| `DETECTOR_TOKEN` | backend           | Shared secret dla weryfikacji żądań z Detektora. Detektor wysyła to w nagłówku `X-Detector-Token` | `zmienDlaBezpieczenstwa` |
| `FLASK_ENV`      | backend           | Środowisko Flask'a (`development` lub `production`)         | `production` |
| `LOG_LEVEL`      | backend, detector | Poziom logowania (`DEBUG`, `INFO`, `WARNING`, `ERROR`)     | `INFO` |

**Dla Frontend'u** (zmienne wczytywane podczas build'owania, prefiksen `NEXT_PUBLIC_`):

| Zmienna          | Opis                                            | Przykład |
| ---------------- | ----------------------------------------------- | -------- |
| `NEXT_PUBLIC_API_URL`        | URL backendu API          | `https://verstappi.pl/api` |
| `NEXT_PUBLIC_KEYCLOAK_URL`   | URL serwera Keycloaka | `https://verstappi.pl:31514/keycloak` |

---

## 10. Tech stack

Poniżej kompletna lista technologii użytych w projekcie Verstappi.pl, z krótkim uzasadnieniem wyboru każdej:

| Warstwa           | Technologia                  | Wersja              | Uzasadnienie |
| ----------------- | ---------------------------- | ------------------- | ------------ |
| **Detekcja obiektów** | Ultralytics YOLOv8           | 8.3.228             | State-of-the-art w real-time detection, doskonały dla monitoringu drogowego, gotowy do użycia tracker |
| **Odczyt strumienia** | python-vlc / FFmpeg          | 3.0.21203 / system  | VLC — niezawodny, libvlc dobrze wspierany. FFmpeg — elastyczne, wiele kodeków |
| **Backend API**       | Flask + MongoEngine          | —                   | Flask — lightweight'owy, łatwy do nauki. MongoEngine — wygodna ORM dla MongoDB |
| **Baza danych**       | MongoDB                      | 7.0                 | NoSQL — elastyczny schemat, doskonały dla time-series data, natywnie wspiera TTL indexy |
| **Frontend**          | Next.js + React + TypeScript | 16.1.1 / 19.2.3 / 5 | Next.js — SSR/SSG, routing, API routes. React — popularna, dojrzała. TypeScript — bezpieczność typów |
| **Wykresy**           | Recharts                     | 3.6.0               | React-native, responsywne, interaktywne, zbudowane na D3 |
| **HLS Player**        | hls.js                       | 1.6.15              | Polyfill dla HLS, wspiera wszystkie przeglądarki |
| **Autoryzacja**       | Keycloak                     | 26.4.6              | Open-source IdP, OIDC/OAuth2, skalowalne, dojrzałe |
| **Konteneryzacja**    | Docker                       | —                   | Standard branży, reproducible deployments |
| **Orkiestracja**      | Kubernetes                   | —                   | Produkcyjny standard, auto-scaling, self-healing |
| **Ingress**           | NGINX Ingress Controller     | —                   | Reverse proxy, routing URL, load balancing |
| **TLS/HTTPS**         | cert-manager + Let's Encrypt | —                   | Automatyczne certyfikaty, bezpłatne, odnawianie co 90 dni |
| **Hosting**           | OVH VPS                      | —                   | Niezawodny host, dedykowany IP, wsparcie |

**Dlaczego takie wybory?**

- **YOLOv8**: Najlepsza wydajność dla real-time detection na GPU, aktywnie rozwijana
- **MongoDB**: Time-series data (pomiary co 10 minut) naturalnie pasuje do bazy dokumentów
- **Next.js + React**: Szybki development, bogatość bibliotek, duża społeczność
- **Kubernetes**: Produkcyjne wdrażanie, elastyczność, odporność na awarie
- **Keycloak**: Centralne zarządzanie dostępem, gotowy do przyszłych rozszerzeń (LDAP, SAML)
