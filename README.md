# Лаб 16 — Эцсийн нэгтгэсэн даалгавар

**Овог нэр:** А. Наранзул  
**Оюутны код:** B222270823  
**Хичээл:** F.CSA313 — Программ хангамжийн чанарын баталгаа ба тест (2026)  
**GitHub:** https://github.com/naranzul04/lab16-sqat

Кино театрын тасалбарын үнэ (`TicketPricing`). Спецификаци нь `TicketPricing.java`-гийн Javadoc. Тест дизайны хүснэгт: [test-design.md](test-design.md).

## Орчин

Төслийн зам кирилл үсэгтэй тул JaCoCo `jacoco.exec` нээж чаддаггүй. `subst L:` нь ASCII зам өгсөн. Доорх гаралт `results/versions.txt`-тэй ижил.

```text
openjdk version "17.0.16" 2025-07-15
OpenJDK Runtime Environment Temurin-17.0.16+8 (build 17.0.16+8)
OpenJDK 64-Bit Server VM Temurin-17.0.16+8 (build 17.0.16+8, mixed mode, sharing)
Apache Maven 3.9.16 (2bdd9fddda4b155ebf8000e807eb73fd829a51d5)
Maven home: C:\ProgramData\chocolatey\lib\maven\apache-maven-3.9.16
Java version: 17.0.16, vendor: Eclipse Adoptium, runtime: C:\Program Files\Eclipse Adoptium\jdk-17.0.16.8-hotspot
Default locale: en_US, platform encoding: Cp1252
OS name: "windows 11", version: "10.0", arch: "amd64", family: "windows"
```

## Алдааны хүснэгт

Унасан тестийн тоо 15. Үндсэн алдаа 3. Нэг мөр хэд хэдэн тестийг унагаасан. Мөрийн дугаар нь засвараас өмнөх `TicketPricing.java`.

| Алдаа № | Мөр/код | Спецификаци юу гэдэг | Тест яаж барив | Төрөл |
|---|---|---|---|---|
| 1 | `basePrice`, мөр 36: `if (age <= 6) return 0` | 6-17 нас хүүхэд, 5000. 0-5 л үнэгүй | `basePriceAtBoundaries` — `expected: <5000> but was: <0>` (нас 6). Мөн `finalPriceAtBoundaries`: `expected: <5000> but was: <0>`, `expected: <6000> but was: <0>`. `results/mvn-test-red.txt` | зааг (off-by-one) |
| 2 | `basePrice`, мөр 42: `if (age > 65) return 4000` | 65-120 нас ахмад, 4000. 65 нь ахмадын эхлэл | `basePriceAtBoundaries` — `expected: <4000> but was: <10000>` (нас 65). `finalPriceAtBoundaries`: `expected: <4000> but was: <10000>`, `expected: <4800> but was: <10500>`, `expected: <3400> but was: <8500>` | зааг (off-by-one) |
| 3 | `finalPrice`, мөр 55: `price = price + price / 20` | weekend үнэн бол суурь дээр 20% нэмнэ. 20% нь `price * 20 / 100`. `/ 20` нь 5% | `finalPriceAtBoundaries` — том хүн, амралт, 1 хүн: `expected: <12000> but was: <10500>`. Хүүхэд: `expected: <6000> but was: <5250>`. Ахмад 70: `expected: <4800> but was: <4200>`. Амралт + бүлэг: `expected: <10200> but was: <8925>`, `expected: <4080> but was: <3570>` | тогтмол (буруу хувь) |

Засвар (зөвхөн `src/main`):

- Алдаа 1: `age <= 6` → `age <= 5`
- Алдаа 2: `age > 65` → `age >= 65`
- Алдаа 3: `price + price / 20` → `price + price * 20 / 100`

`results/mvn-verify-fixed.txt`: 42 тест, Failures 0, JaCoCo coverage check хангагдсан, BUILD SUCCESS.

## PIT

| Үе | Файл | Score |
|---|---|---|
| Starter, эхлэлийн 8 тест | `results/pit-start.txt` | Generated 31 mutations Killed 23 (74%) |
| Заагийн тест + засвар | `results/pit-before.txt` | Generated 32 mutations Killed 32 (100%) |
| Дахин хэмжилт | `results/pit-after.txt` | Generated 32 mutations Killed 32 (100%) |

Эхлэлийн 74% дээр амьд үлдсэн мутантууд голчлон `ConditionalsBoundaryMutator` (7-оос 5 амьд), `MathMutator` (4-өөс 1 амьд), `RemoveConditionalMutator` (тус бүр 1 амьд) байсан. Шугамын хамралт тэр үед аль хэдийн 100% (`results/jacoco-start.csv`: LINE_MISSED = 0).

PR #1-ийн заагийн тестүүд (5/6, 64/65, groupSize 9/10, weekend-ийн яг 12000) эдгээр мутантыг аль хэдийн алсан. `pit-before` дээр амьд мутант үлдээгүй тул шинэ алах тест нэмээгүй. `pit-after` нь тэрхүү 100%-ийг дахин баталгаажуулсан. Generated 31-ээс 32 болсон шалтгаан: 20%-ийн томьёо `* 20 / 100` болсноор Math мутатор нэг нэмэлт мутаци үүсгэсэн, тэр нь бас үхсэн.

## Дүгнэлт

Equivalence partitioning-ээр насыг зургаан ангид, бүлгийг гурван ангид, амралтын өдрийг хоёр ангид хуваасан тул ангийн дундах утга болон заагийг тусад нь төлөвлөсөн. Boundary value analysis нь 5/6 ба 64/65 заагийг тусгайлан авсан бөгөөд `basePrice(6)` болон `basePrice(65)` хоёр off-by-one алдааг барьсан. `finalPrice`-ийн яг тоон шалгалт (12000, 6000, 4800) амралтын нэмэгдлийг 5% биш 20% гэж шаардаж, `price / 20` алдааг барьсан. Эхлэлийн 8 тест ангийн дундаас утга авсан (3, 12, 30, 70) учраас 6 ба 65 насыг огт дуудаагүй, тэдгээр мөр буруу байсан ч ногоон үлдсэн. `weekendCostsMore` зөвхөн үнэ өссөн эсэхийг шалгасан тул 10500 > 10000 биелж, 20%-ийн хэмжээг алдсан. JaCoCo эхлэлд LINE_MISSED = 0 байсан ч гурван алдаа үлдсэн, учир нь хамралт мөр ажилласан эсэхийг л хэмждэг. PIT эхлэлд 31 мутациас 23 (74%) үхсэн, заагийн тестүүдийн дараа 32-оос 32 (100%) болсон. Mutation score нь буруу үр дүнг амьд мутантаар харуулдаг тул хамралтаас өөр асуултад хариулдаг. Бодит ажилд спецификациас тестээ эхэлж бичиж, улаан CI дээр алдааг баримтжуулаад, зөвхөн үндсэн кодыг тусдаа commit-оор засах нь регрессийг хамгаална. Review checklist-ийн зөв байдал, тестийн хүч, процессын ногоон CI-г PR дээр эргэж харвал ижил заагийн алдаа дараагийн өөрчлөлтөөр буцаж орохгүй.

## Results

| Файл | Юу |
|---|---|
| `results/versions.txt` | java, mvn хувилбар |
| `results/mvn-verify-start.txt` | эхлэлийн 8 тест ногоон |
| `results/jacoco-start.csv` | LINE_MISSED = 0 |
| `results/pit-start.txt` | 31 / 23 (74%) |
| `results/mvn-test-red.txt` | заагийн тест, 15 уналт |
| `results/mvn-verify-fixed.txt` | 42 тест ногоон |
| `results/pit-before.txt` | 32 / 32 (100%) |
| `results/pit-after.txt` | 32 / 32 (100%) |

`results/direct-push-rejected.txt` нь ruleset идэвхжсэний дараа `main` руу шууд push хийхэд ирсэн татгалзал: өөрчлөлт pull request-ээр орох ёстой, status check `build` шаардлагатай.
