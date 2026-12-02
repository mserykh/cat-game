# Cat Yard / Кошачий двор 🐱🎂

**[English](#english) · [Русский](#русский)**

▶ Play: https://mserykh.github.io/cat-game/

---

## English

A small pixel-art browser game made as a birthday gift. A cat runs around a night yard and jumps into glowing windows. Each room has a mini-game: catch mice, collect balls of yarn, or find the hidden presents. The surprise room ends with a birthday greeting. In the kitchen, a sausage on the top shelf is a super prize worth 500 points.

Watch out for the dog in the yard and for falling flowerpots. You have 9 lives.

### How it started

It all began with a Reels video about **Alley Cat**, the classic game by Bill Williams. It first came out in 1983 for Atari computers, and in 1984 IBM released a version for the IBM PC. That PC version was the one in the video, running on an old Philips monitor. In Alley Cat a cat runs through a night alley, jumps on trash cans and the fence, leaps into open windows and completes tasks in the rooms, while a dog waits below.

The video brought back a memory. Back in the '90s I visited my mom at work, and her boss asked if I wanted to play with the kitty. Mom asked whether it scratches 🤣

So for her birthday I made this browser game based on that memory. **Cat Yard** is inspired by Alley Cat: the code, graphics and music are all new, and the project isn't affiliated with the original's authors.

### Controls

| | Computer | Phone |
|---|---|---|
| Move | ← → or A / D | ◀ ▶ |
| Jump | Space, ↑, W | JUMP |
| Drop down | ↓ or S | ▼ |
| Pause / Sound | P or Esc / M | buttons under the game |

### Difficulty

Choose on the title screen:
- **Easy**: catch only 3 mice and 2 balls of yarn, more time in rooms, a slower dog, fewer flowerpots, windows stay open longer. Rain and snow with slippery sills happen here too.
- **Normal**: the classic game, which gets harder with each level. Stray cats pop out of the trash cans with the lid on their heads and knock your cat off. A flowerpot whizzing right past scares the cat and it falls down too. Grandma and Grandpa look out of the dark windows and shoo the cat off the sill, and that costs a life. After every room the cat starts again at the bottom and has to climb back up. Sometimes it rains (April to October) or snows (November to March), and then window sills get slippery: the cat starts sliding off right away, so keep jumping. From level 3 a second dog joins the first. Short trash cans wobble, so the fence can only be reached from one of the two tall cans. In the kitchen with the mice, jam jars fall off the shelves and leave sticky puddles on the floor: stepping into one costs 2 seconds, and the cat's paws stay sticky for another 3 seconds.

Each difficulty has its own high score.

### Personalize

Add parameters to the link:

```
https://mserykh.github.io/cat-game/?name=Mom&from=Your%20daughter&msg=Happy%20birthday!
```

- `name` is who the game is for (up to 14 characters)
- `from` is the signature (up to 30 characters)
- `msg` is the greeting message (up to 140 characters)
- `weather=snow` or `weather=rain` forces the weather in normal mode (by default it depends on the month)

You can also edit the `CONFIG` object at the top of the script in `index.html`.

### Run locally

It's a single file with no build step. Just open `index.html` in a browser.

---

## Русский

Небольшая пиксельная браузерная игра-подарок на день рождения. Кошка бегает по ночному двору и запрыгивает в светящиеся окна. В каждой комнате мини-игра: поймать мышей, собрать клубки или найти спрятанные подарки. Комната-сюрприз заканчивается поздравлением. На кухне на самой верхней полке лежит сосиска: это суперприз на 500 очков.

Во дворе берегись собаки и падающих цветочных горшков. У кошки 9 жизней.

### Как появилась игра

Всё началось с ролика в Reels про **Alley Cat**. Это классическая игра, которую написал Билл Уильямс. Впервые она вышла в 1983 году на компьютерах Atari, а в 1984-м IBM выпустила версию для IBM PC. Именно её показывали в видео на старом мониторе Philips. В Alley Cat кошка бегает по ночному двору, прыгает по мусорным бакам и забору, запрыгивает в открытые окна и выполняет задания в комнатах, а внизу её поджидает собака.

Я вспомнила, как в 90-х пришла к маме на работу, и её начальник спросил, хочу ли я поиграть с котиком. Мама спросила, не царапается ли он 🤣

На основе этого воспоминания я решила сделать маме на день рождения браузерную игру в подарок. **«Кошачий двор»** сделан по мотивам Alley Cat: код, графика и музыка написаны заново, и проект никак не связан с авторами оригинала.

### Управление

| | Компьютер | Телефон |
|---|---|---|
| Ходить | ← → или A / D | ◀ ▶ |
| Прыжок | Пробел, ↑, W | ПРЫЖОК |
| Спрыгнуть вниз | ↓ или S | ▼ |
| Пауза / Звук | P или Esc / M | кнопки под игрой |

### Сложность

Выбирается на заставке:
- **Лёгкий**: поймать всего 3 мышки и 2 клубка, больше времени в комнатах, собака медленнее, горшки падают реже, окна горят дольше. Дождь и снег со скользкими подоконниками здесь тоже бывают.
- **Обычный**: классическая игра, которая усложняется с каждым уровнем. Из мусорных баков высовываются бродячие коты с крышкой на голове и сбрасывают кошку вниз. Горшок, пролетевший совсем рядом, тоже пугает кошку, и она падает. Из тёмных окон выглядывают бабушка и дедушка и прогоняют кошку с подоконника, а это минус жизнь. После каждой комнаты кошка снова оказывается внизу, на старте, и забирается наверх заново. Иногда идёт дождь (с апреля по октябрь) или снег (с ноября по март), и тогда подоконники скользкие: кошка сразу начинает съезжать, поэтому надо прыгать дальше без остановки. С 3-го уровня во дворе бегает вторая собака. Низкие баки шатаются, и на забор можно запрыгнуть только с одного из двух высоких баков. На кухне с мышами с полок падают банки с вареньем и оставляют на полу липкие лужи: наступила — минус 2 секунды, и ещё 3 секунды лапы липкие.

Рекорд у каждой сложности свой.

### Персонализация

Добавьте параметры к ссылке:

```
https://mserykh.github.io/cat-game/?name=Мама&from=Твоя%20дочка&msg=С%20днём%20рождения!
```

- `name`: для кого игра (до 14 символов)
- `from`: подпись (до 30 символов)
- `msg`: текст поздравления (до 140 символов)
- `weather=snow` или `weather=rain`: погода в обычном режиме (по умолчанию зависит от месяца)

Ещё можно поменять объект `CONFIG` в начале скрипта в `index.html`.

### Запуск у себя

Игра состоит из одного файла и не требует сборки. Просто откройте `index.html` в браузере.
