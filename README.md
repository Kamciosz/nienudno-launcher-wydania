# NieNudno Launcher: wydania

To repozytorium zawiera tylko instalatory NieNudno Launchera dla Windows. Kod launchera jest w osobnym, prywatnym repozytorium.

Każde wydanie ma trzy pliki:

- `NieNudno-Launcher-<wersja>-instalator.exe`: instalator launchera razem z modem NieNudno Code;
- `<instalator>.exe.minisig`: podpis instalatora kluczem wydań w formacie minisign;
- `latest.json`: numer wersji i nazwa instalatora.

Launcher raz po starcie sprawdza `latest.json` z najnowszego wydania. Instalator przyjmuje tylko wtedy, gdy podpis zgadza się z kluczem wbudowanym w launcher, a wersja zapisana w podpisie jest tą samą wersją, którą podaje `latest.json`. Plik bez ważnego podpisu launcher od razu usuwa.

Klucz publiczny wydań:

```
RWRuBaCNmywaQnsq5oon42I7vJnbigokEnq2ERw60WddKdu1v7znCmd2
```

Ręcznie podpis sprawdza się programem [minisign](https://jedisct1.github.io/minisign/):

```
minisign -Vm NieNudno-Launcher-<wersja>-instalator.exe -P RWRuBaCNmywaQnsq5oon42I7vJnbigokEnq2ERw60WddKdu1v7znCmd2
```

Instalator nie ma jeszcze podpisu Authenticode, więc Windows przy ręcznej instalacji może pokazać ostrzeżenie SmartScreen. Wtedy kliknij „Więcej informacji”, a potem „Uruchom mimo to”.
