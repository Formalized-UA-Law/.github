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
| [family-references](https://github.com/Formalized-UA-Law/family-references) | СК | Посилання на виключену статтю 127; переліки статті 20 і пункту 2-1; стаття 38 без статті 30; дозвіл без заборони у статті 26; позов дитини з повноліття проти 14 років |
| [kpk-references](https://github.com/Formalized-UA-Law/kpk-references) | КПК | Шість посилань на частину третю статті 545, неіснуючі частини й пункти; три години проти 72 і 24 у статті 298-2; військові статті у статті 216 |
| [labor-references](https://github.com/Formalized-UA-Law/labor-references) | КЗпП | Неперенумеровані частини статті 179, статті 37 і 49-3, два пункти 13; надурочні роботи у статтях 62, 64 і 63, 220 |
| [civil-references](https://github.com/Formalized-UA-Law/civil-references) | ЦК | Виключені статті 147 і 1100, частини статті 153; стаття 1277 → стаття 1231 замість 1281; потерпілий, який не працював, у статтях 1195 і 1197 |
| [kas-references](https://github.com/Formalized-UA-Law/kas-references) | КАС | Стаття 270 проти статей 282 і 283-2; переліки негайного виконання; колегія з трьох проти п’яти суддів; строк перегляду лише для учасників; абзаци статті 289-6 |
| [tspk-references](https://github.com/Formalized-UA-Law/tspk-references) | ЦПК | Частини статей 152, 141, 187, 212; пункт 7 статті 165 без наслідку; непідсудність названо двічі; адвокат у статтях 293 і 341 |
| [land-references](https://github.com/Formalized-UA-Law/land-references) | ЗК | Зсунуті посилання на абзаци; оренда 5 років проти мінімуму 7; розстрочення і ціна пункту 6-1 проти статті 128; ставок рівно в 3 гектари; прикордонна смуга |
| [constitution-thresholds](https://github.com/Formalized-UA-Law/constitution-thresholds) | Конституція | Пороги в голосах (150, 225, 226, 300, 338), склад Вищої ради правосуддя і Конституційного Суду, референдум, вік судді, строк і вибори, слідча комісія в імпічменті |
| [criminal-references](https://github.com/Formalized-UA-Law/criminal-references) | КК | Посилання чисті; арешт поза військовим розділом, два пороги для статті 232-2, статті 96-9 і 22, штраф за угодою у статті 53, конфіскація у статтях 436-1 і 436-2, м’якші кваліфіковані частини статей 232-3, 248, 421, терміни поза визначеннями (статті 369-2, 258-1, 399), примітка до статті 201-2 |
| [kupap-references](https://github.com/Formalized-UA-Law/kupap-references) | КУпАП | Виключені статті у статтях 255, 221, 235-1; стаття 173-3 і частина третя статті 154 без органу; статті й частини у двох органів (44, 89, 189-1, 181-1, 183, 104-1, 182, 152-1, 166-6, 116-2); стягнення статей 172-1-2 і 108 поза повноваженнями органу; резервісти розвідки; доба проти трьох діб; статті 300-1 і 300-2; стаття 132-2; протоколи за статтями 255 і 258; м’якші повторні порушення |

## Що означає «перевірено»

- Lean 4.36.0, без Mathlib. У джерелах немає `sorry`, `admit`, `native_decide` і власних аксіом; дозволені лише `propext`, `Classical.choice` і `Quot.sound`.
- У каркасі й у кожному зрізі `tools/verify.py` після `lake build` друкує аксіоми кожної теореми і звіряє дані зі свіжим розбором тексту.
- Lean доводить властивості вже зібраних списків і функцій. Зв'язок із текстом Ради тримає Python: хеш офіційного HTML, коміт корпусу й повторний розбір. Рівність довжини списку через `rfl` не є звірянням із текстом Ради.
- У ядро входить лише число, уже написане в тексті, у тій одиниці, яку ядро порівнює. Офіційні прогалини нумерації статей не заповнюються.
