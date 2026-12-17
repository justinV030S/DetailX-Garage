# Ocena uporabnosti z metodo KLM: Pregled storitev in filtriranje galerije (TS-03)

- **Avtor:** Tijan Čontala
- **Ocenjevani testni scenarij:** `testni-scenariji/scenarij-3-galerija.md` (`TS-03`)

### Uporabljeni operatorji
- **K** (pritisk tipke): `0,28 s` *(v tem scenariju se tipkovnica ne uporablja: `0K`)*
- **P** (premik miške na cilj): `1,10 s`
- **B** (pritisk ali spust gumba miške; klik `BB`): `0,10 s` (`BB = 0,20 s`)
- **H** (premik roke med miško in tipkovnico): `0,40 s` *(roka je ves čas na miški: `0H`)*
- **M** (miselna priprava / vizualni pregled kartice oz. filtra): `1,35 s`
- **R** (izmerjen čas gladkega samodejnega drsenja strani `scroll-behavior: smooth` do sidra): `0,40 s`

---

## Tabela korakov in časov KLM

| Korak | Operatorji | Čas |
| :--- | :--- | :---: |
| **1.** Klik na povezavo *»Storitve«* v navigaciji in samodejni pomik do sekcije | `M + P + BB + R` | `3,05 s` |
| **2.** Vizualni pregled 3 kartic storitev (*Detailing*, *Car wrapping*, *Avto diagnostika*) | `3M` | `4,05 s` |
| **3.** Klik na povezavo *»Galerija«* v navigaciji in samodejni pomik do galerije | `M + P + BB + R` | `3,05 s` |
| **4.** Vizualno preverjanje privzetega filtra *»Vse«* (prikazane 4 fotografije) | `M` | `1,35 s` |
| **5.** Klik na filter *»Poliranje«* in vizualna potrditev prikaza 2 fotografij | `M + P + BB + M` | `4,00 s` |
| **6.** Klik na filter *»Keramika«* in vizualna potrditev prikaza 2 fotografij | `M + P + BB + M` | `4,00 s` |
| **7.** Klik na filter *»Wrapping«* in vizualna potrditev prikaza 2 fotografij | `M + P + BB + M` | `4,00 s` |
| **8.** Klik nazaj na filter *»Vse«* in vizualna potrditev prikaza vseh 4 fotografij | `M + P + BB + M` | `4,00 s` |
| **SKUPAJ** | `14M + 6P + 6BB + 2R` | **`27,50 s`** |

---

## Skupni predvideni čas
Skupni predvideni čas izvedbe testnega scenarija znaša **`27,50 s`** (približno **27,5 sekunde**).

*(Razčlenitev po operatorjih: `14 × M = 18,90 s`, `6 × P = 6,60 s`, `6 × BB = 1,20 s`, `2 × R = 0,80 s`.)*

---

## Komentar in predlog izboljšave

- **Kateri del vzame največ časa:**  
  Največ časa vzame **zaporedno preklapljanje med filtri galerije in vsakokratno vizualno preverjanje filtriranih slik (koraki 5–8)**, kar skupaj nanese **`16,00 s`** (**58,2 %** celotnega časa). Pri tem največji delež v celotnem scenariju predstavlja miselna priprava in vizualna ocena vsebine (`14M = 18,90 s`), poleg tega pa se glavna navigacijska vrstica ob pomiku po strani skrije z vrha zaslona.

- **Predlog izboljšave:**  
  Glavi strani (`.site-header`) dodati **lepljivo pozicioniranje (`position: sticky; top: 0;`)**, da ostane navigacija med sekcijami vedno takoj pri roki brez vračanja na vrh strani, na gumbe filtrov v galeriji pa dopisati **število primerov v posamezni kategoriji** (npr. *Poliranje (1 par)*) ter par fotografij *PREJ / POTEM* združiti v en **interaktivni primerjalni drsnik (before/after slider)**, s čimer uporabnik hitreje opazi razliko in porabi manj časa za vizualno primerjavo (`M`).