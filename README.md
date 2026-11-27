# IV ar darbo sutartis 2027

Skaičiuoklė, kuri palygina, kiek kainuoja gauti tą pačią sumą į rankas dirbant pagal **darbo sutartį** arba vykdant **individualią veiklą (pagal pažymą)** 2027 m. Lietuvoje.

## Ką skaičiuoja

- Reikalingą **bruto atlyginimą** ir **kainą darbdaviui** (darbo sutartis)
- Reikalingas **IV pajamas** (sąskaitas užsakovui)
- **GPM, VSD, PSD** ir darbdavio įmokas – per mėnesį ir per metus
- **Apdraustąsias pajamas**, nuo kurių skaičiuojama „Sodros“ pensija
- Kiek **padidėtų pensija** už kiekvienus dirbtus metus ir iš viso iki pensijos amžiaus (pagal amžių ir turimą stažą)
- Kokį IV pelną reikėtų deklaruoti, kad pensija augtų norimai

## Kaip paleisti

Tai vienas statinis failas `index.html` – nereikia jokio serverio ar diegimo. Užtenka jį atidaryti naršyklėje.

### GitHub Pages

1. Sukurkite naują saugyklą GitHub (pvz., `iv-vs-du-2027`).
2. Įkelkite failus `index.html`, `README.md` ir `.nojekyll` (**Add file → Upload files**).
3. Atidarykite **Settings → Pages**.
4. Skiltyje **Build and deployment** pasirinkite **Source: Deploy from a branch**, šaką `main` ir aplanką `/ (root)`, tada spauskite **Save**.
5. Po 1–2 minučių skaičiuoklė veiks adresu `https://<jūsų-vartotojas>.github.io/iv-vs-du-2027/`.

## 2027 m. rodikliai

| Rodiklis | Reikšmė |
|---|---|
| MMA | 1 245 € |
| VDU „Sodros“ įmokoms | 2 522,15 € |
| Maks. NPD | 747 € (NPD = 747 − 0,49 × (bruto − MMA)) |
| GPM | 20 % iki 36 VDU, 25 % iki 60 VDU, 32 % daugiau |
| Darbuotojo VSD / PSD | 12,52 % / 6,98 % (VSD lubos 60 VDU) |
| Darbdavio įmokos | 1,77 % (neterminuota) / 2,49 % (terminuota) |
| IV VSD / PSD | 12,52 % / 6,98 % nuo 90 % pelno, lubos 43 VDU, min. PSD nuo MMA |
| IV GPM | 20 % su kreditu: efektyviai 5 % iki 20 000 €, 15 % ties 35 000 €, 20 % ties 42 500 € |
| Pensijos apskaitos vieneto vertė | 9,03 € |
| Bazinė pensija | 357,68 € |
| Būtinasis stažas | 35 m. |

Rodikliai paimti iš Vyriausybės Seimui pateiktų 2027 m. valstybės ir „Sodros“ biudžetų projektų (2026 m. ruduo). Seimui patvirtinus galutinius dydžius, juos galima atnaujinti `index.html` faile – konstantos yra skripto pradžioje:

```js
const MMA=1245,VDU=2522.15,NPDMAX=747,PV=9.03,BP=357.68,REQ=35;
```

## Ribojimai

Neįvertinta: pirmųjų IV metų VSD lengvata, PVM (viršijus 45 000 € per metus), kitos pajamos, pensijų indeksavimas ateityje, atidėtos pensijos priedas. Tai informacinis skaičiavimas, ne mokesčių ar finansinė konsultacija.
