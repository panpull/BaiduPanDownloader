# Baidu Netdisk magyarul: puska a megosztási oldal minden mezőjéhez és gombjához

A `pan.baidu.com` megosztási oldala csak kínaiul létezik. Ezzel a puskával a helyük alapján igazodhat el: hol van az egyes elem, mire való, és szüksége van-e rá. Az oldalt úgy írja le, ahogyan 2026. október 31-én láttuk.

Tipp: a böngésző fordító funkciója a hosszú szövegeket jól lefordítja, az egyszavas gombokat viszont gyakran elrontja. A hely megbízhatóbb.

## 1. képernyő: a zár

Ezt a képernyőt csak akkor látja, ha a megosztáshoz hozzáférési kód tartozik.

| Hol | Mi ez | Szüksége van rá? |
| --- | --- | --- |
| Középen, egyetlen szövegmező | Mező a 4 karakteres kódhoz | Igen |
| Kék gomb a mező alatt | Megnyitja a megosztást | Igen |
| Plusz mező egy torzított kép mellett | Captcha: írja be a látott karaktereket | Csak ha megjelenik |
| Kis link a megosztó neve mellett | Ismerősnek jelölés a megosztónál | Nem |

A kódban mindegy, hogy kis- vagy nagybetűt ír. Elveszett a kód? Olvassa el: [Hozzáférési kód](extraction-code.md).

## 2. képernyő: a fájlok

| Hol | Mi ez | Szüksége van rá? |
| --- | --- | --- |
| Fejléc sor | A megosztás címe, a megosztás dátuma, a lejárat dátuma vagy „soha nem jár le” | Hasznos, hogy lássa, meddig él a link |
| A fejléctől jobbra | Feliratkozás, megnyitás másik eszközön, bejelentés | Nem |
| Fő terület | Fájlok és mappák, mindegyik dátummal és jelölőnégyzettel | Hogy lássa, mi van benne |
| A lista feletti sor | Útvonal vissza a szülőmappába | Ha egy mappán belül van |
| Alul, kék gomb | A bejelölt elemek másolása a saját Baidu-tárhelyére | Baidu-bejelentkezés kell hozzá |
| Alul, mellette halvány gomb | A bejelölt elemek letöltése | Baidu-bejelentkezés kell hozzá, és gyakran az asztali alkalmazás is |
| Jobb felső sarok | Bejelentkezés, regisztráció, az asztali alkalmazás letöltése, tagsági ajánlatok | Csak Baidu-fiókkal |

## Meddig jut fiók nélkül

| Művelet | Baidu-fiók nélkül |
| --- | --- |
| A link megnyitása | Működik |
| A kód megadása | Működik |
| Fájlok és mappák böngészése | Működik |
| Mentés a saját tárhelyre | Letiltva: bejelentkezés kell |
| Letöltés | Letiltva: bejelentkezés, aztán többnyire az asztali alkalmazás, aztán az ingyenes fiók lassú sebessége |

Az oldal tehát engedi nézni a fájlokat, de elvinni nem. Ha külföldről regisztrálna, lásd: [Nincs kínai telefonszáma?](sign-up-phone-number.md)

## A rövidebb út

A kínai oldallal nem is kell foglalkoznia. Másolja be a linket a [PanPullba](https://panpull.com/hu?utm_source=github&utm_medium=tutorial#link-checker): az Ön nyelvén mutatja meg, hány fájl van a megosztásban, mekkora az összméretük, és mennyibe kerül a letöltés. Ezután a böngészőben letöltheti őket.

Részletesebben a PanPull blogján: [Baidu Netdisk kínai nyelvtudás nélkül: így használja a megosztási oldalt](https://panpull.com/hu/blog/baidu-netdisk-in-english?utm_source=github&utm_medium=tutorial) · [pan.baidu.com/s/ és /share/init linkek: miért kér bejelentkezést a Baidu](https://panpull.com/hu/blog/pan-baidu-com-s-link-login-required?utm_source=github&utm_medium=tutorial) · [Működik még a yun.baidu.com? Baidu Cloud- és Baidu Wangpan-linkek — kérdések és válaszok](https://panpull.com/hu/blog/yun-baidu-com-baidu-cloud-old-links?utm_source=github&utm_medium=tutorial).

---

**Van egy Baidu-linkje? [Ellenőrizze a PanPullon](https://panpull.com/hu?utm_source=github&utm_medium=tutorial#link-checker)**, és előbb nézze meg a méretet és az árat. 150 MB-ig ingyenes.

[Az összes útmutató](README.md) · [Más nyelvek](../README.md#languages)
