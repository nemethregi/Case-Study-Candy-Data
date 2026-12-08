# Lidl Case Study – Milyen új cukorkát érdemes bevezetni?

Adatvezérelt javaslat egy új sajátmárkás cukorkatermék összetételére. A piackutatási adatok alapján vizsgálom, mely terméktulajdonságok hajtják a vásárlói megítélést.

## Eredmény röviden

**Ajánlás:** csokoládé alapú termék **mogyoróval vagy mandulával**, opcionálisan **ropogós ostyával**. A karamell, a nugát és a forma (szelet vagy kis darabok) gyártási költség vagy pozicionálás alapján dönthető el.

- A lineáris regresszió (OLS) szerint szignifikánsan pozitív hatású a **csoki** (≈ +21 százalékpont) és a **mogyoró/mandula** (≈ +10 pp).
- A piaci adat is ezt mutatja: a csoki + mogyoró termékek átlagos népszerűsége ≈ 69%, a csoki + ropogós termékeké ≈ 67%, szemben a piaci 49%-os mediánnal.

## Adat

FiveThirtyEight *Candy Power Ranking* (85 termék). A notebook közvetlenül a GitHubról olvassa be:
https://github.com/fivethirtyeight/data/tree/master/candy-power-ranking

Az adatot a FiveThirtyEight a [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) licenc alatt teszi közzé.

- **Célváltozó:** `winpercent`, vagyis a kétesélyes összecsapásokban elért győzelmi arány.
- **Magyarázó változók:** 9 bináris összetevő- és formaváltozó (csoki, gyümölcsös, karamell, mogyoró/mandula, nugát, ropogós ostya, kemény, szelet, sok kis darab).

## Módszertan

1. **Tisztítás:** a két pénzérme („One dime”, „One quarter”) kiszűrése, így 83 termék marad.
2. **Feltáró elemzés:** eloszlás, top és bottom termékek, átlagok a tulajdonsággal és anélkül, korrelációs mátrix.
3. **OLS szignifikancia-teszttel:** együtthatók, p-értékek és 95%-os konfidencia-intervallumok, csak numpy és scipy használatával.
4. **Ellenőrzés:** 5-szörös keresztvalidáció egy naiv átlag-modellel összevetve.
5. **Ajánlás:** a szignifikáns összetevők és a piaci adat összevetése.

**Feltevések és korlátok:**
- Az ár és a cukortartalom kimaradt a modellből, mert nem receptjellemzők.
- Csak 83 termék van, és a hatások összefüggések, nem bizonyított okok.
- Az adat nem a saját vevőkörből származik.

## Futtatás

```bash
pip install -r requirements.txt
jupyter notebook Lidl_Case_Study.ipynb
```

A notebook az internetről tölti le az adatot. A véletlen folyamatokhoz rögzített seed (42) tartozik, így az eredmények reprodukálhatók.

## Fájlok

| Fájl | Tartalom |
|---|---|
| `Lidl_Case_Study.ipynb` | A teljes elemzés: kód, eredmények, ábrák |
| `requirements.txt` | A szükséges Python-csomagok |
