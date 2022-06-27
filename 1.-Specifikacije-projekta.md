# 1. Uvod
## 1.1 Namen
Namen dokumentacije je opisati projektne specifikacije po naslednji obliki:
* Opredelitev namena študentskega projekta, vključno s skupinami uporabnikov in njihovimi potrebami  
* Opis rešitve, vključno z opredelitvijo načina, po katerem projekt naslavlja zgoraj izpostavljene potrebe  
* Funkcionalne zahteve projekta, vključno s ključnimi funkcionalnostmi in sistemskimi zahtevami.
## 1.2 Uporaba dokumenta in njegov dostop
Dokument je namenjen predvsem članom ekipe Beasty, ki delamo na tem projektu. Z njim smo si zastavili jasne cilje in ter smer v katero si želimo razviti ta projekt.
## 1.3 Namen projekta
Z našim projektom želimo zadostiti naslednjim ciljem:
* Ustvariti storitev/API, za pridobivanje restavracij
* Spletno aplikacijo, ki bo prikazovala željene restavracije na zemljevidu, njihove menije in možnost, da obiskovalci pustijo menjenje o restavraciji
* "Web scraper" oz. internetni praskalnik, ki bo pridobival podatke o restavracijah ter njihove menije
* Domensko specifični jezik, ki ga bomo uporabljali za izrisovanje mesta
* Gostovanje spletne strani preko spletne storitve [Heroku](https://www.heroku.com/)
## 1.4 Tveganje pri projektu
Največje tveganje pri našem projektu je, da nam zmanjka enot za gostovanje in posledično ne moremo več gostovati naše spletne aplikacije. Obstaja pa tudi možnost, da se spletne strani iz katerih pridobivamo podatke o restavracijah in njihovih menijih spremenijo in naš "web scraper", ki je napisan za ta specifičen format strani, ne bi več deloval pravilno.