# Plan strukture: „Nije mače“

Poglavlja: c1 Proleće, c2 Leto, c3 Jesen, c4 Zima, c5 Opet proleće.

jarak → kuhinja → papuca → trg → (koka | skola | ambar_leto) → jesen → vida → sneg → jeste_mace → odluka → (kraj_a1→a2 | kraj_b1→b2 | kraj_c1→c2)

Težine: trg (koka b1, skola a1, ambar c1); jesen (istina a2, mačka b2, hlebnjak c2); odluka (a3, b3, c3; skrivena c1).

## Mesta i slike
| Čvor | Slika |
| --- | --- |
| jarak | jarak |
| kuhinja | kuhinja |
| papuca | kuhinja |
| trg | trg |
| koka | kokosinjac |
| skola | skola |
| ambar_leto | ambar |
| jesen | ambar |
| vida | ambar |
| sneg | sneg |
| jeste_mace | skola |
| odluka | sneg |
| kraj_a1 | skola |
| kraj_a2 | cover |
| kraj_b1 | cover |
| kraj_b2 | treca-klupa |
| kraj_c1 | planina |
| kraj_c2 | jarak |

## Ritam
Broj strana zavisi od putanje; u svakom čvoru čitalac govori na najmanje svakoj drugoj strani (provereno simulacijom 400 putanja).

| Čvor | Šta čitalac radi | Posledica prethodnog izbora |
| --- | --- | --- |
| jarak | replike; mala: kako nosi mače | |
| kuhinja | replike; mala: prva hrana | prva strana zavisi od nošenja |
| papuca | replike; mala: šta reći o papuči | prva strana zavisi od hrane |
| trg | replike; srednja: gde Mrva živi | prva strana zavisi od papuče |
| koka / skola / ambar_leto | replike; mala uz Mrvu | drugo mesto, drugi saputnik, drugi podatak |
| jesen | replike; srednja: obrazac | trag iz leta, stara navika |
| vida | replike; mala: šta joj pokazati | razlog dolaska |
| sneg | replike; mala: kako odgovoriti noći | Vidina nedelja |
| jeste_mace | replike; mala: šta pitati | jutro posle |
| odluka | replike; velika: tri opcije i skrivena | odgovor na pitanje |
| krajevi | replike | navika, hrana, papuča |

Callbacks: nošenje (jesen, svi krajevi), hrana (papuča, krajevi b2 i c2), papuča (trg, kraj a1), leto (jesen), dolazak Vide (obrazac), Vidina nedelja (sneg), pitanje o majci (odluka). Klupe, crte na dovratku i mali rani izbor javljaju se u sva tri kraja.

## Pauza (moguće mesto zaključavanja)
Čvor `jesen`: Boško predaje koverat iz Muzeja („on je, čini mi se, pomenuo Muzeju“).
