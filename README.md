# zzc — frontend gcc

**Wersja 0.2.0** (numeracja: `Z-Sharp/docs/VERSIONING.md`). Obsługuje cechy i kompilację warunkową `#[when(...)]` (edycja 0.2) przez zmienne `ZS_FEATURES`, `ZS_FLAGS`, `ZS_PROFILE`, `ZS_EDITION` — zob. `Z-Sharp/docs/FEATURES.md`. Dyrektywy `z#:link-*` ze skryptu `.build` nie są w 0.2 przekazywane do gcc.

`zzc [opcje gcc] prog.zsharp [-o wyjście]` — Z# → IR → C → **gcc**. Pełny język: klasy, domknięcia, wyjątki, `import` modułów.

```
zzc prog.zsharp -o prog            # -O2 domyślnie
zzc -O3 -flto -g prog.zsharp
zzc -c prog.zsharp -o prog.o       # tylko obiekt;  -S → asembler
zzc run prog.zsharp -- argumenty   # zbuduj i uruchom
zzc --dry-run --print-cmd ...  # pokaż wywołanie gcc
zzc --gcc aarch64-linux-gnu-gcc prog.zsharp   # kompilator skrośny (niezweryfikowane)
```

Obiekt runtime (`zs_rt.c`) jest kompilowany **raz na zestaw flag kompilacji** i trzymany w `~/.cache/zzc` (`ZZC_CACHE`); `--no-cache` to wyłącza.
Flagi `-O* -f* -m* -g* -D* -std*` wpływają na klucz cache, pozostałe (`-l`, `-L`, `-Wl,`) idą tylko do linkowania.
To sterownik gcc (nie wtyczka `cc1`). Jeden plik wejściowy na wywołanie; pozostałe moduły przez `import`.
Kody wyjścia: 0 ok · 1 błąd (składnia, moduły, gcc) · 2 użycie. Testy: `zsi tests/run.zsharp` (dawne `tests/run.sh` przepisane na Z#).

Od 0.2.0: `extern "c" { func ...; }` (libc i inne biblioteki; `extern "m";` → `-lm`), `using`, `await`, zagnieżdżone `func`. `extern` działa tylko w zzc (backend C), nie w zsc/LLVM.

**Od 0.3.0 — runtime wlinkowany w binarkę.** Źródła runtime (`zs_rt.c`, `zs_native.h`) są częścią binarki `zzc`; Z-Sharp w systemie ani `ZS_HOME` nie są potrzebne.
Kolejność wyboru runtime (każdy kandydat jest walidowany): `ZS_HOME` (jawne nadpisanie; niepoprawny jest ignorowany z ostrzeżeniem, a nie kończy budowy błędem) → `share/z-sharp` obok binarki → kopia wkompilowana w binarkę (zapis do `~/.cache/z-sharp`, a gdy niedostępny — do `$TMPDIR`) → drzewo `Workspace`.
Naprawia błąd `zzc: nie znaleziono Z-Sharp/runtime/native/zs_rt.c — ustaw ZS_HOME` (m.in. przy ustawionym, ale błędnym `ZS_HOME`).

Nowe opcje: `--doctor` (skąd runtime, który gcc, cache, stan `ZS_HOME`), `--keep-c` (zostaw `<wyjście>.zzc.c`), `--clean-cache` (usuń obiekty runtime z cache).
