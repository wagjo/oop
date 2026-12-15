# Pokročílí 11: Zapuzdrenie

<div class="md-has-sidebar" markdown>
  <main markdown>
V objektovo orientovanom programovaní máme 4 základné princípy: *zapuzdrenie, dedičnosť, polymorfizmus* a *abstrakciu*. 

Dnešná téma je o zapudrení a rôznych technikách v Pythone na dosiahnutie zapuzdrenia.
  </main>

  <aside>
<i>Prezentácia: <a href="../../assets/p11w.pdf">p11w.pdf</a></i>
  </aside>
</div>

## Zapuzdrenie

Objekt v sebe spája stav (atribúty) a správanie (metódy) do jedného celku. Nie všetky jeho časti sú však určené na bežné použitie. Implementačné detaily (ako sa daná vec robí) by mali byť oddelené a skryté od verejných metód poskytujúcich hlavnú funkcionalitu (čo sa dá s objektom robiť). 

Zapuzdrenie (anglicky encapsulation) sa používa na skrytie interných detailov objektu a ochranu jeho dát pred neoprávneným prístupom alebo modifikáciou.

Zapuzdrenie umožňuje:

- Zvýšiť bezpečnosť
- Zlepšiť modularitu 
- Jednoduchšiu udržiavateľnosť kódu

Viac informácií o zapuzdrení nájdete v [teórii 10](../teoria-3/t10-zapuzdrenie.md), ktorá sa detailne venuje zapuzdreniu v Jave.

## Modifikátory prístupu

Základné zapuzdrenie je riešené pomocou obmedzenia prístupu k atribútom a metódam triedy. V Jave na to máme špeciálne kľúčové slová `public`, `protected` a `private`, v Pythone je to však riešené inak.

Atribúty a metódy sú štandardne verejné, nie je potrebné to nijako špeciálne definovať. Na vytvorenie interných (protected) a súkromných atribútov a metód v Pythone používame podčiarníky v názve, tak ako sme si to vysvetlili na minulej hodine. Automatické premenovanie pri súkromných názvoch pomáha chrániť pred kolíziou mien pri dedení (o tom viac nabudúce).

| Úroveň    | Notácia     | Účel                                               |
| --------- | ----------- | -------------------------------------------------- |
| public    | `nazov`     | bežné použitie                                     |
| protected | `_nazov`    | interné, pre podtriedy                             |
| private   | `__nazov`   | ochrana pred kolíziou v dedičnosti (name mangling) |

## Getter, Setter a Deleter

Atribúty (inštančné premenné) uchovávajú stav daného objektu. Ich zverejnenie však nie je väčšinou žiaduce, nakoľko trieda prestáva mať kontrolu nad tým, aké hodnoty tieto atribúty budú mať. Preto je zvykom atribúty nezverejňovať, ale mať ich súkromné (private).

Na samotný prístup k hodnotám súkromných atribútov sa potom vytvárajú tvz. getter a setter metódy. V týchto metódach môže trieda ošetriť hodnoty a mať tak kontrolu nad stavom svojich atribútov. Ak trieda nezverejní setter metódu, používatelia triedy nebudú môcť priamo zmeniť daný atribút triedy.

Getter a setter metódy si vieme naimplementovať pomocou obyčajných inštančných metód a tento návrh sa bude podobať prístupu Javy.

=== "Getter a Setter metódy"

    ```python
    class Osoba:
        def __init__(self, meno):
            self._meno = meno

        def get_meno(self):
            return self._meno

        def set_meno(self, meno):
            if not meno:
                raise ValueError("Meno je povinne")
            self._meno = meno

    fero = Osoba("Fero")
    print(fero.get_meno())
    fero.set_meno("Jozo")
    print(fero.get_meno())
    ```

Tento prístup k tvorbe getter a setter metód však nie je v Pythone idiomatický (správny, odporúčaný postup). Python poskytuje elegantnejší spôsob definovania getter a setter metód, a to pomocou **property**.

### Property

Property funkcionalita v Pythone nám umožňuje upraviť spôsob prístupu k atribútom triedy tak, že navonok sa bude poskytovať akoby priamy prístup k atribútu, ale v skutočnosti sa budú volať getter a setter metódy, ktoré budú kontrolovať hodnoty atribútu.

Property nám umožňuje definovať 3 druhy metód pre daný atribút:

- getter metódu - zavolá sa pri pokuse o čitanie hodnoty atribútu
- setter metódu - zavolá sa pri pokuse o zápis hodnoty do atribútu
- deleter metódu - zavolá sa pri pokuse o zmazanie atribútu pomocou `del`

Na definovanie property v Pythone používme funkciu `property(fget, fset, fdel, doc)`, ktorej argumenty sú názvy getter, setter a deleter metód.

=== "Property funkcia"

    ```python
    class Osoba:
        def __init__(self, meno):
            self._meno = meno

        def get_meno(self):
            return self._meno

        def set_meno(self, meno):
            if not meno:
                raise ValueError("Meno je povinne")
            self._meno = meno

        meno = property(get_meno, set_meno)

    fero = Osoba("Fero")
    print(fero.meno)
    fero.meno ="Jozo"
    print(fero.meno)
    ```

Ešte elegantnejší prístup je použitie tzv. property dekorátorov, ktoré nám umožnia definovať getter a setter metódy bez vymýšľania špeciálnych názvovo pre getter a setter metódy.

=== "Property dekorátory"

    ```python
    class Osoba:
        def __init__(self, meno):
            self._meno = meno

        @property
        def meno(self):
            return self._meno

        @meno.setter
        def meno(self, meno):
            if not meno:
                raise ValueError("Meno je povinne")
            self._meno = meno

    fero = Osoba("Fero")
    print(fero.meno)
    fero.meno ="Jozo"
    print(fero.meno)
    ```

Tento prístup je odporúčaný a budeme ho v našom kóde používať aj my.

**Pri property metódach s dekorátormi musí byť v kóde prvá uvedená getter metóda!**

## Úlohy na hodine

Dnes si vyskúšame vytvoriť jednoduchú textovú hru. V tejto hre budeme prechádzať medzi miestnosťami, komplikovanejšie veci si necháme na inokedy. 

Hra čaká na náš príkaz. Príkazy sa zadávajú vo forme `sloveso podstatné_meno`, napr. `go vychod`, čo je príkaz na to, aby sme sa presunuli do miestnosti, ktorá je východným smerom.

Vytvoríme si balík `adventura` a 4 moduly s triedami:

- Hráč - `player.py`
- Miestnosť - `room.py`
- Stav hry - `hra.py`
- Logika hry - `engine.py`

Vstupný bod do hry bude v súbore `__main.py__`


!!! example "Úloha 11.1: Projekt adventúra"

    1. Vytvorte si nový projekt s názvom `adventura`

    1. Vytvorte adresár `assets` a stiahnite do neho súbor [hra11.json](http://oop.wagjo.com/assets/hra11.json)

    1. Vytvorte súbor `pyproject.toml` s nasledovným obsahom

        ```toml
        [project]
        name = "adventura"
        version = "0.0.1"
        dependencies = [
        ]
        ```

    1. Vytvorte adresár `src/adventura` a v ňom súbor `__main__.py` s kódom `print("hello world!")`

    1. Lokálne nainštalujte projekt pomocou `pip install -e .`
     
    1. Spustite projekt a overte, že funguje

    1. Vytvorte súbor `.gitignore` s obsahom [Python.gitignore](https://github.com/github/gitignore/blob/main/Python.gitignore) súboru

    1. Vytvorte si na svojom GitHube nový repozitár s názvom adventura

    1. Vytvorte si lokálne git repozitár a prepojte ho s GitHubom. Nahrajte svoj kód na GitHub


!!! example "Úloha 11.2: Modul hráča"

    Hráča budeme reprezentovať triedou `Player`. Zatiaľ si do tejto triedy uložíme iba informáciu o tom, v ktorej miestnosti sa hráč nachádza.

    1. Vytvorte modul `adventura/player.py`

    1. Vložte do nej kód triedy Player:

        ```python
        class Player:
            def __init__(self, start_room_id):
                self._room_id = start_room_id

            @classmethod
            def from_dict(cls, data):
                return cls(**data)

            @property
            def room_id(self):
                return self._room_id

            @room_id.setter
            def room_id(self, room_id):
                self._room_id = room_id
        ```

    1. Prečítajte si kód triedy. Sú v nej konštruktor a getter a setter metódy.

    1. Overte funkčnosť pomocou nasledovného kódu:

        ```python
        def test():
            test_player = Player.from_dict({"start_room_id": 1})
            test_player.room_id = 2
            assert test_player.room_id == 2
            print("player module test OK")

        if __name__ == '__main__':
            test()
        ```

!!! example "Úloha 11.3: Modul miestnosti"

    Miestnoť budeme reprezentovať triedou `Room`. Každá miestnosť má nasledovné informácie:

    - `room_id` - id miestnosti
    - `label` - názov miestnosti
    - `desc` - popis miestnosti
    - `exits` - list východov z miestnosti. Každý východ je dict s hodnotami `label` a `room_id`
    - `game_over` - reťazec so správou o ukončení hry. Ak je prítomný, vstupom do tejto miestnosti sa hra končí

    Postup:

    1. Vytvorte modul `adventura/room.py`

    1. Vložte do nej kód triedy Room:

        ```python
        class Room:
            def __init__(self, room_id, label, desc, exits=None, game_over=None):
                if exits is None:
                    exits = []
                self._room_id = room_id
                self._label = label
                self._desc = desc
                self._exits = {exit["label"]: exit for exit in exits}
                self._game_over = game_over

            @classmethod
            def from_dict(cls, data):
                return cls(**data)

            @property
            def exits(self):
                return list(self._exits.keys())

            def exit(self, direction):
                return self._exits[direction]
        ```

    1. Vytvorte getter metódy `game_over`, `desc`, `label` pomocou dekorátorov

    1. Overte funkčnosť pomocou nasledovného kódu:

        ```python
        def test():
            test_room = Room.from_dict({"room_id": "1",
                                        "label": "Čistinka",
                                        "desc": "Stojíš na kraji čistinky",
                                        "exits": [{
                                            "label": "zapad",
                                            "room_id": "2"
                                        }, {
                                            "label": "vychod",
                                            "room_id": "3"
                                        }]})
            assert test_room.label == "Čistinka"
            assert test_room.desc == "Stojíš na kraji čistinky"
            assert test_room.game_over is None
            assert test_room.exits == ["zapad", "vychod"]
            assert test_room.exit("zapad") == {
                "label": "zapad",
                "room_id": "2"
            }

            print("room module test OK")

        if __name__ == '__main__':
            test()
        ```

!!! example "Úloha 11.4: Modul stavu hry"

    Stav hry v sebe bude obsahovať slovník s miestnosťami, zaindexovaný podľa id miestnosti, a tiež atribút so stavom hráča.

    1. Vytvorte modul `adventura/hra.py` a importnite v ňom  nasledovné triedy:

        ```python
        from adventura.player import Player
        from adventura.room import Room
        ```

    1. Vložte kód triedy Hra:

        ```python
        class Hra:
            def __init__(self, player, rooms):
                self._player = player
                self._rooms = rooms

            @classmethod
            def from_dict(cls, data):
                player = Player.from_dict(data['player'])
                rooms = {room["room_id"]: Room.from_dict(room) for room in data['rooms']}
                return cls(player, rooms)

            def active_room(self):
                return self._rooms[self.player.room_id]

            def game_over(self):
                room = self.active_room()
                return room.game_over

            def go(self, direction):
                room = self.active_room()
                exit = room.exit(direction)
                new_room_id = exit['room_id']
                self.player.room_id = new_room_id
        ```

    1. Vytvorte getter metódu `player` pomocou property dekorátora

    1. Overte funkčnosť pomocou nasledovného kódu:

        ```python
        def test():
            test_hra = Hra.from_dict({"player": {"start_room_id": "1"},
                                      "rooms": [{"room_id": "1",
                                                 "label": "Čistinka",
                                                 "desc": "Stojíš na kraji čistinky",
                                                 "exits": [{
                                                     "label": "zapad",
                                                     "room_id": "2"
                                                 }, {
                                                     "label": "vychod",
                                                     "room_id": "3"}]
                                                 }]})
            assert test_hra.player.room_id == "1"
            assert test_hra.active_room().label == "Čistinka"
            assert test_hra.active_room().exits == ["zapad", "vychod"]
            test_hra.go("zapad")
            assert test_hra.player.room_id == "2"
            print("hra module test OK")

        if __name__ == '__main__':
            test()
        ```

!!! example "Úloha 11.5: Modul logiky hry"

    Logiku hry nám bude zabezpečovať modul engine

    1. Vytvorte modul `adventura/engine.py` a importnite nasledovné veci

        ```python
        import json
        import textwrap

        from adventura.hra import Hra
        ```

    1. Vložte kód triedy Engine:

        ```python
        class Engine:
            def __init__(self, hra, intro, outro):
                self._hra = hra
                self._intro = intro
                self._outro = outro

            def action(self):
                try:
                    commands = input("Čo chceš urobiť?: ").split()
                    verb = commands[0]
                    noun = commands[1] if len(commands) > 1 else None
                    if verb == "help":
                        print()
                        print("!!!!!!!!!!!! HELP !!!!!!!!!!!!!!!!!!!!")
                        print("Z miestnosti sa vieš presunúť príkazom go a smer, ktorým sa chceš ubrať, napríklad go vychod.")
                        print("!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!1!!!")
                    elif verb == "go":
                        self._hra.go(noun)
                except KeyboardInterrupt as ex:
                    return True
                except Exception as ex:
                    print()
                    print("!!!!!!!!!!!! CHYBA !!!!!!!!!!!!!!!!!!!!")
                    print("Nerozumiem príkazu. Ak si nevieš dať rady napíš help")
                    print("!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!11!!")

            def intro(self):
                print(self._intro)
                input("Stlač Enter pre pokračovanie...")

            def game_over(self, msg):
                print()
                print("!!!!!!!!!!!! GAME OVER !!!!!!!!!!!!!!")
                print(msg)
                print("!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!")
                print(self._outro)

            def describe(self):
                room = self._hra.active_room()
                player = self._hra.player
                print()
                print("--------------------------------------------------------------------------")
                print("Nachádzaš sa:", room.label)
                print("--------------------------------------------------------------------------")
                print("\n".join(textwrap.wrap(room.desc, width=70)))
                print()
                if len(room.exits) > 0:
                    print("Môžeš ísť:", ", ".join(room.exits))
                print("--------------------------------------------------------------------------")

            def play(self):
                self.intro()
                while True:
                    self.describe()
                    game_over_msg = self._hra.game_over()
                    if game_over_msg:
                        self.game_over(game_over_msg)
                        break
                    should_quit = self.action()
                    if should_quit:
                        self.game_over("Vzdal si to skôr ako si stihol nájsť poklad!")
                        break


            @classmethod
            def from_dict(cls, data):
                hra = Hra.from_dict(data)
                return cls(hra, data['intro'], data['outro'])

            @classmethod
            def load_game(cls, json_path):
                with open(json_path, encoding='utf-8') as json_file:
                    data = json.load(json_file)
                    return Engine.from_dict(data)
        ```

!!! example "Úloha 11.6: Vstupný bod programu"

    Hra je takmer hotová, stačí pridať hlavný vstup programu.

    1. Do súboru `__main__.py` pridajte nasledovný kód.

        ```python
        from adventura.engine import Engine

        nova_hra_file = "assets/hra11.json"

        engine = Engine.load_game(nova_hra_file)

        engine.play()
        ```

    1. Nastavte konfiguráciu projektu tak, aby sa spúšťal modul adventura. Hore kliknite na `Edit Configuration`, vyberte `Python`, potom namiesto `script` vyberte `module` a názov modulu dajte `adventura`

    1. Hra je pripravená, spustite ju a skúste ju dohrať tak, aby skončila s Game Over hláškou


## Úlohy na precvičenie

!!! example "Úloha 11.7: Jednoduchší prechod medzi miestnosťami"

    Na prechod medzi miestnosťami je potrebné napísať príkaz `go` a potom smer, ktorým sa chcem vydať, napríklad `go vychod`.

    Upravte metódu action tak, aby sa navyše dalo prechádzať medzi miestnosťami iba tak, že sa napíše smer cesty, napr. `vychod`. Teda `go` sa bude dať použiť, ale pôjde to aj bez neho.

    BONUS: zmeňte program tak, aby stačilo napísať prvé písmeno smeru, teda napr. `v`, `z`, `s`, `j`.

!!! example "Úloha 11.8: Reštart hry"

    Zmeňte program tak, aby sa po Game Over opýtalo, či chcete novú hru a ak áno spustila by sa nová hra.

    Pridajte príkaz `exit`, ktorý ukončí hru predšasne

## Zhrnutie cvičenia

- [x] V objektovo orientovanom programovaní máme 4 základné princípy: zapuzdrenie, dedičnosť, polymorfizmus a abstrakcia
    * [ ] Objekt v sebe spája stav (atribúty) a správanie (metódy) do jedného celku
- [x] Zapuzdrenie (anglicky encapsulation) sa používa na skrytie interných detailov objektu a ochranu jeho dát pred neoprávneným prístupom alebo modifikáciou.
    * [ ] Základné zapuzdrenie je riešené pomocou obmedzenia prístupu k atribútom a metódam triedy
    * [ ] Na vytvorenie interných (protected) a súkromných atribútov a metód v Pythone používame podčiarníky v názve
- [x] Getter, Setter a Deleter
    * [ ] Je zvykom atribúty nezverejňovať, ale mať ich súkromné (private)
    * [ ] Na samotný prístup k hodnotám súkromných atribútov sa potom vytvárajú tvz. getter a setter metódy
    * [ ] Getter a setter metódy si vieme naimplementovať pomocou obyčajných inštančných metód
- [x] Property - elegantnejší spôsob definovania getter a setter metód
    * [ ] Navonok sa bude poskytovať akoby priamy prístup k atribútu, ale v skutočnosti sa budú volať getter a setter metódy
    * [ ] getter metóda - zavolá sa pri pokuse o čitanie hodnoty atribútu
    * [ ] setter metóda - zavolá sa pri pokuse o zápis hodnoty do atribútu
    * [ ] deleter metóda - zavolá sa pri pokuse o zmazanie atribútu pomocou del
    * [ ] Na definovanie property v Pythone používme funkciu property(fget, fset, fdel, doc)
- [x] Property dekorátor
    * [ ] `@property`, `@atribut.setter`, `@atribut.deleter`
    * [ ] Pri property metódach s dekorátormi musí byť v kóde prvá uvedená getter metóda


!!! note "Poznámky do zošita"
    V zošite je potrebné mať napísané aspoň tieto poznámky:

    ```
    ZAPUZDRENIE

    Objekt v sebe spája stav (atribúty) a správanie (metódy) do jedného celku

    Zapuzdrenie sa používa na skrytie interných detailov objektu

    Interné (protected) a súkromné (private) atribúty a metódy majú podčiarníky v názve

    Getter, Setter a Deleter
    - Je zvykom atribúty nezverejňovať, ale mať ich súkromné (private)
    - Na prístup k súkromným atribútom sa vytvárajú getter a setter metódy
    - Vieme ich naimplementovať pomocou obyčajných inštančných metód
    
    Property - elegantnejší spôsob na getter a setter metódy
    - Akoby priamy prístup k atribútu, ale v skutočnosti sa budú volať getter a setter metódy
    - getter - čitanie hodnoty atribútu
    - setter - zápis hodnoty do atribútu
    - deleter - zmazanie atribútu pomocou del
    - používame atribut = property(fget, fset, fdel, doc)

    Property dekorátor
    - @property, @atribut.setter, @atribut.deleter
    - V kóde musí byť prvá uvedená getter metóda!!!
    ```

!!! warning "Skúšanie a kontrola vedomostí"

    Ústne skúšanie:

    - Čo je zapuzdrenie, čo je jeho cieľom
    - Modifikátory prístupu v Pythone
    - Getter a Setter metódy
    - Property funkcionalita
    - Property dekorátor

    Praktické skúšanie:

    - Napíšte kód triedy osoba so súkromnými atribútmi meno a vek. Vytvorte konštruktor a gettery. Vytvorte setter pre atribút vek. Napíšte main, v ktorom vytvorte 2 objekty triedy Osoba. Vypíšte ich atribúty pomocou getterov.
