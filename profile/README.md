# Formalized-UA-Law

Числа з українських законів, перевірені в Lean 4. Кожен репозиторій бере число, уже написане в офіційному тексті, і доводить про нього властивості ядром Lean, без Mathlib і без власних аксіом.

Це не юридична консультація і не тлумачення закону. Теорема фіксує властивість формулювання; чи є вона дефектом, вирішують юристи й законодавець.

## Три шари

| Шар | Репозиторій | Що в ньому |
| --- | --- | --- |
| Корпус | [source-of-truth](https://github.com/Formalized-UA-Law/source-of-truth) | Знімок офіційних текстів актів України з відкритих даних Верховної Ради |
| Каркас | [skeleton](https://github.com/Formalized-UA-Law/skeleton) | Нормативний каркас десяти актів: статті, посилання, перевірка в Lean 4 |
| Зрізи | тридцять один репозиторій нижче | Арифметика окремих норм над корпусом і каркасом |

Кожен зріз незалежний: він фіксує коміт корпусу й коміт каркаса, повторно розбирає текст і звіряє його зі збереженими даними. Спільного пакета між зрізами немає.

## Зрізи

| Репозиторій | Акт | Що формалізовано |
| --- | --- | --- |
| [kpk-deadlines](https://github.com/Formalized-UA-Law/kpk-deadlines) | КПК | Строки: години і дні, які вже написані числом |
| [tspk-deadlines](https://github.com/Formalized-UA-Law/tspk-deadlines) | ЦПК | Строки: години і дні, які вже написані числом |
| [kas-deadlines](https://github.com/Formalized-UA-Law/kas-deadlines) | КАС | Строки: години і дні, які вже написані числом |
| [civil-limitation](https://github.com/Formalized-UA-Law/civil-limitation) | ЦК | Позовна давність: роки і місяці, які вже написані числом |
| [civil-succession](https://github.com/Formalized-UA-Law/civil-succession) | ЦК | Спадкування за законом: черги і частки як функції |
| [family-alimony](https://github.com/Formalized-UA-Law/family-alimony) | СК | Частки аліментів (чверть, третина, половина заробітку) проти підлоги і стелі в прожиткових мінімумах; пеня статті 196 |
| [kupap-fines](https://github.com/Formalized-UA-Law/kupap-fines) | КУпАП | Штрафи в неоподатковуваних мінімумах: точні межі |
| [criminal-sanctions](https://github.com/Formalized-UA-Law/criminal-sanctions) | КК | Санкції: строки позбавлення волі і штрафи в мінімумах |
| [criminal-community](https://github.com/Formalized-UA-Law/criminal-community) | КК | Громадські роботи: строки в годинах |
| [criminal-restriction](https://github.com/Formalized-UA-Law/criminal-restriction) | КК | Обмеження волі: строки в роках |
| [criminal-rights](https://github.com/Formalized-UA-Law/criminal-rights) | КК | Позбавлення права: строки в роках |
| [criminal-probation](https://github.com/Formalized-UA-Law/criminal-probation) | КК | Пробаційний нагляд: строки в роках |
| [criminal-conversion](https://github.com/Formalized-UA-Law/criminal-conversion) | КК | Співвідношення видів покарань за статтею 72, перевірені на узгодженість, і складання за статтями 70–71 |
| [theft-thresholds](https://github.com/Formalized-UA-Law/theft-thresholds) | КУпАП, КК | Пороги вартості: усі умови в мінімумах, стики меж і перевірені поправки |
| [procedure-thresholds](https://github.com/Formalized-UA-Law/procedure-thresholds) | ЦПК, КАС, КПК | Пороги в прожиткових мінімумах: умови, зіставлення пар і дужки статті 180 КПК |
| [kupap-replacement](https://github.com/Formalized-UA-Law/kupap-replacement) | КУпАП | Заміна невідбутих громадських і виправних робіт штрафом або арештом, зіставлена зі штрафами санкцій |
| [kupap-limits](https://github.com/Formalized-UA-Law/kupap-limits) | КУпАП | Межі стягнень статей 30–32-1 проти кожної санкції; строки статті 38 проти підвідомчості |
| [criminal-gravity](https://github.com/Formalized-UA-Law/criminal-gravity) | КК | Тяжкість за статтею 12, давність і судимість; санкції, що починаються зі штрафу |
| [criminal-fine-replacement](https://github.com/Formalized-UA-Law/criminal-fine-replacement) | КК | Заміна несплаченого штрафу громадськими й виправними роботами або позбавленням волі |
| [criminal-caps](https://github.com/Formalized-UA-Law/criminal-caps) | КК | Частки статей 68 і 69-1 та стелі для неповнолітніх проти найнижчого строку санкції |
| [criminal-release](https://github.com/Formalized-UA-Law/criminal-release) | КК | Частки умовно-дострокового звільнення і заміни покарання; корупційні правопорушення за приміткою до статті 45 |
| [family-references](https://github.com/Formalized-UA-Law/family-references) | СК | Внутрішні посилання: стаття 136 → виключена стаття 127; два переліки статей зі строками |
| [kpk-references](https://github.com/Formalized-UA-Law/kpk-references) | КПК | Внутрішні посилання: шість посилань на частину третю статті 545, посилання на неіснуючі частини й пункти; три години проти 72 і 24 у статті 298-2 |
| [labor-references](https://github.com/Formalized-UA-Law/labor-references) | КЗпП | Внутрішні посилання: неперенумеровані частини статті 179, статті 37 і 49-3, два пункти 13 у статті 40 |
| [civil-references](https://github.com/Formalized-UA-Law/civil-references) | ЦК | Внутрішні посилання: виключені статті 147 і 1100, частини статті 153 |
| [kas-references](https://github.com/Formalized-UA-Law/kas-references) | КАС | Внутрішні посилання і парні норми: стаття 270 проти статей 282 і 283-2, переліки статей 283 і 371, винятки статей 20 і 22 |
| [tspk-references](https://github.com/Formalized-UA-Law/tspk-references) | ЦПК | Внутрішні посилання: частини статей 152 і 141, підстави відмови у видачі судового наказу без наслідку |
| [land-references](https://github.com/Formalized-UA-Law/land-references) | ЗК | Внутрішні посилання на абзаци після змін; оренда на п’ять років проти мінімуму в сім; ставок рівно в 3 гектари |
| [constitution-thresholds](https://github.com/Formalized-UA-Law/constitution-thresholds) | Конституція | Пороги голосування в голосах (150, 225, 226, 300, 338), склад Вищої ради правосуддя і Конституційного Суду, умови референдуму |
| [criminal-references](https://github.com/Formalized-UA-Law/criminal-references) | КК | Внутрішні посилання: 745 посилань, розбіжностей немає |
| [kupap-references](https://github.com/Formalized-UA-Law/kupap-references) | КУпАП | Внутрішні посилання: стаття 255 → виключені статті 186-2 і 186-4 |

## Що означає «перевірено»

- Lean 4.36.0, без Mathlib. У джерелах немає `sorry`, `admit`, `native_decide` і власних аксіом; дозволені лише `propext`, `Classical.choice` і `Quot.sound`.
- У каркасі й у кожному зрізі `tools/verify.py` після `lake build` друкує аксіоми кожної теореми і звіряє дані зі свіжим розбором тексту.
- Lean доводить властивості вже зібраних списків і функцій. Зв'язок із текстом Ради тримає Python: хеш офіційного HTML, коміт корпусу й повторний розбір. Рівність довжини списку через `rfl` не є звірянням із текстом Ради.
- У ядро входить лише число, уже написане в тексті, у тій одиниці, яку ядро порівнює. Офіційні прогалини нумерації статей не заповнюються.
