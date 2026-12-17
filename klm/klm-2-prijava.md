# Ocena uporabnosti z metodo KLM: Prijava in preklop na registracijo (TS-02)

- **Avtor:** Justin Voroš
- **Ocenjevani testni scenarij:** `testni-scenariji/scenarij-2-prijava.md` (`TS-02`)

### Uporabljeni operatorji
- **K** (pritisk tipke): `0,28 s`
- **P** (premik miške na cilj): `1,10 s`
- **B** (pritisk ali spust gumba miške; klik `BB`): `0,10 s` (`BB = 0,20 s`)
- **H** (premik roke med miško in tipkovnico): `0,40 s`
- **M** (miselna priprava / vizualna preverba): `1,35 s`
- **R** (izmerjen odziv sistema pri nalaganju statične podstrani): `0,30 s`

---

## Tabela korakov in časov KLM

| Korak | Operatorji | Čas |
| :--- | :--- | :---: |
| **1.** Klik na gumb *»Prijava«* v glavi domače strani in nalaganje `prijava.html` | `M + P + BB + R` | `2,95 s` |
| **2.** Vizualni pregled strani in aktivnega zavihka *»Prijava«* (*Dobrodošel nazaj*) | `M` | `1,35 s` |
| **3.** Klik na gumb *»Ustvari nov račun«* in vizualna potrditev prikaza registracije | `M + P + BB + M` | `4,00 s` |
| **4.** Klik na gumb *»Že imaš račun? Prijava«* za vrnitev na prijavni obrazec | `M + P + BB` | `2,65 s` |
| **5.** Klik na *»Prijava«* ob praznih poljih in branje opozorila brskalnika | `M + P + BB + M` | `4,00 s` |
| **6a.** Klik v polje *E-pošta*, premik na tipkovnico in vnos `ime@primer.si` (13 znakov) | `M + P + BB + H + 13K` | `6,69 s` |
| **6b.** Prehod s tipko `Tab` in vnos gesla `TestGeslo123!` (1 + 13 = 14 tipk) | `M + 14K` | `5,27 s` |
| **7a.** Premik roke na miško in označitev polja *»Zapomni si me«* | `H + M + P + BB` | `3,05 s` |
| **7b.** Klik na črni gumb *»Prijava«* in nalaganje strani `profil.html` | `M + P + BB + R` | `2,95 s` |
| **SKUPAJ** | `11M + 7P + 7BB + 2H + 27K + 2R` | **`32,91 s`** |

---

## Skupni predvideni čas
Skupni predvideni čas izvedbe testnega scenarija znaša **`32,91 s`** (približno **33 sekund**).

*(Razčlenitev po operatorjih: `11 × M = 14,85 s`, `7 × P = 7,70 s`, `7 × BB = 1,40 s`, `2 × H = 0,80 s`, `27 × K = 7,56 s`, `2 × R = 0,60 s`.)*

---

## Komentar in predlog izboljšave

- **Kateri del vzame največ časa:**  
  Največ časa vzame **6. korak – ročno tipkanje e-poštnega naslova in gesla** (`11,96 s`, kar predstavlja **36,3 %** celotnega časa scenarija), skupaj s ponovnim vračanjem roke na miško v 7. koraku (`6,00 s`) za označitev polja *Zapomni si me* in klik na gumb *Prijava*.

- **Predlog izboljšave:**  
  Poljema dodati HTML atributa `autocomplete="username"` in `autocomplete="current-password"`, da brskalnikov upravljalnik gesel podatka izpolni z enim samim klikom, ter dodati možnost **hitre prijave z računom Google / Apple (SSO)**. Ob tem naj bo privzeto omogočena oddaja obrazca neposredno s tipko `Enter` po vnosu gesla, kar odpravi premik roke nazaj na miško (`H + P + BB`) in skrajša prijavo za približno **10 sekund**.