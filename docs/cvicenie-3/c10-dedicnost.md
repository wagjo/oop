# Cvičenie 10: Dedičnosť

!!! example "Úloha 1 – Vytvor nadtriedu Zviera"
    Vytvor novú triedu `Zviera` s nasledujúcimi atribútmi a metódami.

    ```java
    class Zviera {
        protected String meno;
        protected int vek;
        protected String druh;

        public Zviera(String meno, int vek, String druh) {
            this.meno = meno;
            this.vek = vek;
            this.druh = druh;
        }

        public void info() {
            System.out.println(druh + " - meno: " + meno + ", vek: " + vek + " rokov");
        }

        public void vydajZvuk() {
            System.out.println(meno + " vydáva zvuk...");
        }

        public void nakrmSa() {
            System.out.println(meno + " sa kŕmi.");
        }

        public void specialnaSchopnost() {
            System.out.println(meno + " nemá špeciálnu schopnosť.");
        }
    }
    ```

    **Overenie:** Vytvor v `main` objekt `Zviera` a zavolaj metódy `info()` a `vydajZvuk()`.

!!! example "Úloha 2 – Vytvor podtriedu Pes"
    Vytvor triedu `Pes`, ktorá dedí od `Zviera`.  
    Pridaj atribút `plemeno` a vlastné metódy.

    ```java
    class Pes extends Zviera {
        private String plemeno;

        public Pes(String meno, int vek, String plemeno) {
            super(meno, vek, "Pes");
            this.plemeno = plemeno;
        }

        @Override
        public void vydajZvuk() {
            System.out.println(meno + " (" + plemeno + ") šteká: Haf haf!");
        }

        @Override
        public void specialnaSchopnost() {
            System.out.println(meno + " aportuje loptičku!");
        }

        public void straz() {
            System.out.println(meno + " stráži zverinec.");
        }
    }
    ```

    **Úloha navyše:** Vytvor objekt `Pes` a zavolaj `vydajZvuk()`, `specialnaSchopnost()` aj `straz()`.

!!! example "Úloha 3 – Vytvor podtriedy Macka a Papagaj"
    Podľa vzoru z predchádzajúcej úlohy vytvor ďalšie dve podtriedy.

    **Macka:**
    ```java
    class Macka extends Zviera {
        public Macka(String meno, int vek) {
            super(meno, vek, "Mačka");
        }

        @Override
        public void vydajZvuk() {
            System.out.println(meno + " mňaučí: Mňau mňau!");
        }

        @Override
        public void specialnaSchopnost() {
            System.out.println(meno + " sa elegantne schováva.");
        }

        public void lov() {
            System.out.println(meno + " loví myšku.");
        }
    }
    ```

    **Papagaj:**
    ```java
    class Papagaj extends Zviera {
        private String farba;

        public Papagaj(String meno, int vek, String farba) {
            super(meno, vek, "Papagáj");
            this.farba = farba;
        }

        @Override
        public void vydajZvuk() {
            System.out.println(meno + " (" + farba + ") hovorí: Ahoj! Ahoj!");
        }

        @Override
        public void specialnaSchopnost() {
            System.out.println(meno + " letí po zverinci!");
        }

        public void opakuj(String veta) {
            System.out.println(meno + " opakuje: " + veta);
        }
    }
    ```

    **Overenie:** Vytvor aspoň jednu mačku a jedného papagája a zavolaj ich prepisované metódy.

!!! example "Úloha 4 – Vytvor triedu Zverinec (základ)"
    Vytvor triedu, ktorá bude spravovať zvieratá. Použi `ArrayList`.

    ```java
    import java.util.ArrayList;

    class Zverinec {
        private String nazov;
        private ArrayList<Zviera> zvierata;

        public Zverinec(String nazov) {
            this.nazov = nazov;
            this.zvierata = new ArrayList<>();
        }

        public void pridajZviera(Zviera z) {
            zvierata.add(z);
            System.out.println("Do zverinca " + nazov + " bolo pridané zviera: " + z.meno);
        }

        public int pocetZvierat() {
            return zvierata.size();
        }
    }
    ```

    **Úloha:** Vytvor zverinec a pridaj do neho aspoň 3 rôzne zvieratá. Vypíš počet zvierat.

!!! example "Úloha 5 – Doimplementuj metódy v Zverinci"
    Do triedy `Zverinec` doplň nasledujúce metódy:

    ```java
    public void vypisVsetkyZvierata() {
        System.out.println("\n=== Zvieratá v zverinci " + nazov + " ===");
        if (zvierata.isEmpty()) {
            System.out.println("Zverinec je prázdny.");
            return;
        }
        for (Zviera z : zvierata) {
            z.info();
        }
    }

    public void vsetkyVydajuZvuk() {
        System.out.println("\n=== Všetky zvieratá vydávajú zvuk ===");
        for (Zviera z : zvierata) {
            z.vydajZvuk();
        }
    }

    public void nakrmVsetky() {
        System.out.println("\n=== Kŕmenie zvierat ===");
        for (Zviera z : zvierata) {
            z.nakrmSa();
        }
    }

    public void predvedSpecialneSchopnosti() {
        System.out.println("\n=== Špeciálne schopnosti ===");
        for (Zviera z : zvierata) {
            z.specialnaSchopnost();
        }
    }
    ```

    **Otázka na zamyslenie:** Prečo v cykloch funguje volanie `z.vydajZvuk()` správne pre každé zviera inak?

!!! example "Úloha 6 – Vytvor triedu Main a naplň zverinec"
    Vytvor hlavnú triedu a postupne naplň zverinec zvieratami.

    ```java
    public class Main {
        public static void main(String[] args) {
            Zverinec zoo = new Zverinec("Mestský zverinec");

            Pes rex = new Pes("Rex", 4, "Nemecký ovčiak");
            Pes luna = new Pes("Luna", 2, "Labrador");
            Macka micka = new Macka("Micka", 3);
            Macka tiger = new Macka("Tiger", 5);
            Papagaj kiki = new Papagaj("Kiki", 6, "zelený");
            Papagaj rio = new Papagaj("Rio", 1, "modrý");

            zoo.pridajZviera(rex);
            zoo.pridajZviera(luna);
            zoo.pridajZviera(micka);
            zoo.pridajZviera(tiger);
            zoo.pridajZviera(kiki);
            zoo.pridajZviera(rio);

            System.out.println("\nPočet zvierat: " + zoo.pocetZvierat());
            zoo.vypisVsetkyZvierata();
        }
    }
    ```

    **Doplň:** Zavolaj aj zvyšné metódy zverinca (`vsetkyVydajuZvuk`, `nakrmVsetky`, `predvedSpecialneSchopnosti`).

!!! example "Úloha 7 – Špecifické metódy a záverečné testovanie"
    Doplň do `main` volanie špecifických metód podtried a otestuj celý program.

    ```java
    System.out.println("\n=== Špecifické akcie ===");
    rex.straz();
    micka.lov();
    kiki.opakuj("Dobrý deň, vitajte v zverinci!");
    ```

    **Rozšírenie (voliteľné):**
    - Pridaj do zverinca ešte jedno zviera vlastného výberu (napr. `Lev`).
    - Vytvor metódu `najdiZviera(String meno)` v triede `Zverinec`, ktorá vráti zviera podľa mena (alebo `null`).

    **Kontrola výsledku:**  
    Program by mal vypísať informácie o všetkých zvieratách, ich zvuky, kŕmenie, špeciálne schopnosti a konkrétne akcie vybraných zvierat.
