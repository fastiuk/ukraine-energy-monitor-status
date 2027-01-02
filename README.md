# Стан джерел графіків відключень

Telegram-бот [@grafik_ua_bot](https://t.me/grafik_ua_bot) із сервера в Україні опитує джерела
графіків кожного оператора кожні кілька хвилин і публікує тут, що бачить: щойно стан змінюється і
щонайменше щогодини. Звідси бейджі для [ukraine-energy-monitor](https://github.com/fastiuk/ukraine-energy-monitor).
Стан на **02.01.2027 18:53** (Київ).

**Джерело офіційне:** ✅ — сайт, API чи Telegram-канал самого оператора (на який веде його сайт),
❌ — неофіційне дзеркало. **Джерело:** звідки береться графік, з посиланням, де адреса незмінна;
«резерв» — запасні джерела по черзі. **Стан** стає «не працює», коли жодне джерело не відповідає
~30 хв (тоді ж бот пише адміну); **Відповідь джерел** — що кожне відповіло востаннє, тож там може
бути разова помилка й при «працює».

| Область | Оператор | Стан | Джерело офіційне | Джерело | Відповідь джерел |
|---|---|---|---|---|---|
| м. Київ | ДТЕК Київські електромережі | працює | ✅ · резерв ❌ | [API](https://app.yasno.ua/api/blackout-service/public/shutdowns/regions/25/dsos/902/planned-outages) · резерв: [неофіційне дзеркало](https://github.com/uapowerguardkit/outage-data-ua) | YASNO 25/902: ok \(02.01, 03.01\) |
| АР Крим | — | тимчасово окупована — буде після повернення додому | — | — | Тимчасово окупована територія. Буде доступно після повернення додому 🇺🇦 |
| Київська | ДТЕК Київські регіональні електромережі | працює | ❌ | [неофіційне дзеркало](https://github.com/uapowerguardkit/outage-data-ua) | outage-data-ua kyiv-region: ok \(02.01\) |
| Вінницька | Вінницяобленерго | недоступно | — | — | Вінницяобленерго показує графік лише на своєму сайті disconnection.voe.com.ua, закритому від автоматичних запитів, тож бот не може його отримати. Перевірити свою чергу можна на сайті оператора. |
| Волинська | Волиньобленерго | працює | ✅ | [картинка з сайту](https://api-voe-poweron.inneti.net/api/options?option_key%5B%5D=pw_gpv_image_today&option_key%5B%5D=pw_gpv_image_tomorrow) | Volyn: ok \(02.01\) |
| Дніпропетровська · ДТЕК | ДТЕК Дніпровські електромережі | працює | ✅ · резерв ✅ ❌ | [API](https://app.yasno.ua/api/blackout-service/public/shutdowns/regions/3/dsos/301/planned-outages) · резерв: [сторінка сайту](https://www.dtek-dnem.com.ua/ua/shutdowns), [неофіційне дзеркало](https://github.com/uapowerguardkit/outage-data-ua) | YASNO 3/301: ok \(02.01\) |
| Дніпропетровська · ЦЕК | Центральна енергетична компанія \(ЦЕК\) | працює | ✅ · резерв ✅ ❌ | [API](https://app.yasno.ua/api/blackout-service/public/shutdowns/regions/3/dsos/303/planned-outages) · резерв: [сторінка сайту](https://www.dtek-dnem.com.ua/ua/shutdowns), [неофіційне дзеркало](https://github.com/uapowerguardkit/outage-data-ua) | YASNO 3/303: ok \(02.01\) |
| Донецька | ДТЕК Донецькі електромережі | не публікує | — | — | Оператор не публікує графіків погодинних відключень. |
| Житомирська | Житомиробленерго | працює | ✅ · резерв ❌ | [сторінка сайту](https://www.ztoe.com.ua/unhooking-search.php) · резерв: [неофіційне дзеркало](https://github.com/uapowerguardkit/outage-data-ua) | Zhytomyr: ok \(02.01\) |
| Закарпатська | Закарпаттяобленерго | працює | ✅ | [картинка з сайту](https://api-outage-zakarpat-energy.inneti.net/api/options?option_key%5B%5D=pw_gpv_image_today&option_key%5B%5D=pw_gpv_image_tomorrow) | Zakarpattia: ok \(nothing published\) |
| Запорізька | Запоріжжяобленерго | працює | ✅ | [сторінка сайту](https://www.zoe.com.ua/outage/) | Zaporizhzhia: ok \(02.01\) |
| Івано-Франківська | Прикарпаттяобленерго | працює | ✅ | [API](https://be-svitlo.oe.if.ua/schedule-by-queue?queue=1.1) | Prykarpattia: ok \(nothing published\) |
| Кіровоградська | Кіровоградобленерго | працює | ✅ · резерв ✅ | [Telegram-канал](https://t.me/s/SvitloKropyvnytskyiMisto) · резерв: [Telegram-канал](https://t.me/s/SvitloOleksandriyskohoRaionu) | Telegram SvitloKropyvnytskyiMisto: ok \(02.01\) |
| Луганська | Луганське енергетичне об'єднання | не публікує | — | — | Оператор не публікує графіків погодинних відключень. |
| Львівська | Львівобленерго | працює | ✅ | [API](https://api.loe.lviv.ua/api/menus?page=1&type=photo-grafic) | Loe: ok \(nothing published\) |
| Миколаївська | Миколаївобленерго | працює | ✅ | [API](https://off.energy.mk.ua/api/v2/schedule/active) | Mykolaiv: ok \(02.01\) |
| Одеська | ДТЕК Одеські електромережі | працює | ✅ · резерв ❌ | [сторінка сайту](https://www.dtek-oem.com.ua/ua/shutdowns) · резерв: [неофіційне дзеркало](https://github.com/uapowerguardkit/outage-data-ua) | DTEK OEM: ok \(nothing published\); outage-data-ua odesa: error \(outage-data-ua: the mirror stopped on 2026-12-30\) |
| Полтавська | Полтаваобленерго | працює | ✅ | [сторінка сайту](https://www.poe.pl.ua/disconnection/power-outages/) | Poltava: ok \(02.01\) |
| Рівненська | Рівнеобленерго | працює | ✅ | [сторінка сайту](https://www.roe.vsei.ua/disconnections) | Rivne: ok \(nothing published\) |
| Сумська | Сумиобленерго | працює | ✅ | [картинка з сайту](https://www.soe.com.ua/press-service/news) | SumyNews: ok \(02.01\) |
| Тернопільська | Тернопільобленерго | працює | ✅ | [API](https://poweron.toe.com.ua) | Ternopil: ok \(nothing published\) |
| Харківська | Харківобленерго | працює | ✅ · резерв ✅ | [Telegram-канал](https://t.me/s/kharkivenergy) · резерв: [сторінка сайту](https://oblenergo.kharkiv.ua/uk/rss.xml) | Telegram kharkivenergy: ok \(02.01\) |
| Херсонська | Херсонобленерго | недоступно | — | — | Херсонобленерго не публікує графіків відкрито — лише в особистому кабінеті. |
| Хмельницька | Хмельницькобленерго | працює | ✅ | [сторінка сайту](https://hoe.com.ua/post/novini-kompaniji) | Khmelnytskyi: ok \(nothing published\) |
| Черкаська | Черкасиобленерго | працює | ✅ | [API](https://www.cherkasyoblenergo.com/api/v1/posts/main?lang=uk&limit=200) | Cherkasy: ok \(02.01\) |
| Чернівецька | Чернівціобленерго | працює | ✅ | [сторінка сайту](https://oblenergo.cv.ua/shutdowns/) | Chernivtsi: ok \(nothing published\) |
| Чернігівська | Чернігівобленерго | працює | ✅ | [Telegram-канал](https://t.me/s/chernigivoblenergo) | Chernihiv: ok \(02.01\) |
| м. Севастополь | — | тимчасово окупована — буде після повернення додому | — | — | Тимчасово окупована територія. Буде доступно після повернення додому 🇺🇦 |

Машиночитно: [`summary.json`](summary.json). Бейдж кожного оператора — `<оператор>.svg`, а також
`<оператор>.json` у форматі [shields.io endpoint](https://shields.io/badges/endpoint-badge).
