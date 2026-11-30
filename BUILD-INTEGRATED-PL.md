# GT6 — wspólny kandydat native G29 + renderer R4

Gałąź: feature/native-g27-rsx-integrated. Baza portu ff3d77241, pinned ps3recomp 4e8f3ca87. Zawiera 0091–0108 renderer i 0109 native USB/FFB/LDD; zwykłe SDL2, wspólny polling fizycznych urządzeń maks. 125 Hz kiedy aktywny G27, monotoniczny QPC i 2/8 ms USB (zmieniony/identyczny raport). To pierwszy wspólny kandydat; pełny Windows build i fizyczny test oczekują.

## Kompilacja na Windows

W PowerShell:
```powershell
git clone --recursive --branch feature/native-g27-rsx-integrated https://github.com/Xorinaes/Project-Grand-Tourer-Advanced.git GT6-integrated
cd GT6-integrated
python tools/apply_integrated_patches.py
python -m pip install -r ps3recomp/requirements.txt
```

Przenieś z własnego działającego drzewa kompilacji tej samej wersji GT6 BCES01893 1.22 katalogi game, recompiled, prx_src oraz opcjonalne spu_jobs, spu_policy, spu_audio i out. Jeżeli nie masz wygenerowanych źródeł, wykonaj sekcje 2–4 BUILD.md (własny EMAIN.ELF i firmware libsre.prx, lift PPU/SPU). Rozpakuj oficjalny SDL2 VC devel 2.32.10 do third_party/SDL2 (include/ i lib/x64/SDL2.lib). Visual Studio 2022 z C++ i clang-cl, CMake, Ninja.

```powershell
.\build_release.bat
.\build_launcher.bat
```

W CMakeCache.txt sprawdź GT6_NATIVE_G27_COMPLETE_HLE:BOOL=ON. Wynik build-release/GT6Recomp.exe wraz z oryginalną SDL2.dll z SDL2 VC devel; skopiuj oba do kopii działającego katalogu gry z zachowaniem jego pozostałych plików, zrób backup dotychczasowego EXE i SDL2.dll. Usuń z katalogu testowego proxy SDL2 i SDL2_orig.dll jeśli zostały po modzie. Upewnij się, że SDL2.dll jest standardowym plikiem z pakietu devel.

GitHub Actions wykonuje testy źródeł bez danych gry. Pełny build potrzebuje własnych plików EMAIN/libsre i wygenerowanych modułów, dlatego wykonuje go lokalny komputer zgodnie z BUILD.md. Używaj identycznego zestawu wygenerowanych modułów w porównaniu.

## Jeden zbiorczy test

1. Ta sama trasa, auto, liczba rywali, kamera kokpitu, ustawienia grafiki i dźwięku. Zachowaj 60–90 s pomiaru bazowego starego działającego portu bez proxy, jeśli nie masz już porównywalnego wyniku.
2. Podłącz G29 w trybie PS3, przed startem zwolnij wszystkie pedały, sprawdź G HUB i zakres 900°. W cmd w katalogu kopii gry:

```bat
set GT6_NATIVE_G27=1
set GT6_NATIVE_G27_TRACE=1
set GT6_NATIVE_G27_GAIN=30
set GT6_NATIVE_G27_TORQUE=
GT6Recomp.exe > integrated-off.log 2>&1
```

3. Przed jazdą sprawdź skręt, gaz, hamulec, sprzęgło, H-shifter i reverse, łopatki, przyciski, wykrycie natywnego G27. Log powinien zawierać virtual G27 LV2 active, physical G29 attached, MUTED i wartości wejść. Przejedź 60–90 s, odnotuj stutter/audio/obraz lusterka/tekstury asfaltu. Zapisz PresentMon CSV (proces GT6Recomp.exe), jeśli dostępny.
4. Tylko jeśli wejścia działają i motor jest wyłączony, zakończ proces i uruchom drugi raz z jawnie potwierdzonym FFB:

```bat
set GT6_NATIVE_G27=1
set GT6_NATIVE_G27_TRACE=1
set GT6_NATIVE_G27_GAIN=10
set GT6_NATIVE_G27_TORQUE=EXPERIMENTAL
GT6Recomp.exe > integrated-ffb.log 2>&1
```

Sprawdź małą siłę, kierunek, opór, powrót, pełny zakres oraz neutralizację przy wyjściu i odłączeniu. W razie nieprawidłowej siły natychmiast wyjdź z gry i odłącz zasilanie kierownicy. Po potwierdzeniu można użyć 30%. Zapisz log i jeden krótki przejazd takim samym samochodem i trasą. Nie trzeba testować każdego patcha osobno.

Porównaj medianę frametime, p95/p99, widoczne przycięcia i trzaski, obraz asfaltu i lusterka. Log [gpu-aa] direct potwierdza optymalizację 1:1. W razie regresji wyłącz tylko podejrzany mechanizm: LD_ANISO_MAX=1, LD_GPU_AA_DIRECT=0 lub GT6_NATIVE_G27=0 (kontrola wejścia). Nie zmieniaj kilku naraz.

## Status
16 testów rdzenia i model cadence offline; testy renderera R4 dostępne w Actions. Brak potwierdzenia FPS, fizycznego FFB lub pełnego Windows builda tego połączonego EXE. Motor domyślnie OFF.
