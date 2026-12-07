# Лабораторна робота №2 — командна робота з Git

Цей звіт описує **мій внесок** у [спільний публічний довідник](https://github.com/StanislavHst/team-devops-handbook) за [умовою лабораторної №2](https://github.com/nromanen/devops-univer-2026/tree/main/labs/lab-02). Код і командні документи залишаються в командному репозиторії; тут наведено посилання на їхні ревізії та процес перевірки.

## Команда і розподіл

У команді працювали [Стас](https://github.com/StanislavHst), [Женя](https://github.com/Bishop-mstr) і [Макс](https://github.com/MaxfeedLeyn). Я відповідав за правила Git, гілки й коміти, хук перевірки повідомлень і автоматичний CHANGELOG. Женя працював зі спільними налаштуваннями редактора та ігноруванням файлів; Макс — із шаблоном README і чек-листом рецензування. Чужі файли не видаються за мій внесок.

## Що зроблено за пунктами

| Пункт | Мій внесок і доказ |
|---|---|
| 1. Репозиторій і правила | Створив основу довідника: склад команди, структуру та [CODEOWNERS](https://github.com/StanislavHst/team-devops-handbook/blob/e9ec0e538aef9f6e80c54c592b7c393910779654/.github/CODEOWNERS) у [PR #1](https://github.com/StanislavHst/team-devops-handbook/pull/1). У [PR #2](https://github.com/StanislavHst/team-devops-handbook/pull/2) додав опис і [знімок ruleset](https://github.com/StanislavHst/team-devops-handbook/blob/e9ec0e538aef9f6e80c54c592b7c393910779654/assets/ruleset-main.jpg). На час перевірки активний `Protect main` вимагає PR, **2 схвалення**, CODEOWNERS review, скидає застарілі схвалення, не має bypass, забороняє force push і видалення `main`; злиття — squash. |
| 2. Власний розділ довідника | Написав [docs/branching.md](https://github.com/StanislavHst/team-devops-handbook/blob/e9ec0e538aef9f6e80c54c592b7c393910779654/docs/branching.md): назви гілок, Conventional Commits, підготовка коміту, PR, рецензування, squash і перевірка історії. Доказ — [PR #2](https://github.com/StanislavHst/team-devops-handbook/pull/2). |
| 3. Pull request і review | Мої злиті [#1](https://github.com/StanislavHst/team-devops-handbook/pull/1), [#2](https://github.com/StanislavHst/team-devops-handbook/pull/2), [#3](https://github.com/StanislavHst/team-devops-handbook/pull/3), [#8](https://github.com/StanislavHst/team-devops-handbook/pull/8), [#9](https://github.com/StanislavHst/team-devops-handbook/pull/9) показують роботу у власних гілках. Я залишив змістове `Request changes` і потім схвалив [PR #5](https://github.com/StanislavHst/team-devops-handbook/pull/5) після окремого виправлення. Також рецензував [PR #6](https://github.com/StanislavHst/team-devops-handbook/pull/6) і схвалив [PR #7](https://github.com/StanislavHst/team-devops-handbook/pull/7). У #6 я вказав на різні версії `curl`; у видимій історії окремого fix-коміту для цього зауваження немає, тому не називаю його виправленим. |
| 4. Конфлікт | Незалежно підготував `.editorconfig` і в [PR #8](https://github.com/StanislavHst/team-devops-handbook/pull/8) зіткнувся з add/add-конфліктом після злиття версії Жені. Показав **синтаксично правильне, але семантично помилкове** вирішення у [ca857a3](https://github.com/StanislavHst/team-devops-handbook/commit/ca857a3c6d1f7271c4b1a1cc425155fce87f4350): для `[*.sh]` залишилося `indent_size = 4`. Окремий [742321e](https://github.com/StanislavHst/team-devops-handbook/commit/742321ef1565dcf2162978cc2fa0cd643daa2e21) повернув обрані мною 2 пробіли й зберіг інші правила. Наслідок помилки — shell-файли форматувалися б не за погодженим правилом, хоча парсер EditorConfig не скаржився б. |
| 5. Історія і хук | Через [PR #3](https://github.com/StanislavHst/team-devops-handbook/pull/3) додав [версіонований `commit-msg` hook](https://github.com/StanislavHst/team-devops-handbook/blob/e9ec0e538aef9f6e80c54c592b7c393910779654/.githooks/commit-msg), [installer](https://github.com/StanislavHst/team-devops-handbook/blob/e9ec0e538aef9f6e80c54c592b7c393910779654/scripts/install-hooks.ps1) і [його перевірку](https://github.com/StanislavHst/team-devops-handbook/blob/e9ec0e538aef9f6e80c54c592b7c393910779654/scripts/test-commit-msg.ps1). У чистому клоні тестовий скрипт пройшов 7 сценаріїв: 3 прийняті й 4 відхилені повідомлення. `main` отримував зміни через squash; [PR #9](https://github.com/StanislavHst/team-devops-handbook/pull/9) оновив CHANGELOG після злиття попередніх командних PR. |
| 6. Перейменування локальної теки | Саме перейменування теки, `git remote -v` і push після нього не підтверджені матеріалами командного репозиторію. Не позначаю цю вправу як перевірену. |
| Бонус. Конвенції комітів | [Формат повідомлень](https://github.com/StanislavHst/team-devops-handbook/blob/e9ec0e538aef9f6e80c54c592b7c393910779654/docs/branching.md) перевіряється хуком, а [генератор](https://github.com/StanislavHst/team-devops-handbook/blob/e9ec0e538aef9f6e80c54c592b7c393910779654/scripts/generate-changelog.ps1) читає `git log` і формує [CHANGELOG.md](https://github.com/StanislavHst/team-devops-handbook/blob/e9ec0e538aef9f6e80c54c592b7c393910779654/CHANGELOG.md). Доказ — [PR #3](https://github.com/StanislavHst/team-devops-handbook/pull/3) та [#9](https://github.com/StanislavHst/team-devops-handbook/pull/9). Поточний збережений CHANGELOG ще не містить squash-коміту самого #9: повторна генерація в чистому клоні додає саме цей рядок. |

**Формальна прогалина пункту 4:** у перевіреному `main` командного репозиторію немає `docs/conflict.md`, прямо названого в умові. Обидва коміти й пояснення є в [PR #8](https://github.com/StanislavHst/team-devops-handbook/pull/8), але це не замінює потрібний файл у командному довіднику. Цей портфельний звіт не змінює стан командного репозиторію.

## Чому ці рішення

- **Ruleset без bypass і два схвалення** не дозволяють власнику самостійно обійти перевірку; CODEOWNERS визначає, хто має рецензувати відповідний шлях. У команді з трьох людей це реально виконати.
- **Окрема feature-гілка й PR** залишають видимими автора, diff і розмову про виправлення. **Squash** зберігає зрозумілу історію `main`, а коміти з виправленнями залишаються видимими в PR.
- **Versioned hook і installer** потрібні, бо `.git/hooks` не передається звичайним клоном. Hook дає швидкий локальний зворотний зв’язок; захист гілки забезпечує GitHub ruleset.
- **CHANGELOG із `git log`** відповідає фактично злитим змінам, а не чернеткам у feature-гілках.

## Як перевірити з чистого клону

Команди призначені для PowerShell. Клонування не змінює оригінальний репозиторій.

```powershell
git clone https://github.com/StanislavHst/team-devops-handbook.git
Set-Location team-devops-handbook
git remote -v
git log --oneline -10
Get-Content docs/branching.md
Get-Content .github/CODEOWNERS
Get-Content .githooks/commit-msg
```

За бажанням можна локально встановити хук і прогнати його тести:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\install-hooks.ps1
git config --get core.hooksPath
powershell -ExecutionPolicy Bypass -File .\scripts\test-commit-msg.ps1
```

Згенерувати CHANGELOG і подивитися різницю з поточним `main`:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\generate-changelog.ps1
git diff -- CHANGELOG.md
```

На перевіреній ревізії `e9ec0e5` diff додає один запис про squash-коміт PR #9. Це очікуваний наслідок генерації списку вже **після** злиття самого PR #9; збережений CHANGELOG не слід називати повністю синхронним із поточним HEAD.

Для конфлікту відкрити в GitHub два коміти з рядка про пункт 4 і порівняти `indent_size` у секції `[*.sh]`. У звичайній squash-історії `main` цих проміжних комітів немає — вони збережені в історії PR #8.
