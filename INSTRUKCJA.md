# Calvados 1.1.0 — instrukcja obsługi

Calvados to symulacja kolumny gitarowej z gałką Sustain. Kolumny są zsyntezowane (filtry), nie są kopią konkretnych paczek.

## Instalacja

1. Rozpakuj `release/Calvados_1.1.0_MPC.zip` i skopiuj folder `Ml Dean - VST - Calvados` do `VST2 Plugins` na dysku MPC.
2. MPC OS 3.10.1 lub nowszy. W Preferences → Enhancements włącz **Enable Enhancements** i **External Plugin Support**.
3. Zrestartuj MPC.
4. Dodaj Calvados w slocie **Insert**, z grupy **External Plugins**.

Przed testowaniem zapisz projekt.

## Droga sygnału

```
Gitara → przester (np. Cider) → Calvados: Sustain → kolumna → mikrofon i odległość → Low/High Cut → Level
```

## Kontrolki

| Kontrolka | Zakres | Domyślnie | Co robi |
| --- | --- | --- | --- |
| Cab | 1x8 / 1x12 / GB / V30 | GB | Wybór kolumny |
| Mic Edge | 0 do 10 | 7 | 0 to środek głośnika (jaśniej), 10 to brzeg (ciemniej) |
| Distance | 0 do 10 | 3 | 0 to mikrofon przy siatce (więcej dołu) |
| Sustain | 0 do 10 | 3 | Podbija cichnącą nutę; 0 wyłącza |
| Low Cut | 20 do 200 Hz | 130 Hz | Obcina dół |
| High Cut | 3000 do 12000 Hz | 12000 Hz | Obcina górę |
| Level | -18 do +18 dB | 0 dB | Głośność wyjściowa |
| Blend | 0 do 100% | 100% | Miks z czystym sygnałem: 0 to nieprzetworzone wejście, 100 to sama kolumna. Level i Sustain nie zmieniają czystego toru |

**Q-Linki:** Cab, Mic Edge, Sustain. Z Shift: Low Cut, High Cut, Level.

Osobnego bypassu we wtyczce nie ma, użyj bypassu insertu na MPC.

## Kolumny

- **1x8:** mała, zamknięta, ze środkiem.
- **1x12:** otwarta, mniej dołu.
- **GB:** 4x12, cieplejsza.
- **V30:** 4x12, ostrzejszy górny środek.

## Programy

| Program | Cab | Mic Edge | Distance | Low Cut | High Cut | Sustain |
| --- | --- | --- | --- | --- | --- | --- |
| Greenback | GB | 7 | 3 | 130 Hz | 12000 Hz | 3 |
| 1x8 Combo | 1x8 | 9 | 1,5 | 150 Hz | 11000 Hz | 3 |
| 1x12 Open | 1x12 | 9 | 1 | 170 Hz | 7000 Hz | 3 |
| 4x12 V30 | V30 | 7 | 3 | 130 Hz | 9000 Hz | 3 |

## Gdy coś nie gra

- **Za ostro albo syczy:** przesuń Mic Edge w stronę 10 albo zmniejsz High Cut.
- **Buczy:** zwiększ Low Cut albo Distance.
- **Słychać szum między dźwiękami lub „pompowanie”:** zmniejsz Sustain albo zwiększ bramkę w przesterze.
- **Sustain prawie nie działa albo działa za mocno:** zależy od poziomu sygnału na wejściu. Ustaw głośność przed wtyczką lub popraw gałką Sustain.
