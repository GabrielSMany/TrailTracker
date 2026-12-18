# TrailTracker 

Prototyp aplikacji na Androida dla miłośników górskich szlaków.
Pełny interfejs (9 ekranów), architektura MVVM i kompletna baza Room. 

trailtracker – plan VM

Każdy ekran ma swój ViewModel, który:
  1. pobierze potrzebne dane z bazy (przez repozytoria),
  2. przygotuje z nich jeden gotowy "stan ekranu" – wszystko, co ekran ma pokazać,
  3. obsłuży akcje użytkownika (kliknięcia) i zapisze zmiany w bazie.
ViewModel przeżywa obrót telefonu, więc dane na ekranie nie znikają.


Tabele z modelu danych
  trails      – szlaki
  milestones  – kamienie milowe na szlakach
  hikes       – wędrówki (aktywna i zakończone)
  memories    – wspomnienia: zdjęcia, filmy, nagrania
  badges      – odznaki
  settings    – ustawienia użytkownika


PLAN – JEDEN VIEWMODEL NA EKRAN

1. DiscoverViewModel – ekran "Odkrywaj"
   Dane:    trails: TrailRepository
   Stan:    uiState: StateFlow<DiscorveryUiState> -> DiscorverUiState(featurued: TrailWithCount, trails: List<TrailWithCount>, nearbyCount: int, placeName: String, temperature: int, filters: Set<TrailFilter>, usingGps: bool)
   Akcje:   toggleFilter(filter: TrailFilter), selectTrail(trailId: Long)

2. TrailMapViewModel – ekran "Mapa"
   Dane:    wybrany szlak (settings), jego milestones, aktywna wędrówka (hikes)
   Stan:    szlak, kamienie, następny kamień, ile kamieni zdobyto
   Akcje:   rozpocznij wędrówkę
   Uwaga:   na razie bez mapy i GPS – w miejscu mapy plansza

3. MilestonesViewModel – ekran "Kamienie milowe"
   Dane:    jeden szlak i jego milestones, aktywna wędrówka
   Stan:    lista kamieni: zdobyte / następny / pozostałe, statystyki szlaku
   Akcje:   rozpocznij wędrówkę
   Wejście: id szlaku przekazane z poprzedniego ekranu

4. ActiveHikeViewModel – ekran "Aktywna wędrówka"
   Dane:    aktywna wędrówka (hikes), jej szlak, jego milestones
   Stan:    procent postępu, przewyższenie, liczba zdobytych kamieni, następny kamień
   Akcje:   start, pauza / wznów, zakończ wędrówkę

5. MilestoneDetailViewModel – ekran "Szczegóły kamienia"
   Dane:    jeden kamień (milestones), wspomnienia z tego miejsca (memories),
            odznaki (badges), aktywna wędrówka
   Stan:    dane kamienia, wspomnienia, odznaki, czy można go oznaczyć jako zdobyty
   Akcje:   oznacz kamień jako zdobyty, odtwórz przewodnika audio
   Wejście: id kamienia

6. CameraViewModel – ekran "Aparat"
   Dane:    settings (jakość wideo), przypięty kamień, aktywna wędrówka,
            ostatnie zdjęcie/film (memories)
   Stan:    nazwa miejsca, miniatura ostatniego wspomnienia
   Akcje:   zrób zdjęcie / nagraj film -> zapisz plik i wiersz w memories
   Wejście: tryb (zdjęcie/wideo) i opcjonalnie id kamienia

7. AudioJournalViewModel – ekran "Dziennik audio"
   Dane:    nagrania (memories typu AUDIO), przypięty kamień, aktywna wędrówka
   Stan:    stan dyktafonu (czeka / nagrywa / pauza), czas nagrania, flagi,
            lista nagrań, wybrany filtr
   Akcje:   start, pauza, flaga "ważny moment", stop -> zapis w memories,
            usuń nagranie, zmień filtr

8. MemoriesViewModel – ekran "Wspomnienia"
   Dane:    wszystkie memories
   Stan:    siatka wspomnień, wybrane wspomnienie, filtr (wszystkie/wideo/zdjęcia/audio)
   Akcje:   wybierz, zmień tytuł, usuń, zmień filtr

9. ProfileViewModel – ekran "Profil"
   Dane:    settings, hikes, milestones, memories, badges
   Stan:    imię, poziom i punkty, kilometry, szczyty, kamienie,
            liczba zdjęć/filmów/nagrań, odznaki, zajęte miejsce
   Akcje:   zmień imię, zmień motyw, przełącz wideo HD, resetuj postępy


Zasady 
  - Ekran nie zna bazy – zna tylko swój ViewModel.
  - ViewModel nie zna wyglądu ekranu – tylko przygotowuje dane.
  - Do bazy ViewModel sięga przez repozytoria, nigdy bezpośrednio.
  - Każdy ViewModel dostaje tylko te repozytoria, których potrzebuje.
  - Dane z bazy płyną jako strumień: zmiana w tabeli sama odświeża ekran.

Kolejnosc 
  1. Repozytoria nad tabelami (Trail, Hike, Memory, Settings, Badge).
  2. ViewModele najprostszych ekranów: Odkrywaj, Wspomnienia, Profil.
  3. Wędrówka: Mapa, Kamienie, Aktywna wędrówka, Szczegóły kamienia.
  4. Multimedia: Aparat i Dziennik audio.
  5. Później: GPS i mapa – nowe dane dla ViewModeli Mapy, Wędrówki i Aparatu.


## ViewModele w kodzie – StateFlow, akcje i krótki opis

Każdy ViewModel udostępnia jeden stan ekranu `uiState: StateFlow<...UiState>`, zbudowany przez `combine(...)` strumieni z repozytoriów i `stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), ...)`.

#### 1. `DiscoverViewModel` – ekran „Odkrywaj”
Lista szlaków w okolicy z filtrami i wyróżnionym „szlakiem tygodnia”; nazwa miejscowości z GPS (Geocoder).
- **Dane (źródła):** `TrailRepository.trailsWithCount()`, `LocationRepository` (GPS / symulacja), `SettingsRepository`
- **Stan:** `uiState: StateFlow<DiscoverUiState>`
  - `featured: TrailWithCount?` – szlak tygodnia
  - `trails: List<TrailWithCount>` – przefiltrowane szlaki, posortowane wg odległości
  - `nearbyCount: Int` – liczba szlaków w promieniu 30 km
  - `placeName: String`, `temperature: Int` – miejscowość i typowa temperatura w danym miesiącu
  - `filters: Set<TrailFilter>` – aktywne filtry (Blisko, Łatwe, Widoki, Wodospady)
  - `usingGps: Boolean`
- **Akcje:**
  - `toggleFilter(filter: TrailFilter)` – włącza/wyłącza filtr
  - `selectTrail(trailId: Long)` – zapisuje wybrany szlak w `settings`

#### 2. `TrailMapViewModel` – ekran „Mapa”
Mapa wybranego szlaku z kamieniami i pozycją użytkownika.
- **Dane (źródła):** `settings` (wybrany szlak), `trails`, `milestones`, aktywna wędrówka (`hikes`), lokalizacja
- **Stan:** `uiState: StateFlow<TrailMapUiState>`
  - `trail: TrailEntity?`, `milestones: List<MilestoneEntity>`, `hike: HikeEntity?`, `settings: SettingsEntity`, `myLocation: GeoPoint?`
  - wyliczane: `hikeOnThisTrail`, `nextMilestone`, `unlockedCount`, `distanceToNextKm`
- **Akcje:**
  - `toggleSatellite()` – przełącza widok mapy satelitarnej
  - `startHike(trailId: Long)` – rozpoczyna wędrówkę

#### 3. `MilestonesViewModel` – ekran „Kamienie milowe”
Lista kamieni jednego szlaku: zdobyte / następny / pozostałe.
- **Wejście:** `trailId` (z nawigacji)
- **Dane (źródła):** `trails`, `milestones`, aktywna wędrówka (`hikes`)
- **Stan:** `uiState: StateFlow<MilestonesUiState>`
  - `trail: TrailEntity?`, `milestones: List<MilestoneEntity>`, `activeHike: HikeEntity?`
  - wyliczane: `unlocked`, `nextId`, `hikeOnThisTrail`
- **Akcje:**
  - `startHike()` – rozpoczyna wędrówkę na tym szlaku

#### 4. `ActiveHikeViewModel` – ekran „Aktywna wędrówka”
Postęp trwającej wędrówki (śledzonej przez `HikeTracker`).
- **Dane (źródła):** aktywna wędrówka (`hikes`), `settings`, jej szlak i kamienie
- **Stan:** `uiState: StateFlow<ActiveHikeUiState>`
  - `loading: Boolean`, `hike: HikeEntity?`, `trail: TrailEntity?`, `milestones: List<MilestoneEntity>`, `settings: SettingsEntity`
  - wyliczane: `progress` (0–1), `next` (następny kamień), `paceKmh` (tempo)
  - `events` – zdarzenia z `HikeTracker` (np. zdobycie kamienia)
- **Akcje:**
  - `startHike()` – start wędrówki
  - `togglePause()` – pauza / wznów
  - `finish()` – zakończenie wędrówki
  - `setSimSpeed(speed: Int)` – prędkość symulacji marszu

#### 5. `MilestoneDetailViewModel` – ekran „Szczegóły kamienia”
Opis kamienia, wspomnienia z tego miejsca, odznaki i przewodnik audio.
- **Wejście:** `milestoneId` (z nawigacji)
- **Dane (źródła):** `milestones`, `trails`, `memories` (dla kamienia), `badges`, lokalizacja
- **Stan:** `uiState: StateFlow<MilestoneDetailUiState>`
  - `milestone: MilestoneEntity?`, `trail: TrailEntity?`, `totalOnTrail: Int`
  - `memories: List<MemoryEntity>`, `badges: List<BadgeEntity>`, `distanceM: Double?`
  - wyliczane: `canUnlock` – czy użytkownik jest wystarczająco blisko, by zdobyć kamień
- **Akcje:**
  - `unlock()` – ręcznie oznacza kamień jako zdobyty
  - `guideUri(name)`, `imageId(name)`, `memoryImage(m)` – pomocnicze: przewodnik audio i obrazy

#### 6. `CameraViewModel` – ekran „Aparat”
Zdjęcia, panoramy i filmy przypisywane do miejsca na szlaku.
- **Wejście:** `mode` (`photo` / `video`), opcjonalnie `milestoneId`
- **Dane (źródła):** `settings` (jakość wideo), lokalizacja, aktywna wędrówka, kamienie (przypięty lub najbliższy w promieniu 300 m), ostatnie wspomnienie wizualne (`memories`)
- **Stan:** `uiState: StateFlow<CameraUiState>`
  - `settings: SettingsEntity`
  - `capture: CaptureContext` – nazwa miejsca, pozycja, kamień, wędrówka, km
  - `lastThumbnail: MemoryEntity?` – miniatura ostatniego zdjęcia/filmu
- **Akcje:**
  - `newFile(type: MemoryType)` – tworzy plik na nowe nagranie/zdjęcie
  - `save(type, file, durationMs, panorama)` – zapisuje wiersz w `memories` i przelicza odznaki

#### 7. `AudioJournalViewModel` – ekran „Dziennik audio”
Dyktafon z flagami „ważny moment” i lista nagrań.
- **Wejście:** opcjonalnie `milestoneId`
- **Dane (źródła):** `memories` typu `AUDIO`, kontekst miejsca (jak w aparacie)
- **Stan:** `uiState: StateFlow<AudioJournalUiState>`
  - `recorder: RecorderState` – stan dyktafonu (`IDLE` / `RECORDING` / `PAUSED`), czas `elapsedMs`, liczba `flags`
  - `capture: CaptureContext` – gdzie powstaje nagranie
  - `filter: AudioFilter` – Wszystkie / Przy kamieniach / Po drodze
  - `recordings: List<MemoryEntity>`
- **Akcje:**
  - `startRecording()`, `togglePause()`, `addFlag()`
  - `stopRecording()` – kończy nagranie i zapisuje je w `memories`
  - `delete(memory)` – usuwa nagranie
  - `setFilter(f: AudioFilter)` – zmienia filtr listy

#### 8. `MemoriesViewModel` – ekran „Wspomnienia”
Galeria wszystkich wspomnień z podglądem wybranego.
- **Wejście:** opcjonalnie `memoryId`
- **Dane (źródła):** wszystkie `memories`
- **Stan:** `uiState: StateFlow<MemoriesUiState>`
  - `items: List<MemoryEntity>` – siatka wspomnień po filtrze
  - `selected: MemoryEntity?` – wybrane wspomnienie
  - `filter: MemoryFilter` – Wszystkie / Wideo / Zdjęcia / Audio
- **Akcje:**
  - `select(m)` – wybiera wspomnienie
  - `rename(m, title)` – zmienia tytuł
  - `delete(m)` – usuwa
  - `setFilter(f: MemoryFilter)` – zmienia filtr

#### 9. `ProfileViewModel` – ekran „Profil”
Statystyki użytkownika, poziom, odznaki i ustawienia.
- **Dane (źródła):** `settings`, `hikes`, `milestones`, `memories`, `badges`, zajęte miejsce na dysku
- **Stan:** `uiState: StateFlow<ProfileUiState>`
  - `settings: SettingsEntity`, `totalKm: Double`, `summits: Int`, `milestones: Int`
  - `photos: Int`, `videos: Int`, `audios: Int`, `badges: List<BadgeEntity>`
  - `usedBytes: Long`, `totalBytes: Long`
  - wyliczane: `points`, `level`, `levelProgress`, `pointsToNext`, `earnedBadges` (10 pkt/km, 25/kamień, 50/szczyt, 5/wspomnienie; poziom co 500 pkt)
- **Akcje:**
  - `update(transform)` – zmiana ustawień (np. imię, wideo HD)
  - `cycleTheme()` – przełącza motyw
  - `resetProgress()` – resetuje postępy

