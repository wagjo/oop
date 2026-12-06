# Akvárium

Na dnešnom cvičení sa zoznámime s dedičnosťou pomocou akvária so živočíchmi

Zadanie úlohy:

- Akvárium s rôznymi živočíchmi
- Grafické prostredie
- Každý typ živočícha má svoju vlastnú triedu
- Pomocou dedenia namodelujeme hierarchiu živočíchov

Hierarchia:

```
Zivocich (abstraktná)
├── Ryba
│   ├── ZlataRybka     → pláva všade, rýchlosť 2.5
│   └── Neonka         → pláva všade, rýchlosť 3.5
├── Bezstavovec
│   ├── Slimak         → len pri dne, rýchlosť 0.8
│   └── Kreveta        → len pri dne, rýchlosť 1.8
├── Korytnacka         → len pri dne, rýchlosť 1.2
└── KonikMorsky        → pláva všade, rýchlosť 1.5 (preferuje vertikálny pohyb)
```

!!! example "Úloha 1: Projekt akvárium"

    Naklonujte si repozitár [git@github.com:wagjo/akvarium.git](https://www.github.com/wagjo/akvarium). Program spustite pomocou triedy Main. Oboznámte sa s programom a zdrojovým kódom

!!! example "Úloha 2: Nové živočíchy"

    Doimplementujte nasledovné živočíchy (obrázky sú v adresári resources):

    - Korytnacka - potomok triedy Zivocich
    - Kreveta - potomok triedy Bezstavovce
    - Neonka - potomok triedy Ryba
