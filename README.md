# sing-box-rules

Наборы правил маршрутизации для **mihomo (Clash Meta)** в формате rule-provider (`format: yaml`).
Несмотря на название репозитория, файлы рассчитаны на mihomo: sing-box их напрямую не читает.

Домены сверяются с [v2fly/domain-list-community](https://github.com/v2fly/domain-list-community).
Как обновить их самостоятельно, описано в разделе [Синхронизация с v2fly через агента](#синхронизация-с-v2fly-через-агента).

## Файлы

Все правила лежат в папке [`yaml/`](yaml/).

### Direct / block (режим «всё через VPN, кроме РФ»)

| Файл | behavior | Назначение |
|---|---|---|
| [`block.yaml`](yaml/block.yaml) | `classical` | Реклама, трекеры, аналитика. Подключать с политикой `REJECT` и **первым** правилом. |
| [`whitelist-domains.yaml`](yaml/whitelist-domains.yaml) | `domain` | Явный список доменов российских сервисов (`+.example.ru` — домен и поддомены, `example.ru` — только этот домен). |
| [`whitelist.yaml`](yaml/whitelist.yaml) | `classical` | Процессы игр, лаунчеров и оверлеев, `GEOSITE`-группы и один общий `DOMAIN-REGEX` для семейств доменов (`ozon*.…`, `sber*.…`, `yand*.…` и т.п.). |

В direct входят группы v2fly:

- Яндекс: `yandex`
- VK / Mail.ru: `mailru-group` (включает vk, ok, dzen)
- Маркетплейсы и ритейл: `category-ecommerce-ru`, `category-retail-ru`
- Видео и развлечения: `category-entertainment-ru`
- Банки: `category-bank-ru`, `sber`
- СМИ: `category-media-ru`
- AI: `category-ai-ru`
- Сервисы и инфраструктура: `beget`, `bitrix`, `carrotquest`, `cdek`, `comssone`, `drweb`, `dsn-host`,
  `envybox`, `genotek-ru`, `gismeteo`, `group-ib`, `headhunter`, `ideco-ru`, `kaspersky`, `kontur`,
  `mindbox`, `myoffice-ru`, `netcraze`, `nic-ru`, `positive-technologies`, `regru`, `selectel`,
  `servicepipe`, `skyeng`, `smena`, `tilda`, `timeweb`, `ucoz`, `whoosh`

Домены, которые уже есть в `block.yaml` (например, `mindbox.ru`, `apptracer.ru`), в direct не добавляются.

Кроме явных доменов, `whitelist.yaml` подключает через `GEOSITE` ещё `private`, `category-gov-ru`,
`category-medicine-ru`, `category-travel-ru`, `category-antivirus` и `2gis`. Эти группы раскрываются
из `geosite.dat` клиента, поэтому их актуальность зависит от его версии.

### Сервисы через прокси (режим «всё напрямую, кроме выбранного»)

| Файл | Источник v2fly | Что ещё внутри |
|---|---|---|
| [`amazon.yaml`](yaml/amazon.yaml) | `amazon` (вкл. `aws`, `imdb`, `primevideo`, `kindle`) | ASN и IP-диапазоны AWS |
| [`anthropic.yaml`](yaml/anthropic.yaml) | `anthropic` | процессы Claude |
| [`blizzard.yaml`](yaml/blizzard.yaml) | `blizzard` | процессы Battle.net |
| [`discord.yaml`](yaml/discord.yaml) | `discord` | процессы Discord |
| [`discord-ip.yaml`](yaml/discord-ip.yaml) | — | только IP-диапазоны Discord (голос) |
| [`facebook.yaml`](yaml/facebook.yaml) | `facebook` | ASN Meta |
| [`gemini.yaml`](yaml/gemini.yaml) | `google-deepmind` (`google-gemini` — алиас) | — |
| [`github.yaml`](yaml/github.yaml) | `github` (вкл. `github-copilot`, `npmjs`) | S3 / Azure Blob GitHub |
| [`instagram.yaml`](yaml/instagram.yaml) | `instagram` | — |
| [`jetbrains.yaml`](yaml/jetbrains.yaml) | `jetbrains` (вкл. `jetbrains-ai`) | процессы IDE |
| [`mongodb.yaml`](yaml/mongodb.yaml) | `mongodb` | процессы MongoDB Compass |
| [`notion.yaml`](yaml/notion.yaml) | `notion` | — |
| [`openai.yaml`](yaml/openai.yaml) | `openai` | процессы ChatGPT, CDN и Advanced Voice |
| [`spotify.yaml`](yaml/spotify.yaml) | `spotify` | процессы Spotify, CDN |
| [`telegram.yaml`](yaml/telegram.yaml) | `telegram` | процессы, ASN и IP-диапазоны Telegram |
| [`tiktok.yaml`](yaml/tiktok.yaml) | `tiktok` | CDN-домены |
| [`twitter.yaml`](yaml/twitter.yaml) | `twitter` | ASN |
| [`youtube.yaml`](yaml/youtube.yaml) | `youtube` | `GEOSITE,youtube`, IP-диапазоны Google |
| [`cloudflare.yaml`](yaml/cloudflare.yaml) | — | только `GEOSITE,cloudflare` |
| [`twitch-hd.yaml`](yaml/twitch-hd.yaml) | — | намеренно только `usher.ttvnw.net` и `gql.twitch.tv` (для HD-качества) |

В файлах есть и свои записи, которых нет в v2fly (например, `ip-api.com`, `deepl.com`, `cloudflare-ech.com`). Синхронизация их не трогает.

## Подключение в mihomo

URL файла: `https://raw.githubusercontent.com/1mpulse/sing-box-rules/refs/heads/main/yaml/<файл>.yaml`

### Пример: всё через VPN, кроме российских сервисов

```yaml
rule-providers:
  block:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/1mpulse/sing-box-rules/refs/heads/main/yaml/block.yaml
    interval: 3600
  whitelist-domains:
    type: http
    behavior: domain          # важно: именно domain, не classical
    format: yaml
    url: https://raw.githubusercontent.com/1mpulse/sing-box-rules/refs/heads/main/yaml/whitelist-domains.yaml
    interval: 3600
  whitelist:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/1mpulse/sing-box-rules/refs/heads/main/yaml/whitelist.yaml
    interval: 3600

rules:
  - RULE-SET,block,REJECT
  - GEOIP,private,DIRECT,no-resolve
  - RULE-SET,whitelist-domains,DIRECT
  - RULE-SET,whitelist,DIRECT
  - GEOIP,RU,DIRECT,no-resolve
  - MATCH,Proxy
```

### Пример: всё напрямую, кроме выбранных сервисов

```yaml
rule-providers:
  openai:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/1mpulse/sing-box-rules/refs/heads/main/yaml/openai.yaml
    interval: 3600
  # ...остальные файлы так же

rules:
  - GEOSITE,private,DIRECT
  - GEOIP,private,DIRECT,no-resolve
  - RULE-SET,openai,Proxy
  # ...
  - MATCH,DIRECT
```

### На что обратить внимание

- **Порядок правил важен.** Срабатывает первое совпавшее. `block` ставьте раньше `whitelist*`. Файлы с широкими IP-диапазонами (`youtube.yaml` содержит `/16` Google) перекрывают IP-правила файлов ниже по списку.
- **`,REJECT` внутри rule-provider не блокирует.** Строка вида `DOMAIN,x,REJECT` в файле-провайдере mihomo
  считает обычным `DOMAIN,x`, поэтому трафик пойдёт по политике самого `RULE-SET`. Чтобы заблокировать домен, перенесите его в `block.yaml`.
- **Пересечения между файлами.** Например, S3-адреса GitHub попадают одновременно в `github.yaml` и `amazon.yaml`
  (`amazonaws.com`), а `ip-api.com` есть в нескольких файлах. Какой файл сработает, зависит от порядка `RULE-SET`.
- **Regex совместимы с RE2 (Go):** без lookahead/lookbehind и обратных ссылок.

## Синхронизация с v2fly через агента

Скопируйте промт ниже в Claude Code (или другой агент с доступом к терминалу и git), запустив его в корне клона репозитория.
Агент скачает свежую базу v2fly, добавит недостающие домены с сохранением структуры файлов, проверит результат, покажет сводку и закоммитит изменения.

````text
Синхронизируй правила в папке yaml/ этого репозитория с v2fly/domain-list-community,
проверь результат, покажи сводку и закоммить.

## 1. Данные v2fly
Скачай свежий архив в отдельную пустую временную папку (не в репозиторий):
https://codeload.github.com/v2fly/domain-list-community/tar.gz/refs/heads/master
Распарсь data/ по тем же правилам, что main.go в архиве:
- `#` — комментарий; тип по умолчанию domain; типы: domain: (домен и поддомены), full:, keyword:, regexp:;
- `@attr` — атрибуты записи; `&list` — affiliation: запись добавляется ещё и в список list;
- `include:list @a @-b` — рекурсивное включение с фильтром: только записи с @a и без @b
  (запись без атрибутов проходит, только если в фильтре нет обязательных @a);
- дедупликация как в polishList (поддомены, покрытые родительским domain:, убираются).
Атрибуты (@ads, @cn и т.п.) при выборе целых групп не отбрасывай.

## 2. Какие списки куда
Direct (whitelist.yaml + whitelist-domains.yaml) — все домены из групп:
yandex, mailru-group, category-ecommerce-ru, category-retail-ru, category-entertainment-ru,
category-bank-ru, sber, category-media-ru, category-ai-ru, beget, bitrix, carrotquest, cdek,
comssone, drweb, dsn-host, envybox, genotek-ru, gismeteo, group-ib, headhunter, ideco-ru,
kaspersky, kontur, mindbox, myoffice-ru, netcraze, nic-ru, positive-technologies, regru,
selectel, servicepipe, skyeng, smena, tilda, timeweb, ucoz, whoosh.
НЕ добавляй category-ru целиком, зону .ru целиком, gov, телеком, образование, медицину, travel.

Прокси-файлы (файл → список v2fly):
amazon → amazon; anthropic → anthropic; blizzard → blizzard; discord → discord;
facebook → facebook; gemini → google-deepmind; github → github; instagram → instagram;
jetbrains → jetbrains; mongodb → mongodb; notion → notion; openai → openai;
spotify → spotify; telegram → telegram; tiktok → tiktok; twitter → twitter (не x);
youtube → youtube.
Не трогай: cloudflare.yaml (только GEOSITE), twitch-hd.yaml (намеренно два домена),
discord-ip.yaml (только IP). block.yaml не пополняй из v2fly.
Если в v2fly появился новый список для сервиса, которого нет в таблице, — не создавай файл, а упомяни в сводке.

## 3. Правила редактирования
Общие:
- Формат — mihomo rule-provider, format: yaml. Сохраняй структуру, секции-комментарии, порядок,
  стиль кавычек, отступы, CRLF и отсутствие перевода строки в конце файла.
- Покрытие считай с учётом родительских доменов, DOMAIN-SUFFIX, DOMAIN-KEYWORD и существующих regex.
- Домен, который совпадает с block.yaml, не добавляй никуда.
- Не добавляй в прокси-файлы домены, которые попадают в direct, и наоборот — перечисли такие случаи в сводке.
- Без потерь убирай точные дубли и записи, покрытые родительским DOMAIN-SUFFIX в том же файле.
  Строки с параметрами (например, `DOMAIN,x,REJECT`) не трогай.
- Свои записи, которых нет в v2fly (ip-api.com, deepl.com, cloudflare-ech.com, workos.com и т.п.),
  IP-CIDR, SRC-IP-ASN, PROCESS-NAME и GEOSITE не удаляй (кроме точных дублей).
- Не сворачивай семейства с 3+ зонами в новые regex — оставляй явные домены.

whitelist-domains.yaml (behavior: domain, regex там невозможен):
- domain:x → `'+.x'`, full:x → `'x'`; список отсортирован по имени домена без префикса `+.`.
- Не добавляй домены, уже покрытые regex из whitelist.yaml.
  GEOSITE-строки при подсчёте покрытия не учитывай — они зависят от geosite.dat клиента.

whitelist.yaml (behavior: classical):
- Один большой `DOMAIN-REGEX,(^|\.)(?:…)$`. Новых семейств в нём не создавай.
- В существующее семейство можно дописать зону (зоны держи по алфавиту), только если:
  a) прогон всей базы v2fly не даёт новых совпадений вне выбранных групп;
  b) зона не делает шаблон слишком общим. Для широких префиксов (`it-`, `t-`, `o3`, `wb`, `x5`,
     `alfa`, `vk[^u]`, `taxi`, `dodo`) и gTLD вроде .com/.io/.live/.app, а также для .cn у `yand`
     вместо этого добавь явную запись в whitelist-domains.yaml.
- Альтернативы с одинаковым шаблоном имени объединяй (`rzd…\.ru|rzd…\.plus` → `rzd…\.(plus|ru)`).
- GEOSITE- и PROCESS-NAME-строки не меняй.

Прокси-файлы (behavior: classical):
- domain:x → `DOMAIN-SUFFIX,x`, full:x → `DOMAIN,x`, keyword:x → `DOMAIN-KEYWORD,x`,
  regexp:x → `DOMAIN-REGEX,x` (как в v2fly).
- Новые записи дописывай в конец основной секции доменов; если она отсортирована — вставляй по алфавиту.
  `DOMAIN,…` клади в секцию «Full/Exact domains», если она есть.
- Если в файле есть `DOMAIN,x`, а в v2fly domain:x — замени тип на DOMAIN-SUFFIX прямо в этой строке.
- Если секция опустела после удаления покрытых записей — убери её заголовок.

Regex: только RE2 (без lookahead/lookbehind и обратных ссылок), привязаны к началу
(`^`, `(^|\.)` или `.+\.`). Найденный неприкреплённый regex вроде `wb\.(com|ru)$` исправь на `(^|\.)wb\.(com|ru)$`.

## 4. Проверки перед коммитом
- Всё, что раньше совпадало с каждым файлом, совпадает и сейчас (сравни с версией из HEAD
  на корпусе: вся база v2fly + поддомены + литералы старых файлов). Нерегулярные правила
  (IP-CIDR, ASN, PROCESS-NAME) сохранились.
- Все записи из нужных списков покрыты вместе с поддоменами (кроме заблокированных block.yaml).
- Прогон всей базы v2fly (~41 тыс. доменов) не даёт новых совпадений вне выбранных списков.
- google.com, youtube.com, telegram.org, github.com, discord.com, openai.com (и www./api.) НЕ попадают в direct.
- Все regex компилируются Go regexp (например, `sing-box check` с domain_regex или `go run`);
  если Go недоступен — хотя бы проверь отсутствие (?=, (?!, (?<, \1.
- Все файлы — валидный YAML с ключом payload: список строк.

## 5. Результат
Покажи сводку по каждому изменённому файлу: сколько добавлено, сколько убрано/свёрнуто,
было/стало записей, найденные проблемы (конфликты direct/proxy/block, подозрительные записи).
Затем сделай commit с сообщением вроде "Sync rules with v2fly domain-list-community"
и push в текущую ветку. Если прав на запись нет — создай ветку и открой pull request.
Временные скрипты и скачанный архив в репозиторий не добавляй.
````
