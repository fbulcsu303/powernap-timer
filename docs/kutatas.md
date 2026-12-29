# Kutatás és tervezési jegyzetek – Powernap Timer

## 1. A probléma és a kiindulópont
A hagyományos telefonos időzítőknél és ébresztőknél a felhasználónak magának kell kiválasztania a percet, miközben nem feltétlenül tudja, mennyi alvástól ébred frissen, és mikortól jelentkezik kábultság.

**Cél:** olyan letisztult alkalmazás, amely egyszerűen kínál előre meghatározott pihenési opciókat, és röviden elmagyarázza, milyen ébredési élményre lehet számítani.

## 2. Célcsoport
- egyetemisták vizsgaidőszakban / intenzív órarend mellett
- szellemi munkát végzők, akik két teendő között töltenék fel magukat
- **Fő igény:** gyors indítás felesleges beállítások nélkül, nyugodt és barátságos felület.

## 3. Témakutatás – A négy kiválasztott időtartam
A koncepció alapja jól elkülöníthető nappali pihenési etapok és az azokhoz tartozó ébredési hatás:

| Mód | Időtartam | Mire jó / várható hatás |
| --- | --- | --- |
| **Espresso** | 10:00 | Gyors mentális felfrissülés álmosság ellen, kábultság nélkül. |
| **Classic** | 20:00 | Könnyű alvási fázisban tart, éles ébredést ad két teendő között. |
| **Deep dive** | 30:00 | Mélyebb pihenés; ébredés után előfordulhat rövid kábultság (5 perc után frissítő). |
| **Full cycle** | 90:00 | Teljes alvásciklus a memóriakonszolidáció és a kreativitás támogatására, ha van idő és csend. |

## 4. Meglévő alkalmazások / inspirációk elemzése
| Megnézett app / megoldás | Ami jól működik benne | Amit egyszerűbben / másként akartam |
| --- | --- | --- |
| gyári telefonos időzítő | gyors, mindenki ismeri | nincs magyarázat az időtartamok hatásáról |
| Effective Napping – Nap Timer | Sok szundi típus | nem elég letisztult/nyugodt látvány, ébresztés nem működik |

## 5. Főbb tervezési szempontok
- **Előre beállított gombok kézi görgetés helyett:** 4 egyértelmű választás a nyitólapon (`Espresso`, `Classic`, `Deep dive`, `Full cycle`).
- **Tájékoztatás minden időzítőnél:** rövid magyarázó szöveg segít kiválasztani az idözítő típusát.
- **Nyugtató vizuális világ:** halvány levendulalila háttér, jól olvasható sötét szöveg és az ébresztőórában alvó macska ikonja.
- **Szokáskövetés előkészítése:** külön `History` nézet a későbbi pihenési előzmények naplózásához.