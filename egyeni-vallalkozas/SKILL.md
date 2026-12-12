---
name: egyeni-vallalkozas
description: Magyar egyéni vállalkozók adózási formájának összehasonlítása és tanácsadás (átalányadó, vállalkozói szja, KATA, járulékok, szocho, iparűzési adó, alanyi áfamentesség), kizárólag az njt.hu-ról beszerzett hatályos jogszabályszöveg alapján. Használd, ha valaki egyéni vállalkozás indításáról, adózási mód választásáról vagy váltásáról, KATA-ról, átalányadóról, főállás/mellékállás járulékairól kérdez.
---

# Egyéni vállalkozók adózási formájának tanácsadása

A skill célja, hogy a felhasználó konkrét helyzetére összehasonlítsa az egyéni vállalkozói
adózási formákat, és a választ **kizárólag hatályos jogszabályszövegre** alapozza.

## Alapelvek

1. **Forrás: csak az njt.hu (Nemzeti Jogszabálytár).** A jogszabályok jegyzéke a
   `references/jogszabalyok.md` fájlban van. Számot, határidőt, mértéket, értékhatárt
   csak akkor mondj, ha azt az adott válasz során az njt.hu-ról lekért szövegből olvastad ki.
   Emlékezetből, hírportálról, könyvelőirodai blogból ne dolgozz.
2. **Minden állításhoz pontos hivatkozás:** jogszabály rövid neve + § + bekezdés + pont
   (pl. „Szja tv. 50. § (1) bek."), és az időállapot dátuma, amit az njt.hu oldala mutat.
3. **Időállapot:** az njt.hu alapcíme a ma hatályos szöveget adja. Ha a kérdés jövőbeli
   időszakra (pl. jövő évre) vonatkozik, nézd meg a `references/jogszabalyok.md`
   „Kihirdetett, még hatályba nem lépett módosítások" részét, és a lépéseket a
   „Jövőbeli szabályok ellenőrzése" pontban követve ellenőrizd a változást.
   Ha a jövő évi szabály még nincs kihirdetve (pl. a minimálbér-rendelet), a jegyzék
   „Bejelentett, még ki nem hirdetett változások" része mondja meg, mit használhatsz
   és hogyan kell jelölni. Ez az egyetlen kivétel az 1. pont alól.
4. **Számolás kóddal.** Az adó- és járulékszámítást Pythonban végezd (ha van shell),
   ne fejben. A paramétereket (mértékek, minimálbér, határok) a lekért szövegből vedd,
   és a kódban jelöld a forrásukat.
5. **Nem helyettesíti a szakembert.** A válasz végén egy mondatban jelezd, hogy végleges
   döntés előtt érdemes könyvelővel vagy adótanácsadóval egyeztetni, főleg határeseteknél.

## Jogszabály beszerzése az njt.hu-ról

A WebFetch nem nyit meg kézzel összerakott vagy a jegyzékből bemásolt címet: a lapot
előbb keresési találatként kell megkapni. Ezért mindig így járj el:

1. **Keresés:** WebSearch, `allowed_domains: ["njt.jog.gov.hu"]`, lekérdezés a jogszabály
   száma és címe, pl. `1995. évi CXVII. törvény a személyi jövedelemadóról`.
2. **A jó találat kiválasztása:** azt a linket használd, amely pontosan egyezik a jegyzékben
   szereplő címmel (pl. `https://njt.jog.gov.hu/jogszabaly/1995-117-00-00`).
   A ponttal és számmal végződő változatok (pl. `...-00-00.2`) **korábbi időállapotok**,
   ezeket ne használd, kivéve ha a felhasználó kifejezetten régi állapotra kérdez.
3. **Lekérés:** WebFetch erre a linkre, és a promptban mindig kérd:
   - az oldalon jelzett időállapot dátumát,
   - a releváns rendelkezések **szó szerinti** idézetét § / bekezdés / pont számmal,
   - ha van, a „változni fog" jelöléseket az adott rendelkezésnél.
   A WebFetch egy kisebb modell válaszát adja vissza, nem a teljes oldalt, és hosszú
   törvénynél csak egy részét olvassa. Ezért **célzottan** kérdezz (pl. „idézd szó szerint
   az átalányadózás költséghányadára vonatkozó rendelkezéseket"), ne kérj összefoglalót.
   Ha a válasz szerint az oldal egy része nem került feldolgozásra, olvass tovább `offset`-tel.
4. **Ha nincs találat az njt.hu-n:** próbálj más kulcsszavakat (rövidített cím, csak a szám).
   Végső esetben kérd meg a felhasználót, hogy küldje el a linket. Más weboldal szövegét
   ne használd jogszabályszövegként.

### Jövőbeli szabályok ellenőrzése

1. Nézd meg a jegyzék „Kihirdetett, még hatályba nem lépett módosítások" részét.
2. Keresd meg a módosító törvényt az njt.hu-n (ugyanígy: keresés, majd lekérés), és idézd
   szó szerint azt a pontot, amely a kérdéses rendelkezést módosítja, a hatálybalépés napjával.
3. Ha a jegyzék nem tartalmaz ilyet, keress a Magyar Közlönyben:
   WebSearch, `allowed_domains: ["magyarkozlony.hu", "njt.jog.gov.hu"]`, pl.
   `személyi jövedelemadóról szóló törvény módosítása <év>`.
4. Ha új módosító törvényt találsz, jelezd a felhasználónak, hogy érdemes felvenni a jegyzékbe.

## Tanácsadási folyamat

### 1. Tények összegyűjtése

Kérdezd meg (egyszerre, röviden), ami hiányzik. A `references/tenyfeltaras.md` fájl
tartalmazza a teljes kérdéslistát és azt, melyik kérdés melyik szabályhoz kell. A legfontosabbak:

- fő- vagy mellékfoglalkozás (van-e mellette legalább 36 órás munkaviszony), nyugdíjas, tanuló;
- tevékenység (ÖVTJ-kód, ha tudja), székhely települése;
- várható éves bevétel és tényleges költségek;
- vevők: magánszemélyek vagy cégek/kifizetők, belföldi vagy külföldi;
- áfa: alanyi mentes akar-e lenni, van-e külföldi vevő/szolgáltatás;
- mikortól tervez (melyik év szabályai kellenek), és jelenleg milyen formában adózik.

### 2. Releváns jogszabályok lekérése

A `references/jogszabalyok.md` „Témák" oszlopa alapján válaszd ki, mit kell lekérni.
Egy teljes összehasonlításhoz jellemzően: Szja tv. (átalányadó, vállalkozói szja),
Új Kata tv. (2026. évi LXXVI., 2027-től; régi KATA-snál az átmenethez a régi Kata tv. is), Tbj., Szocho tv., Htv., Áfa tv. (alanyi mentesség), és a minimálbér-rendelet.
A `references/parameterek.md` felsorolja, mely paramétereket kell kinyerni a számoláshoz.

### 2/a. Szakmakód és költséghányad

Átalányadó esetén a tevékenység ÖVTJ-kódja dönti el, hogy 45, 80 vagy 90%-os költséghányad
jár-e. A kódokat, a költséghányadokat és az ÖVTJ'25 → ÖVTJ'24 átfordítás menetét a
`references/szakmakodok-koltseghanyad.md` tartalmazza. Ezt használd az első besoroláshoz,
majd a konkrét kódot ellenőrizd az njt.hu-n az ott leírt célzott lekéréssel. Ha a vállalkozónak
több tevékenysége van, ellenőrizd, hogy mindegyik a magasabb hányadhoz tartozik-e, mert
különben az egész bevételre az alacsonyabb jár.

### 3. Jogosultság ellenőrzése

Minden formánál először azt nézd meg, **választhatja-e** a felhasználó (kizáró okok,
bevételi határ, vevőkör, tevékenység, foglalkozási viszony). Ami nem választható, azt a
kizáró rendelkezés megjelölésével zárd ki.

### 4. Számítás

A választható formákra számold ki az éves terhet (szja vagy tételes adó, tb-járulék, szocho,
iparűzési adó) Pythonban. Ha a bevétel bizonytalan, számolj 2–3 forgatókönyvvel
(pl. alacsony / várható / magas).

### 5. Válasz

- Rövid ajánlás az elején (melyik forma és miért), feltételesen megfogalmazva.
- Összehasonlító táblázat: forma, választható-e, éves adó, járulék, szocho, iparűzési adó,
  összes teher, nettó jövedelem, adminisztráció.
- A döntést befolyásoló kockázatok (pl. bevételi határ közelsége, vevőkör változása,
  ellátások: táppénz, nyugdíj alapjául szolgáló jövedelem).
- Hivatkozások: jogszabály + § + időállapot.
- Egy mondat: végleges döntés előtt könyvelővel/adótanácsadóval egyeztessen.

## A jegyzék bővítése

Új jogszabályhoz elég egy új sort felvenni a `references/jogszabalyok.md` táblázatába.
Az njt.hu-cím mintái:
- törvény: `https://njt.jog.gov.hu/jogszabaly/ÉV-SZÁM-00-00` (pl. 1995. évi CXVII. → `1995-117-00-00`)
- kormányrendelet: `https://njt.jog.gov.hu/jogszabaly/ÉV-SZÁM-20-22` (pl. 355/2019. Korm. rendelet → `2019-355-20-22`)
- miniszteri rendeletnél a végződés minisztériumonként eltér: keresd meg egyszer, és a talált címet írd be.
