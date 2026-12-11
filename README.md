# autoservice-news

Скилл для Claude Code: ежедневная сводка официальных новостей об оборудовании для автосервиса на русском языке.

## Установка

Windows (PowerShell):

```powershell
git clone https://github.com/HartmannKazakhstan/autoservice-news.git "$HOME\.claude\skills\autoservice-news"
```

macOS и Linux:

```bash
git clone https://github.com/HartmannKazakhstan/autoservice-news.git ~/.claude/skills/autoservice-news
```

После установки начните новую сессию Claude Code.

## Запуск

Введите `/autoservice-news` или спросите «что нового у брендов». Для работы нужен доступ в интернет.

## Как работает

1. **Период:** последние сутки, в понедельник трое. Можно задать другой.
2. **Поиск:** сначала официальные сайты, затем поиск на английском, итальянском, испанском, немецком и китайском.
3. **Отбор:** только официальные источники и новости с датой внутри периода.
4. **Результат:** новые версии ПО, новые приборы, выставки и события. У каждой новости дата, ссылка на оригинал и подробный пересказ. В конце список брендов, которые не удалось проверить.

## Бренды

Magicmotorsport, Jaltest / Cojali, Alientech, TEXA, Launch, Autel, THINKCAR, Ancel, EngineDance.

Бренды и выставки можно добавить в [references/sources.md](references/sources.md).
