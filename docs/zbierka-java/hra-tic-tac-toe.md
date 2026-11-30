# Hra Piškvorky

Na dnešnom cvičení si naprogramujeme hru Piškvorky (Tic-tac-toe). Vyskúšame si prácu z dvojrozmerným poľom.


![Piškvorky](../assets/tictac.webp){width=200}

Zadanie úlohy:

- Hra Piškvorky v príkazovom riadku
- Hráč, X, proti počítaču, O
- Každý ťah hráč zadá pozíciu (riadok, stĺpec)
- Výhra, prehra a remíza

Návrh riešenia:

- Vytvoríme 3 triedy
- Trieda `Stav` bude spravovať stav hry: hraciu plochu
- Trieda `TextoveUI` bude mať na starosť užívateľské rozhranie: výpis na obrazovku a načítavanie z klávesnice
- Trieda `Hra` bude mať hlavnú logiku hry a vstupný bod programu


!!! example "Úloha 1: Nový projekt"

    V IntelliJ IDEA si vytvoríme nový Java projekt s názvom `Piskvorky`. Pri vytváraní vypneme možnosť vytvorenia *Sample code*, ukážkového kódu.


## Trieda `Stav`

Začneme vytvorením triedy `Stav`. Bude mať jeden atribút, ktorý bude reprezentovať hrací plán: dosku. Okrem toho budeme mať aj pomocnô konštantu 
na reprezentovanie prázdneho políčka.

!!! example "Úloha 2: Trieda Stav"

    Vytvorte triedu `sk.spse.tictac.Stav` s nasledovným kódom:

    ```java
    package sk.spse.tictac;

    public class Stav {

        private char[][] doska;          // 3x3 doska
        private static final char PRAZDNA = ' ';

        public Stav() {
            doska = new char[3][3];
            inicializujDosku();
        }

        // Naplní celú dosku prázdnymi políčkami.
        public void inicializujDosku() {
            for (int riadok = 0; riadok < 3; riadok++) {
                for (int stlpec = 0; stlpec < 3; stlpec++) {
                    doska[riadok][stlpec] = PRAZDNA;
                }
            }
        }
    }    
    ```

!!! example "Úloha 3: Metódy do triedy `Stav`"

    Do triedy `Stav` dopíšte nasledovné metódy:

    - `public char[][] getDoska()` - vráti hodnotu atribútu `doska`
    - `public boolean vykonajTah(int riadok, int stlpec, char symbol)` - na zadané miesto vloží symbol, ale iba ak je pozícia prázdna!
    - `public boolean jeDoskaPlna()` - zistí, či je hracia plocha zaplnená symbolmi

!!! example "Úloha 4: Metódy do triedy `Stav`"

    Do triedy `Stav` dopíšte nasledovnú metódu:

    - `public boolean skontrolujVyhru(char symbol)` - Skontroluje, či daný symbol vyhral (riadky, stĺpce, diagonály)

    Pridajte nasledovnú metódu na nájdenie výherného ťahu:

    ```java
    public int[] najdiVyhernyTah(char symbol) {
        for (int i = 0; i < 3; i++) {
            for (int j = 0; j < 3; j++) {
                if (doska[i][j] == PRAZDNA) {
                    doska[i][j] = symbol;               // dočasne položíme symbol
                    boolean vyhra = skontrolujVyhru(symbol);
                    doska[i][j] = PRAZDNA;              // vrátime späť

                    if (vyhra) {
                        return new int[]{i, j};
                    }
                }
            }
        }
        return null;
    }
    ```

## Trieda `TextoveUI`

Pokračujeme vytvorením triedy `TextoveUI`. Bude mať na starosti vypisovanie hracej plochy a načítanie ďalšieho ťahu

!!! example "Úloha 5: Trieda TextoveUI"

    Vytvorte triedu `sk.spse.tictac.TextoveUI` s nasledovným kódom:

    ```java
    package sk.spse.tictac;

    import java.util.Scanner;

    public class TextoveUI {

        private Scanner scanner = new Scanner(System.in);;

        // Vypíše pekne formátovanú dosku s vonkajším rámikom.
        public void vypisDosku(char[][] doska) {
            System.out.println();
            System.out.println("    1   2   3");
            System.out.println("  ┌───┬───┬───┐");

            for (int riadok = 0; riadok < 3; riadok++) {
                System.out.print((riadok + 1) + " │");
                for (int stlpec = 0; stlpec < 3; stlpec++) {
                    System.out.print(" " + doska[riadok][stlpec] + " ");
                    if (stlpec < 2) {
                        System.out.print("│");
                    }
                }
                System.out.println("│");

                if (riadok < 2) {
                    System.out.println("  ├───┼───┼───┤");
                }
            }
            System.out.println("  └───┴───┴───┘");
            System.out.println();
        }
    }
    ```

!!! example "Úloha 6: Metódy do triedy `TextoveUI`"

    Do triedy `TextoveUI` dopíšte nasledovné metódy:

    - `public int[] ziskajTahOdHraca()` - načíta 2 čísla, riadok a stĺpec, pomocou `scanner.nextInt()` a vráti ich, ako pole int[], (`return new int[]{riadok, stlpec};`)
    - `public void vypisSpravu(String sprava, boolean chyba)` - vypíše správu s rámčekom. Vzhľad rámčeku závisí od toho, či ide o chybovú správu alebo nie
    - `public void vypisSpravu(String sprava)` - preťažená metóda na výpis správy, ktorá nie je chybová

### Trieda `Hra`

Ostaáva nám napísať kód triedy `Hra`, ktorá bude realizovať hernú logiku

!!! example "Úloha 7: Trieda `Hra`"

    Vytvorte triedu `sk.spse.tictac.Hra` s nasledovným kódom:

    ```java
    package sk.spse.tictac;

    import java.util.Random;

    public class Hra {

        private Stav stav;
        private TextoveUI ui;
        private Random random;

        private static final char HRAC = 'X';
        private static final char POCITAC = 'O';

        public void spusti() {
            ui.vypisSpravu("=== PIŠKVORKY proti počítaču ===\nTy si X, počítač je O.");

            boolean hraBezi = true;
            boolean tahHraca = true;   // hráč začína

            while (hraBezi) {
                ui.vypisDosku(stav.getDoska());

                if (tahHraca) {
                    // Ťah hráča
                    boolean platnyTah = false;
                    while (!platnyTah) {
                        int[] tah = ui.ziskajTahOdHraca();
                        platnyTah = stav.vykonajTah(tah[0], tah[1], HRAC);

                        if (!platnyTah) {
                            ui.vypisSpravu("Toto políčko je už obsadené alebo neplatné. Skús znova.", true);
                        }
                    }

                    // Kontrola po ťahu hráča
                    if (stav.skontrolujVyhru(HRAC)) {
                        ui.vypisDosku(stav.getDoska());
                        ui.vypisSpravu("Vyhral si! Gratulujem!");
                        hraBezi = false;
                    } else if (stav.jeDoskaPlna()) {
                        ui.vypisDosku(stav.getDoska());
                        ui.vypisSpravu("Remíza!");
                        hraBezi = false;
                    } else {
                        tahHraca = false;   // teraz ide počítač
                    }

                } else {
                    // Ťah počítača
                    vykonajTahPocitaca();

                    if (stav.skontrolujVyhru(POCITAC)) {
                        ui.vypisDosku(stav.getDoska());
                        ui.vypisSpravu("Počítač vyhral!");
                        hraBezi = false;
                    } else if (stav.jeDoskaPlna()) {
                        ui.vypisDosku(stav.getDoska());
                        ui.vypisSpravu("Remíza!");
                        hraBezi = false;
                    } else {
                        tahHraca = true;    // späť na hráča
                    }
                }
            }
        }

        /**
         * Logika AI počítača:
         * 1. Ak môže vyhrať – vyhrá
         * 2. Ak hráč môže vyhrať – zablokuje ho
         * 3. Inak náhodný ťah
         */
        private void vykonajTahPocitaca() {
            // 1. Skús vyhrať
            int[] tah = stav.najdiVyhernyTah(POCITAC);
            if (tah != null) {
                stav.vykonajTah(tah[0], tah[1], POCITAC);
                return;
            }

            // 2. Zablokuj hráča
            tah = stav.najdiVyhernyTah(HRAC);
            if (tah != null) {
                stav.vykonajTah(tah[0], tah[1], POCITAC);
                return;
            }

            // 3. Náhodný voľný ťah
            int riadok, stlpec;
            do {
                riadok = random.nextInt(3);
                stlpec = random.nextInt(3);
            } while (!stav.vykonajTah(riadok, stlpec, POCITAC));
        }
    }
    ```

!!! example "Úloha 8: Metódy do triedy `Hra`"

    Do triedy `Hra` dopíšte nasledovné metódy:

    - Konštruktor `public Hra()` - inicializuje všetky 3 atribúty
    - vstupný bod programu `main`, ktorý vytvorí objekt triedy `Hra` a zavolá metódu `spusti()`

Hra je kompletná, môžete si ju vyskúšať.

## Doplňujúce úlohy

Hru je možné ďalej upravovať:

- Počítajte skóre a po hrajte na 3 víťazné hry
- Nech hru začína vždy ten, kto minulé kolo prehral
- Ak ostáva posledný ťah, nečakajte na zadanie od užívateľa ale rovno políčko vyplňte
- Prerobte hru na hru pre dvoch ľudských hráčov
- Prerobte uvažovanie počítača tak, aby zvolil optimálnu stratégiu
