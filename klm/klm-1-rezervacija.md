# Ocena uporabnosti z metodo KLM: Spletna rezervacija termina (TS-01)

- **Avtor:** Blaž Cimerman
- **Ocenjevani testni scenarij:** `testni-scenariji/scenarij-1-rezervacija.md` (`TS-01`)

### Uporabljeni operatorji
- **K** (pritisk tipke): `0,28 s`
- **P** (premik miške na cilj): `1,10 s`
- **B** (pritisk ali spust gumba miške; klik `BB`): `0,10 s` (`BB = 0,20 s`)
- **H** (premik roke med miško in tipkovnico): `0,40 s`
- **M** (miselna priprava): `1,35 s`
- **R** (izmerjen odziv sistema pri nalaganju statične HTML podstrani): `0,30 s`

---

## Tabela korakov in časov KLM

| Korak | Operatorji | Čas |
| :--- | :--- | :---: |
| **1.** Klik na gumb *»Rezerviraj termin«* na domači strani in nalaganje `rezervacija.html` | `M + P + BB + R` | `2,95 s` |
| **2.** Vizualni pregled strani *»Rezervacija termina«* in okvirja *»Povzetek naročila«* | `M` | `1,35 s` |
| **3.** Izbira storitve *»Poliranje + keramična zaščita«* | `M + P + BB` | `2,65 s` |
| **4a.** Izbira tipa vozila *»SUV«* | `M + P + BB` | `2,65 s` |
| **4b.** Označitev dodatka *»Zaščita platišč«* | `M + P + BB` | `2,65 s` |
| **5.** Poskus klika na zaseden termin *»14:00«* (preverjanje onemogočenosti) | `M + P + BB` | `2,65 s` |
| **6a.** Izbira prostega dneva *»17«* v koledarju | `M + P + BB` | `2,65 s` |
| **6b.** Izbira proste ure *»12:00«* | `M + P + BB` | `2,65 s` |
| **7a.** Klik v polje *Ime in priimek*, premik rok na tipkovnico in vnos `Janez Novak` (11 znakov) | `M + P + BB + H + 11K` | `6,13 s` |
| **7b.** Prehod s tipko `Tab` in vnos e-pošte `janez.novak@primer.si` (1 + 21 = 22 tipk) | `M + 22K` | `7,51 s` |
| **7c.** Prehod s tipko `Tab` in vnos telefona `041 123 456` (1 + 11 = 12 tipk) | `M + 12K` | `4,71 s` |
| **7d.** Prehod s tipko `Tab` in vnos registrske oznake `MB AB-123` (1 + 9 = 10 tipk) | `M + 10K` | `4,15 s` |
| **7e.** Prehod s tipko `Tab` in vnos opombe `Prosim za čiščenje platišč` (1 + 26 = 27 tipk) | `M + 27K` | `8,91 s` |
| **8.** Premik roke na miško, klik na *»Potrdi rezervacijo«* in nalaganje `profil.html` | `H + M + P + BB + R` | `3,35 s` |
| **SKUPAJ** | `14M + 9P + 9BB + 2H + 82K + 2R` | **`54,96 s`** |

---

## Skupni predvideni čas
Skupni predvideni čas izvedbe celotnega scenarija rezervacije termina znaša **`54,96 s`** (približno **55 sekund**).

*(Razčlenitev po operatorjih: `14 × M = 18,90 s`, `9 × P = 9,90 s`, `9 × BB = 1,80 s`, `2 × H = 0,80 s`, `82 × K = 22,96 s`, `2 × R = 0,60 s`.)*

---

## Komentar in predlog izboljšave

- **Kateri del vzame največ časa:**  
  Daleč največ časa vzame **7. korak – ročno izpolnjevanje kontaktnih podatkov, registrske oznake in opombe** (`31,41 s`, kar predstavlja **57,2 %** celotnega časa izvedbe). Razlog je veliko število pritiskov tipk (`82K = 22,96 s`) ter miselna priprava (`M`) pred vsakim izmed petih vnosnih polj, medtem ko izbira same storitve, tipa vozila, dodatka in termina v koledarju skupaj vzame manj kot 19 sekund.

- **Predlog izboljšave:**  
  V obrazec za kontaktne podatke dodati standardne HTML atribute za **samodejno izpolnjevanje brskalnika (`autocomplete="name"`, `autocomplete="email"`, `autocomplete="tel"`)**, prijavljenim uporabnikom pa omogočiti **izbiro shranjenega vozila iz razdelka *Moja garaža* z enim klikom**, ki samodejno izpolni tip vozila, registrsko oznako in osebne podatke. S tem bi ročni vnos štirih polj nadomestili z enim samim klikom (`M + P + BB = 2,65 s`) in čas rezervacije skrajšali za približno **20 sekund**.