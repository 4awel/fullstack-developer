# Fullstack-разработка на TypeScript

**От первого запроса до прямого эфира**  
Практикум по NestJS, PostgreSQL, React, Next.js и GraphQL · Дополнительный проект на Vue

Открываем страницу канала, нажимаем «Подписаться» и видим новый счётчик. Через секунду ещё один зритель подписывается в соседней вкладке. Цифра снова меняется, хотя мы ничего не нажимали. Как браузер об этом узнал? Почему при двойном клике в базе одна запись? И почему после отписки счётчик иногда остаётся прежним?

Разберём эти вопросы по коду стриминговой платформы. Для начала возьмём задачу поменьше — выведем список категорий. По дороге освоим SQL, проследим путь запроса через Nest и соберём работающий React-компонент. Потом сменим способ получения данных на GraphQL и посмотрим, что пришлось бы поменять.

> **Как читать.** Пути отсчитываются от корня указанного приложения. «В проекте» описывает исходники. «Практика» и «Учебный пример» предлагают самостоятельную работу. GraphQL разобран как вариант развития REST API. В текущем сервере маршрут `/graphql` отсутствует.

## Содержание

- [01 · Карта трёх проектов](#lesson-01)
- [02 · Локальный запуск без сюрпризов](#lesson-02)
- [03 · TypeScript, конфигурация и инструменты](#lesson-03)
- [04 · PostgreSQL и Prisma на примере подписок](#lesson-04)
- [05 · NestJS и границы ответственности](#lesson-05)
- [06 · REST от DTO до первой карточки](#lesson-06)
- [07 · HTTP, DNS и сессия в Redis](#lesson-07)
- [08 · React от рендера до первого экрана](#lesson-08)
- [09 · React и Next.js — загрузка, маршруты и Redux](#lesson-09)
- [10 · GraphQL — проектируем второй вход в каталог](#lesson-10)
- [11 · GraphQL в Nest и React](#lesson-11)
- [12 · Подписка на канал от кнопки до сокета](#lesson-12)
- [13 · Чат, Socket.IO и видеопоток](#lesson-13)
- [14 · Vue и Pinia на примере реферального кабинета](#lesson-14)
- [15 · Проверки, сборка и выпуск](#lesson-15)
- [16 · Итоговая работа — поиск категорий](#lesson-16)

<a id="lesson-01"></a>

## 01. Карта трёх проектов

| Обозначение | Путь от папки «портфолио» | Что открывать первым |
| --- | --- | --- |
| Сервер | `stream-service-server/stream-backend` | `src/main.ts`, `src/setup-app.ts`, `src/core/core.module.ts` |
| React | `stream-service/stream-frontend` | `app/layout.tsx`, `app/page.tsx`, `services/api/api.ts` |
| Vue | `refferal-program/refferal-project` | `src/main.ts`, `src/router/router.ts`, `src/pages/DashBoard.vue` |

В зафиксированных зависимостях сервера — Nest 11 и Prisma 7. Клиент стриминга использует Next 16, React 19 и Redux Toolkit. Реферальный кабинет собран на Vue 3, Vite и Pinia. Это отдельный клиент со своим API. Бэкенда партнёрской программы в этих трёх каталогах нет.

```text
Браузер ── HTTP / JSON ──→ NestJS ── Prisma ──→ PostgreSQL
    │                         └── сессии ───→ Redis
    ├───── Socket.IO ←────→ события канала и чат
    └───── HLS ←─────────── MediaMTX ←── RTMP ── OBS
```

**Приём для чтения чужого кода.** Найди на экране кнопку. От обработчика перейди к хуку, затем к методу сервиса. Скопируй путь запроса и найди его в контроллере. Проследи, где принимается решение, кто читает базу и какие поля вернутся пользователю. Только после этого начинай менять код.

**Первое упражнение.** Найди `TagService.list`. Один вызов находится в `composables/useOnboarding.ts`, другой — в `components/pages/Settings/ChannelSection.tsx`. Как изменение типа `Tag` затронет эти два экрана? В конце главы 6 будет способ проверить ответ.

<a id="lesson-02"></a>

## 02. Локальный запуск без сюрпризов

### Node.js, npm и три терминала

У каждого приложения свои `package.json` и `package-lock.json`. Проверяй версию Node по требованиям проекта и его инструментов. Команды дальше приведены для терминала macOS или Linux. Начни в каталоге нужного приложения.

```bash
node --version
npm --version
npm run
```

В свежей копии без установленных пакетов `npm ci` воспроизводит lock-файл и пересоздаёт `node_modules`. В уже настроенном рабочем каталоге ради чтения кода это лишнее. Авторские скрипты перед запуском смотри в `package.json`, включая `pre…` и `post…`.

### Терминал 1 · сервер

1. Если локального `.env` ещё нет, скопируй `.env.example` в `.env`. Проверь значения для отдельной учебной среды. Не перезаписывай рабочий файл.
2. Сверь `DATABASE_URL`, пользователя и имя БД с Compose. Здесь PostgreSQL проброшен как `5433:5432`. Nest на хосте подключается к `localhost:5433`, контейнер в той же сети — к `db:5432`.
3. Проверь `REDIS_URL`, `APPLICATION_PORT` и `ALLOWED_ORIGINS`. Для клиента на порту 3000 укажи origin `http://localhost:3000` без пути. Локальные секреты должны быть отдельными от боевых.
4. Открой `docker-compose.yml`. Для первого чтения каталога нужны PostgreSQL и Redis. Mailpit пригодится при регистрации. MinIO и MediaMTX добавим при работе с файлами и эфиром.

```bash
docker compose up -d db redis mailpit
docker compose ps
npm run db:generate
npx prisma migrate status
```

Если база новая, статус покажет неприменённые миграции. Сначала убедись, что подключился именно к своей учебной БД. Если нужной БД нет, создай пустую локальную БД с именем из `DATABASE_URL`. Затем примени существующую историю и загрузи теги.

```bash
npx prisma migrate deploy
SKIP_S3_SEED=true npm run db:seed
npm run start
```

В `prisma/seed.ts` справочник обновляется по `slug`. Переменная `SKIP_S3_SEED` позволяет пройти первый урок без загрузки иллюстраций в MinIO. Для запуска с пересборкой есть `start:dev`. Сначала прочитай `scripts/dev-clean.sh` — перед этим режимом скрипт может завершить другой процесс, занимающий порт приложения. Здесь выбран обычный `start`.

### Терминал 2 · React

Проверь `.env.local` по `.env.example`. Для локальной разработки укажи `NEXT_PUBLIC_API_URL=http://localhost:4000`. Публичные переменные попадают в клиентский код. Подключение к PostgreSQL, ключи провайдеров и секрет сессии принадлежат серверу.

```bash
npm run dev
```

Открой адрес, напечатанный Next. Если порт изменился, сверь его с `ALLOWED_ORIGINS`. В режиме разработки Swagger сервера доступен по пути `/api`. Сам каталог расположен по `/tags`, без префикса `/api`.

### Терминал 3 · проверка

```bash
curl -i 'http://localhost:4000/tags?kind=CATEGORY&limit=2'
```

Ожидаем HTTP 200 и JSON-массив длиной до двух элементов. Пустой массив означает, что запрос выполнен, но подходящих строк нет. Если видишь ошибку соединения, сначала проверь порт Nest. Если видишь 500, посмотри серверный журнал и проверь доступность БД. Если curl работает, а браузер показывает ошибку, переходи к главе 7.

### Отдельно · Vue

В корне Vue-клиента есть `npm run dev` и `npm run dev-local`. Второй выбирает режим Vite `dev-local`. В `src/plugins/axios/instance.ts` читается `VITE_APP_SERVER_API`, резервный адрес — `http://localhost:3333/`. Прежде чем работать с данными, убедись, что выбран учебный API. Для урока 14 достаточно локального массива.

<a id="lesson-03"></a>

## 03. TypeScript, конфигурация и инструменты

### Что проверяется до запуска

TypeScript проверяет, как мы используем значения. Браузер всё равно получает обычный JSON. Если API вернул строку вместо числа, запись `api.get<Tag[]>` сама по себе её не преобразует. Разницу удобно увидеть на переменных окружения.

```ts
const raw = 'false';
console.log(Boolean(raw)); // true — непустая строка

function parseFlag(value: string | undefined): boolean {
  switch (value?.trim().toLowerCase()) {
    case 'true': return true;
    case 'false': return false;
    default: throw new Error('Ожидалось true или false');
  }
}
```

В сервере открой `src/shared/utils/parse-boolean.util.ts` и `src/shared/utils/ms.util.ts`. Первая утилита разбирает флаги, вторая приводит длительность к **миллисекундам** для `cookie.maxAge`. Для двух минут ожидаем 120 000. При работе с другими API проверяй единицу времени отдельно.

### Как читать tsconfig

| Настройка | Вопрос к проекту |
| --- | --- |
| `strict` и `strictNullChecks` | Можно ли вызвать метод у потенциального `null` без проверки? |
| `target` | Для какого уровня JavaScript генерируется код? |
| `module` и `moduleResolution` | Как будут найдены и загружены модули? |
| `paths` | Куда ведут `@services/*` и `@models/*`? |
| `noEmit` | Нужна ли сборка или только проверка типов? |

Алиас должен понимать и инструмент запуска. Если редактор видит импорт, а Jest падает, сравни `tsconfig` с настройками разрешения модулей в тестах.

### Prettier, Biome и ESLint

Форматер отвечает за вид кода, линтер ищет подозрительные конструкции, TypeScript проверяет типы. В React есть `.prettierrc.json` и `.prettierignore`, в Nest смотри `biome.json`. Серверные `npm run check` и `npm run lint` изменяют файлы. Для чтения проекта не запускай их как безобидную проверку.

**Практика.** Опиши состояние загрузки так, чтобы нельзя было показать одновременно успешный ответ и ошибку одного запроса.

```ts
type LoadState<T> =
  | { status: 'loading' }
  | { status: 'error'; message: string }
  | { status: 'ready'; data: T };
```

Пустой массив — вариант `ready`. Обрати внимание, как проверка `state.status === 'ready'` открывает доступ к `state.data`. Это сужение типа.

<a id="lesson-04"></a>

## 04. PostgreSQL и Prisma на примере подписок

### Сначала сформулируем правило

Пользователь может следить за несколькими каналами. У канала много зрителей. У каждой пары своя дата подписки. Где её хранить? Если положить дату в `User`, вторая подписка сотрёт первую. Если положить в `Channel`, у всех зрителей получится общая дата. Значит, дата — свойство связи.

В `prisma/schema.prisma` есть две разные модели. `Follow` описывает отслеживание канала. `Subscription` живёт отдельно. В этом упражнении считаем только `Follow`.

```prisma
model Follow {
  userId    String   @map("user_id")
  channelId String   @map("channel_id")
  createdAt DateTime @default(now()) @map("created_at")

  user    User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  channel Channel @relation(fields: [channelId], references: [id], onDelete: Cascade)

  @@id([userId, channelId]) // нельзя подписаться дважды
  @@index([channelId])
  @@map("follows")
}
```

- `@@id([userId, channelId])` запрещает две одинаковые пары даже при конкурентной записи.
- `@@index([channelId])` полезен, когда известен только канал. Составной ключ начинается с пользователя.
- `@map` и `@@map` связывают имена TypeScript с SQL. В базе пишем `follows.channel_id`.
- `onDelete: Cascade` удаляет соответствующие связи при удалении родительской строки. Это решение о жизненном цикле данных.

### Нормализация на пальцах

Представь одну строку `user_id, username, channel_id, channel_title, followed_at`. Для каждого нового канала повторяется имя пользователя. После переименования легко получить два разных имени у одного человека.

1. **1НФ.** В выбранной модели одна строка описывает одну связь. Список каналов через запятую не даёт проверить внешний ключ для каждого элемента.
2. **2НФ.** Имя зависит от одного `user_id`, заголовок — от одного `channel_id`. Выносим их в соответствующие таблицы. Дата остаётся у пары.
3. **3НФ.** Если у канала есть владелец, его почту получаем через владельца. Хранение текущей почты ещё и в канале создаёт второе место для обновления.

Иногда отчёту нужна почта на дату события. Тогда исторический снимок означает другой факт. Сначала уточни смысл поля, затем проектируй таблицу.

### Запрос, который не теряет пустые каналы

```sql
SELECT c.id, u.username, COUNT(f.user_id) AS followers
FROM channels AS c
JOIN users AS u ON u.id = c.streamer_id
LEFT JOIN follows AS f ON f.channel_id = c.id
GROUP BY c.id, u.username
ORDER BY followers DESC, c.id
LIMIT 20;
```

Нарисуй три канала с 2, 1 и 0 подписчиков. `LEFT JOIN` оставит третьему каналу одну строку с `NULL` справа. `COUNT(*)` ошибочно даст 1. `COUNT(f.user_id)` пропустит `NULL` и вернёт 0.

**Задача.** Покажи все каналы, но посчитай только подписки за последние семь дней. Перенос условия в `WHERE` уберёт каналы без свежих подписок. Вот фрагмент соединения, сохраняющий их.

```sql
LEFT JOIN follows AS f
  ON f.channel_id = c.id
 AND f.created_at >= CURRENT_TIMESTAMP - INTERVAL '7 days'
```

### Один последний канал на пользователя

```sql
WITH ranked AS (
  SELECT user_id, channel_id, created_at,
         ROW_NUMBER() OVER (
           PARTITION BY user_id
           ORDER BY created_at DESC, channel_id
         ) AS position
  FROM follows
)
SELECT user_id, channel_id, created_at
FROM ranked
WHERE position = 1;
```

`GROUP BY` сворачивает строки в группы. Оконная функция оставляет строки и добавляет им номер. Второй ключ сортировки делает выбор воспроизводимым при совпадении времени. Чтобы увидеть пользователей без подписок, начни с `users` и присоедини результат слева.

### Как схема попадает в приложение

Цепочка сервера — `prisma.config.ts` → `prisma/schema.prisma` → `prisma/generated` → `src/core/prisma/prisma.service.ts`. CLI берёт URL из конфигурации, а сервис передаёт клиенту адаптер `PrismaPg`. Редактируй исходную схему, сгенерированный клиент пересобирается.

| Действие | Что меняется |
| --- | --- |
| `npm run db:generate` | Код клиента Prisma |
| `npx prisma migrate dev --name add_field` | В учебной БД создаётся и применяется новая миграция, её SQL нужно проверить |
| `npx prisma migrate deploy` | Применяются подготовленные миграции |
| `npm run db:push` | Схема синхронизируется напрямую без новой истории миграций |
| `npm run db:studio` | Открывается интерфейс просмотра и редактирования данных |

В Prisma обязательность задаётся типом без `?`. `String?` допускает `null`, `@unique` задаёт уникальность. Декоратора `@require` здесь нет.

### ORM, SQL и документы

Prisma генерирует типизированный API доступа к данным. PostgreSQL выполняет запрос и обеспечивает ограничения. Для одного счётчика достаточно `prisma.follow.count({ where: { channelId } })`. Для отчёта сравни план SQL через `EXPLAIN`. `EXPLAIN ANALYZE` действительно выполняет запрос, поэтому для тренировки используй чтение на учебной базе.

В MongoDB можно хранить небольшие вложенные настройки вместе с профилем. Список всех подписчиков популярного канала будет расти без фиксированного предела. Для такого отношения полезна отдельная коллекция или таблица. Выбор зависит от того, что читается целиком, как часто меняется и какие ограничения должна гарантировать БД.

**Правило для SQL.** Значения передавай параметрами. Для динамической сортировки сопоставляй допустимые варианты с заранее заданными выражениями. Имя колонки и значение фильтра занимают разные места в синтаксисе SQL.

<a id="lesson-05"></a>

## 05. NestJS и границы ответственности

### Куда попадает запрос

В `src/main.ts` создаётся приложение из `CoreModule`. В `src/setup-app.ts` подключаются общие настройки, включая обработку cookie, валидацию, сессии, фильтр доменных ошибок и CORS. Вызов `setupApp` можно использовать и при создании тестового приложения.

Для чтения тега маршрут короткий. Для изменения подписки появляются правила. Сравни два пути.

```text
GET /tags
  TagController → IDataServices.tag → PrismaTagRepository → PostgreSQL
  запись → PrismaTagMapper → Tag → TagTransformer → TagResponse

POST /channel/:channelId/follow
  SessionGuard → ChannelController → FollowUseCase
  → IDataServices.follow → PrismaFollowRepository → PostgreSQL
  → результат HTTP и, для новой связи, уведомление комнате
```

### Зачем нужен DI

`IDataServices` здесь существует во время выполнения и служит токеном Nest. Обычный TypeScript-интерфейс после компиляции исчез бы. Привязка находится в `src/core/prisma/prisma-data-service.module.ts`.

```ts
import { Module } from '@nestjs/common';
import { IDataServices } from '@/core/repositories/data-service.repository';
import { PrismaDataServices } from '@/core/prisma/prisma-data-service.service';

@Module({
	providers: [
		{
			provide: IDataServices,
			useClass: PrismaDataServices,
		},
	],
	exports: [
		IDataServices,
	],
})
export class PrismaDataServicesModule {}
```

Импортируя этот модуль, `TagModule` получает экспортированный токен. Контроллеру достаточно знать, что у `dataService.tag` есть метод `list`. В тесте тот же токен можно связать с объектом-заглушкой. Не путай `providers` (что модуль создаёт) и `exports` (что можно получить снаружи).

**Где писать правило?** Запрет подписываться на свой канал относится к сценарию. Ограничение количества строк запроса относится к DTO и к вызывающему коду. Условие `isVisible: true` для каталога реализовано в запросе репозитория. Список публичных полей задаёт трансформер. Если правила нужны в HTTP и в сокете, вызывай общий сценарий.

**Проверка.** Представь, что к подписке добавили уведомление по почте. Запрос Prisma не должен выбирать шаблон письма. Решение о том, когда уведомлять, принимает use case. Доставку можно поручить отдельному обработчику события.

<a id="lesson-06"></a>

## 06. REST от DTO до первой карточки

Нужны только видимые категории игр и форматы эфира. Запросим две записи.

```http
GET /tags?kind=CATEGORY,FORMAT&limit=2 HTTP/1.1
Host: localhost:4000
Accept: application/json
```

В `src/core/tag/tag.dto.ts` значение `kind` разделяют по запятой и проверяют каждый элемент. `limit` приходит строкой, `@Type(() => Number)` приводит его к числу. Допустимы целые от 1 до 200. Поисковая строка `search` ограничена 50 символами. Глобальный `ValidationPipe` включает `transform`, `whitelist` и `forbidNonWhitelisted`.

### Контроллер и запрос

```ts
@Controller("tags")
@ApiTags("tags")
export class TagController {
  constructor(
    @Inject(IDataServices) private readonly dataService: IDataServices,
  ) {}

  @ApiOkResponse({ type: [TagResponse] })
  @Get()
  async list(@Query() query: ListTagsQueryDto): Promise<TagResponse[]> {
    const tags = await this.dataService.tag.list({
      kinds: query.kind,
      search: query.search?.trim() || undefined,
      limit: query.limit ?? 100,
    });
    return tags.map(TagTransformer.toResponse);
  }
}
```

Обрати внимание на три похожих имени. HTTP принимает `kind`, репозиторий получает `kinds`, у записи БД снова `kind`. Если перепутаешь их при рефакторинге, фильтр может перестать работать.

```ts
async list(query: ListTagsQuery): Promise<Tag[]> {
  const rows = await this.prisma.tag.findMany({
    where: {
      isVisible: true,
      kind: query.kinds ? { in: query.kinds } : undefined,
      title: query.search
        ? { contains: query.search, mode: "insensitive" }
        : undefined,
    },
    orderBy: [{ viewersCount: "desc" }, { title: "asc" }],
    take: query.limit,
  });
  return rows.map(PrismaTagMapper.toEntity);
}
```

Фильтрация и сортировка идут до `take`. Вообрази, что мы сначала загрузили 100 любых тегов, а потом в браузере отфильтровали категории. Все нужные теги могли остаться на второй странице. Это отличие поиска в загруженном списке от поиска по каталогу.

### Что получает React

```ts
public static toResponse(tag: Tag): TagResponse {
  return {
    id: tag.id,
    slug: tag.slug,
    title: tag.title,
    kind: tag.kind,
    group: tag.group,
    isMature: tag.isMature,
    viewersCount: tag.viewersCount,
    imageUrl: tag.imageUrl,
  };
}
```

На клиенте сравни результат с `models/tag.ts`. Параметр `imageUrl` допускает `null`, значит, карточке нужен запасной вариант без картинки. `isVisible` и `externalId` в этом ответе отсутствуют. Отдельный тип `CategoryStats` добавляет статистику, которую возвращает `GET /browse/categories`.

```ts
import { api } from '@services/api/api';
import type { Tag, TagKind } from '@models/tag';

export const TagService = {
    list: async (kinds: TagKind[]): Promise<Tag[]> =>
        (await api.get<Tag[]>('/tags', { params: { kind: kinds.join(','), limit: 200 } })).data,
};
```

В `services/api/api.ts` общий Axios-клиент задаёт `baseURL`, `withCredentials` и преобразование ошибок в `ApiError`. В клиенте `TagService.list` зафиксирован лимит 200 и нет параметра поиска. Серверный `search` доступен, но для его использования понадобится расширить клиентский метод.

**Практика с ожидаемыми ответами.**

| Запрос | Что должно произойти |
| --- | --- |
| `GET /tags?kind=CATEGORY&limit=1` | Массив из нуля или одной категории |
| `GET /tags?kind=FORMAT,CATEGORY` | Каждый элемент относится к одному из двух видов |
| `GET /tags?limit=201` | HTTP 400 до чтения репозитория |
| `GET /tags?search=` | Пустая строка не ограничивает поиск |

Ответ к заданию из главы 1. Если `imageUrl` теперь может быть `null`, нужно проверить DTO, трансформер, клиентскую модель и оба места отображения тега. Наличие поля и разрешённое значение `null` — разные условия контракта.

<a id="lesson-07"></a>

## 07. HTTP, DNS и сессия в Redis

### Путь запроса на реальном домене

Пусть страница расположена на `app.example.org`, а API — на `api.example.org`. DNS помогает получить адрес точки входа. Для HTTPS через HTTP/2 клиент обычно устанавливает TCP-соединение и согласует TLS. HTTP/3 использует QUIC поверх UDP. Повторный запрос может использовать готовое соединение, а DNS-ответ может быть в кеше.

CDN может отдать статический файл рядом с пользователем. Для динамического ответа запрос часто идёт через обратный прокси к Nest. Локально на `localhost` часть этих звеньев отсутствует. Сравни, что в Network относится к загрузке JavaScript, что к API и что к плееру.

| Информация | Где искать | Вопрос |
| --- | --- | --- |
| `Origin` | Заголовки запроса | С какого origin пришёл браузерный запрос? |
| `Content-Type` | Запрос или ответ | Как разобрать тело? |
| `Set-Cookie` | Ответ сервера в DevTools | Какие параметры хранения предложены браузеру? |
| `Cookie` | Следующий подходящий запрос | Отправил ли браузер cookie автоматически? |
| `Cache-Control` | Ответ | Можно ли переиспользовать представление? |
| `ETag` и `If-None-Match` | Ответ и следующий запрос | Изменилась ли версия ресурса? |

### Вход от формы до профиля

1. `composables/useLogin.ts` хранит режим формы и этап `credentials` или `verify`. Действия пользователя передаются в `store/slices/user.slice.ts`.
2. `services/auth.service.ts` вызывает `POST /auth/register`, затем `POST /auth/verify` для регистрации. У существующего пользователя другой путь — `POST /auth/login`.
3. После успешной проверки сервер создаёт сессию. Открой `src/core/auth/session.util.ts`.

```ts
export const startSession = async (
  req: Request,
  userId: string,
): Promise<void> => {
  await promisify((done) => req.session.regenerate(done));

  req.session.userId = userId;

  await promisify((done) => req.session.save(done));
};
```

4. `src/core/auth/session.middleware.ts` связывает `express-session` с `RedisStore`. В браузере хранится cookie с идентификатором сессии. Серверная запись содержит `userId`.
5. Следующий `GET /user/me` восстанавливает текущего пользователя. При выходе через `POST /auth/logout` сервер завершает сессию и очищает cookie. Клиенту также нужно убрать персональное состояние из интерфейса.

### Почему localhost:3000 и localhost:4000 отличаются

Origin включает схему, хост и порт. Разные порты дают разные origin. Браузеру для чтения ответа с учётными данными нужны согласованные настройки CORS на сервере и `withCredentials` у клиента. Понятие site для SameSite устроено иначе. Два порта на одном `http://localhost` сами по себе не делают запрос cross-site.

`HttpOnly` ограничивает чтение cookie из JavaScript. `Secure` требует защищённой передачи с учётом правил браузера для localhost. `SameSite` участвует в решении об отправке cookie между сайтами. У cookie с `SameSite=None` должен быть `Secure`. Браузер может дополнительно ограничивать сторонние cookie. Для изменяющих операций с cookie-аутентификацией отдельно проектируй защиту от CSRF. CORS не заменяет проверку прав.

**Практика.** На локальной регистрации открой Network и составь таблицу «метод, путь, статус, длительность». Содержимое cookie, пароли и коды в заметки не переноси. Объясни, почему после перезагрузки React теряет локальный `useState`, но пользователь остаётся авторизованным.

<a id="lesson-08"></a>

## 08. React от рендера до первого экрана

Начнём с одной кнопки. Нужно выбрать несколько интересов и подсветить выбранные. Где хранить состояние? Если каждая карточка знает лишь про себя, родителю сложно сохранить все интересы одной операцией. Поднимем список выбранных идентификаторов к общему родителю.

### Компоненты, props и состояние

Учебный компонент для клиентской части Next. Для тренировки можно поместить его в `components/pages/Onboarding/TagPicker.tsx` в своей учебной копии. Он не меняет данные на сервере.

```tsx
'use client';

import { useState } from 'react';
import type { Tag } from '@models/tag';

type Props = {
  tags: Tag[];
  initialIds: string[];
  onSave: (ids: string[]) => Promise<void>;
};

export function TagPicker({ tags, initialIds, onSave }: Props) {
  const [ids, setIds] = useState(() => [...initialIds]);
  const [pending, setPending] = useState(false);
  const [error, setError] = useState<string | null>(null);

  function toggle(id: string) {
    setIds(previous => previous.includes(id)
      ? previous.filter(item => item !== id)
      : [...previous, id]);
  }

  async function save() {
    if (pending) return;
    setPending(true);
    setError(null);
    try {
      await onSave(ids);
    } catch {
      setError('Не удалось сохранить интересы. Попробуйте ещё раз.');
    } finally {
      setPending(false);
    }
  }

  return (
    <section aria-label="Интересы">
      <p>Выбрано {ids.length}</p>
      {tags.map(tag => (
        <button key={tag.id} type="button" disabled={pending}
          aria-pressed={ids.includes(tag.id)} onClick={() => toggle(tag.id)}>
          {tag.title}
        </button>
      ))}
      <button type="button" disabled={pending} onClick={save}>
        {pending ? 'Сохраняем…' : 'Сохранить'}
      </button>
      {error && <p role="alert">{error}</p>}
    </section>
  );
}
```

**Разбери один клик.** Функция `toggle` получает id. Обновление от предыдущего состояния создаёт новый массив. React вызывает компонент снова. Значение `ids.length` меняется прямо при рендере. Отдельный `useEffect` для счётчика создал бы лишнее состояние, которое пришлось бы синхронизировать.

- `props` — входные данные компонента. Родитель владеет загрузкой, дочерний компонент — черновиком выбора.
- `key={tag.id}` сохраняет идентичность соседних кнопок при перестановке. Индекс массива такой гарантии не даёт.
- `initialIds` читаются при первом монтировании. Если интересы приходят позже, смонтируй форму после загрузки. При смене пользователя осознанно сбрось форму через `key={userId}`.
- `onSave` передаётся от клиентского родителя. Обычный callback не пересылается из Server Component через сетевую границу.
- `aria-pressed` сообщает выбранное состояние без привязки к цвету.

**Мини-задача.** После выбора трёх тегов запрети добавлять четвёртый, но оставь возможность снять выбор. Условие блокировки карточки — `pending || (ids.length >= 3 && !ids.includes(tag.id))`. Это учебное ограничение, в действующем API его нельзя предполагать.

### Рендер, событие или эффект?

| Что требуется | Где выполнить |
| --- | --- |
| Показать выбранные теги | Вычислить при рендере |
| Сохранить выбор по кнопке | Обработчик события |
| Реагировать на смену канала подключением к комнате | `useEffect` с очисткой |
| Удерживать ссылку на элемент video | `useRef` |
| Поделиться состоянием профиля между маршрутами | Существующий Redux store |

Хуки вызываются на верхнем уровне компонента или собственного хука. Сохраняй одинаковый порядок вызовов между рендерами. Если часть UI условная, часто проще вынести её в отдельный компонент.

<a id="lesson-09"></a>

## 09. React и Next.js — загрузка, маршруты и Redux

### Страница и клиентская граница

В `app/[username]/page.tsx` параметр динамического маршрута приходит как Promise. В текущей версии проекта маршрут выглядит так.

```tsx
import { ChannelPage } from '@page-ui/Channel/ChannelPage';
import type { ReactNode } from 'react';

interface ChannelRouteProps {
    params: Promise<{ username: string }>;
}

/**
 * /<username> — страница канала. Статические маршруты (/settings, /login...)
 * Next проверяет раньше динамического, а сервер не даёт занять такие имена.
 */
const ChannelRoute = async ({ params }: ChannelRouteProps): Promise<ReactNode> => {
    const { username } = await params;
    return <ChannelPage key={username} username={decodeURIComponent(username)} />;
};

export default ChannelRoute;
```

При переходе на другой канал меняется `key`. React создаёт новый экземпляр `ChannelPage` с чистым локальным состоянием. Общий Redux store выше страницы при этом может жить дальше. Для состояния канала в нём нужна отдельная обработка смены комнаты.

В App Router страницы и layout по умолчанию серверные. Компонентам с обработчиками, состоянием и браузерными API нужна клиентская граница `'use client'`. Оставляй её у интерактивной части экрана. Загрузка публичных данных на сервере возможна, однако текущий браузерный Axios-клиент с `withCredentials` сам не переносит cookie посетителя в серверный запрос Next.

### Собираем экран с реальным TagService

Учебный маршрут `app/learn-tags/page.tsx` можно добавить в своей копии React-проекта. Он использует существующий хук `useFetch`. Локальный фильтр работает только по полученным 200 категориям.

```tsx
'use client';

import { useState } from 'react';
import { useFetch } from '@composables/useFetch';
import { TagService } from '@services/tag.service';

export default function LearnTagsPage() {
  const [query, setQuery] = useState('');
  const { data, isLoading, error, reload } = useFetch(
    'tags:CATEGORY', () => TagService.list(['CATEGORY'])
  );

  if (isLoading) return <p role="status">Загружаем категории…</p>;
  if (error !== null) return (
    <div role="alert">{error} <button onClick={reload}>Повторить</button></div>
  );
  if (!data?.length) return <p>В каталоге пока нет категорий.</p>;

  const term = query.trim().toLowerCase();
  const shown = data.filter(tag => tag.title.toLowerCase().includes(term));
  return (
    <main>
      <h1>Категории</h1>
      <label>Поиск <input value={query}
        onChange={event => setQuery(event.target.value)} /></label>
      {shown.length === 0 && <p>По вашему запросу ничего нет.</p>}
      <ul>{shown.map(tag => <li key={tag.id}>{tag.title}</li>)}</ul>
    </main>
  );
}
```

**Проверь себя.** Введи три буквы. Сколько дополнительных HTTP-запросов появится? Ноль, потому что фильтрация локальная. Что делать, если искомая категория на позиции 201? Расширить `TagService.list` и включить поисковую строку в ключ запроса. Для серверного поиска стоит также задерживать отправку во время быстрого ввода.

### Гонка двух ответов

Пусть запрос A ушёл в 00 мс и вернулся в 700 мс. Запрос B ушёл в 100 мс и вернулся в 250 мс. Без защиты экран сначала покажет B, а потом вернётся к A. В `composables/useFetch.ts` результат привязан к ключу, очистка предыдущего эффекта выставляет флаг отмены. Старый ответ не обновит состояние. Флаг не прерывает сетевой обмен. Для отмены самого запроса нужно передать поддерживаемый клиентом `AbortSignal`.

В `useOnboarding.ts` одновременно запрашиваются все теги и интересы пользователя через `Promise.all`. Список интересов даёт начальные `selectedIds`. Если одна операция завершится ошибкой, общий результат не будет готов. Решение, показывать ли частичный экран, зависит от продукта. Для формы редактирования пустой выбор вместо недоступных интересов может привести к случайной потере выбора.

### Когда использовать Redux

Открой `store/hooks.ts`, `store/slices/user.slice.ts` и `composables/useLogin.ts`. Значение поля пароля нужно одной форме. Сведения о вошедшем пользователе нужны шапке, странице и чату. Сохраняй пароль в пределах формы, а профиль читай через типизированный селектор. Внешнее действие можно выполнить в thunk, а переходы состояния описать для `pending`, `fulfilled` и `rejected`.

**Практика.** Нарисуй четыре состояния списка — идёт загрузка, ошибка, пустой ответ, есть данные. Добавь пятое — данные есть, но локальный фильтр ничего не нашёл. Укажи, в каком состоянии пользователю нужна кнопка «Повторить», а в каком — «Очистить фильтр».

<a id="lesson-10"></a>

## 10. GraphQL — проектируем второй вход в каталог

В раннем варианте проекта планировалась связка Nest + Apollo. В текущем сервере применяются REST и Swagger. Эту главу можно пройти на бумаге. Все операции ниже относятся к **учебной схеме**. Они не требуют изменений в трёх проектах.

### От экрана к схеме

В главе 9 карточка использовала только `id` и `title`. REST вернул ещё шесть полей. GraphQL позволяет клиенту выбрать нужные поля из опубликованной схемы. Составим минимальный контракт для каталога и подписки на канал.

```graphql
enum TagKind {
  CATEGORY
  GAME_MODE
  FORMAT
  MOOD
  LANGUAGE
  CONTENT
}

type Tag {
  id: ID!
  title: String!
  kind: TagKind!
  imageUrl: String
}

type FollowState {
  isFollowing: Boolean!
  followersCount: Int!
}

input FollowInput {
  channelId: ID!
}

type Query {
  tags(kinds: [TagKind!]!, limit: Int! = 20): [Tag!]!
}

type Mutation {
  follow(input: FollowInput!): FollowState!
}
```

`ID` представляет идентификатор. Формат UUID проверяем отдельно. `String` допускает `null`, `String!` требует значение. Для `[Tag!]!` допустим пустой массив, недопустимы `null` вместо массива и `null` внутри него. Список видов тоже может быть пустым по правилам схемы. Для упражнения договоримся отклонять его на сервере.

### Запрос, переменные и результат

```graphql
query Catalog($kinds: [TagKind!]!, $limit: Int! = 20) {
  items: tags(kinds: $kinds, limit: $limit) {
    ...TagCard
  }
}

fragment TagCard on Tag {
  id
  title
}
```

Переменные передаются отдельным JSON-объектом.

```json
{ "kinds": ["CATEGORY"], "limit": 2 }
```

Пример ответа на учебных данных.

```json
{
  "data": {
    "items": [
      { "id": "cat-1", "title": "Музыка" },
      { "id": "cat-2", "title": "Общение" }
    ]
  }
}
```

`Catalog` — имя операции для диагностики. `items` — псевдоним поля в ответе. `TagCard` — повторно используемый фрагмент. Добавь `imageUrl` во фрагмент. Если у тега нет картинки, ожидай поле со значением `null`. До изменения фрагмента ключа в ответе нет вообще.

### Mutation и Subscription

```graphql
mutation FollowChannel($input: FollowInput!) {
  follow(input: $input) {
    isFollowing
    followersCount
  }
}
```

```json
{ "input": { "channelId": "c0c95e9a-7aa4-473e-9f52-17a930cb18af" } }
```

Операция `Query` читает данные, `Mutation` запускает изменение. `Subscription` организует поток результатов. Слово «подписка» здесь означает сразу три разные вещи. `follow` — действие пользователя, `Subscription` в Prisma — отдельная бизнес-сущность, `subscription` в GraphQL — вид операции. В приложении обновления сейчас приходят по Socket.IO. Чтобы использовать GraphQL-подписки, нужны отдельное поле корневого типа Subscription и поддерживаемый клиентом и сервером транспорт.

**Упражнение.** Добавь в схему тип `FollowEvent` с `channelId: ID!` и `followersCount: Int!`, затем `type Subscription { followed(channelId: ID!): FollowEvent! }`. Поясни, почему запрос `subscription` не создаёт строку в `follows`.

<a id="lesson-11"></a>

## 11. GraphQL в Nest и React

### Schema-first и code-first

В schema-first источником контракта служит SDL из главы 10. В code-first схему строят по TypeScript-классам и декораторам. Выбери один источник истины. Ниже показан **фрагмент schema-first**. Обозначения `Query`, `Args`, `Resolver` берутся из `@nestjs/graphql`, `Inject` и `BadRequestException` из `@nestjs/common`.

Для полноценного отдельного стенда понадобятся интеграция Nest с GraphQL, выбранный драйвер, серверный адаптер и runtime GraphQL. Их нет в текущем backend. Для Apollo в schema-first конфигурация задаёт `driver: ApolloDriver` и `typePaths` с путями к SDL. В code-first вместо этого используют `autoSchemaFile`. `forRootAsync` нужен, если параметры собираются фабрикой через DI, например из `ConfigService`.

```ts
@Resolver()
export class CatalogResolver {
  constructor(@Inject(IDataServices) private readonly data: IDataServices) {}

  @Query('tags')
  async tags(
    @Args('kinds') kinds: TagKind[],
    @Args('limit') limit: number,
  ) {
    if (!kinds.length || !Number.isInteger(limit) || limit < 1 || limit > 200) {
      throw new BadRequestException('Проверьте виды тегов и размер страницы');
    }
    const tags = await this.data.tag.list({ kinds, limit });
    return tags.map(TagTransformer.toResponse);
  }
}
```

В модуле зарегистрируй резолвер в `providers` и импортируй модуль, экспортирующий `IDataServices`. В этом примере `TagKind` соответствует перечислению Prisma. Если в SDL появился новый вариант, потребуется обновить преобразование на границе.

Для мутации резолвер получает пользователя из проверенного контекста запроса и передаёт `userId` и `channelId` в `FollowUseCase.follow`. Контекст GraphQL извлекается иначе, чем в HTTP-контроллере. Проверь адаптацию guard и обработку исключений. Не дублируй правило запрета подписки на свой канал в двух местах.

### Что меняется на стороне React

Пусть отдельный учебный сервер принимает POST на `/graphql`. Для чтения можно использовать существующий HTTP-клиент, а сопоставление ответа оставить в сервисе. Для такого контракта тип полного `Tag` был бы ошибкой — на экране есть только два поля.

```ts
import { api } from '@services/api/api';
import type { Tag, TagKind } from '@models/tag';

type TagCard = Pick<Tag, 'id' | 'title'>;
type CatalogResult = {
  data?: { items: TagCard[] } | null;
  errors?: { message: string }[];
};

const query = `query Catalog($kinds: [TagKind!]!, $limit: Int! = 20) {
  items: tags(kinds: $kinds, limit: $limit) { id title }
}`;

export async function listCards(kinds: TagKind[]): Promise<TagCard[]> {
  const { data: result } = await api.post<CatalogResult>('/graphql', {
    operationName: 'Catalog',
    query,
    variables: { kinds, limit: 200 },
  });
  if (result.errors?.length || !result.data) {
    throw new Error('Не удалось получить категории');
  }
  return result.data.items;
}
```

В `LearnTagsPage` замени загрузчик на `() => listCards(['CATEGORY'])` и убери неиспользуемый импорт `TagService`. Остальная часть компонента продолжит читать `tag.id` и `tag.title`. Если попытаешься вывести `tag.imageUrl`, TypeScript подскажет, что такого поля нет в `TagCard`. Обновлять нужно одновременно выборку и тип.

Здесь два уровня `data`. Внешний — тело ответа Axios, внутренний — результат GraphQL. Даже при успешном HTTP-обмене тело может содержать `errors`. Для этого экрана мы решили отклонять ответ с любой ошибкой. Для дашборда из независимых виджетов можно показывать доступные данные и ошибку конкретного блока. Учитывай распространение `null` до ближайшего nullable-поля.

### N+1 на примере каналов

Представь развитие схемы с полем `channels { id streamer { username } }`. Один запрос получает 20 каналов, затем резолвер `streamer` делает запрос для каждого. Получается 21 обращение к БД при одном HTTP-запросе.

1. Если заранее известно, что нужен владелец, загрузи необходимую связь при чтении каналов. Проверь фактическое число запросов по журналу учебной БД.
2. Если поля собираются независимо, сгруппируй идентификаторы владельцев в один пакет, получи их через `WHERE id IN (…)`, построй Map.
3. Верни результаты в порядке входных ключей. Для входа `[B, A, B, C]` и строк `[A, B]` ожидается `[B, A, B, null]`. Определи, разрешает ли схема отсутствие владельца.
4. Ограничивай кеш пакетов рамками одного запроса и контекста доступа. Проверяй права на возвращаемые объекты и поля. Задавай предел страницы и допустимую стоимость вложенных операций.

**Что проверить перед выбором GraphQL.** Сколько экранов действительно требуют разную форму ответа? Как меняется число запросов к БД? Можно ли оставить `GET /tags` для простого каталога? Оптимизация количества полей в JSON сама по себе не сокращает число SQL-запросов.

Материалы к главам — [операции GraphQL](https://graphql.org/learn/queries/), [настройка Nest](https://docs.nestjs.com/graphql/quick-start), [резолверы Nest](https://docs.nestjs.com/graphql/resolvers), [рекомендации OWASP для GraphQL](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html).

<a id="lesson-12"></a>

## 12. Подписка на канал от кнопки до сокета

Теперь вернёмся к вопросу в начале. Открой `composables/useChannelPage.ts`. Пока запрос выполняется, `isFollowBusy` не даёт обработчику запустить второе действие. Этого удобно добиться в UI, но у одного зрителя могут быть открыты две вкладки. Окончательную гарантию даёт БД.

| Этап | Что происходит |
| --- | --- |
| React | `toggleFollow` выбирает `ChannelService.follow` либо `unfollow` |
| HTTP | `POST` или `DELETE /channel/:channelId/follow` |
| Nest | `SessionGuard` и `@CurrentUserId()` дают контекст, `ParseUUIDPipe` проверяет id |
| Сценарий | При добавлении `FollowUseCase` проверяет лимит, доступность канала и владельца |
| База | `PrismaFollowRepository` возвращает признак создания связи |
| Ответ | `{ isFollowing, followersCount }` обновляет экран, `fetchFollows()` обновляет боковую панель |
| Событие | Для новой связи при найденном пользователе комната получает `follow` |

```ts
async follow(userId: string, channelId: string): Promise<boolean> {
  // skipDuplicates вместо find+create: два параллельных клика не дадут гонку.
  const { count } = await this.prisma.follow.createMany({
    data: [{ userId, channelId }],
    skipDuplicates: true,
  });
  return count > 0;
}
```

При двух одновременных запросах проверка «есть ли строка?» могла бы дважды ответить «нет». Ограничение составного ключа и `skipDuplicates` разрешают этот конфликт при вставке. Одна операция создаст строку, другая получит `count = 0`. Повторный POST даёт тот же итог для связи. Счётчик может измениться из-за других зрителей.

### Почему счётчик может застрять

В текущем `useChannelPage` итоговое число вычисляют через `Math.max` для локального результата и состояния комнаты. Пусть в комнате 12 подписчиков. После выхода одного человека HTTP возвращает 11. Если в Redux осталось 12, `Math.max(11, 12)` вернёт 12. В `FollowUseCase.unfollow` нет симметричного оповещения комнаты.

**Задача на проектирование.** Предложи способ сохранить правильное число после уменьшения. Самый простой вариант — после изменения заново получить актуальный снимок и заменить старое значение в общем состоянии. Для нескольких вкладок можно ввести единое событие изменения счётчика с версией. Принимать следует более новую версию, какое бы число она ни содержала. Это предложение по доработке, исходники оставлены без изменений.

**Контрольный пример.** Получили `v7 → 12`, `v9 → 11`, `v8 → 13`. Итог — 11. Максимум по числу даст 13. Последнее по времени доставки тоже даст 13. Нужен порядок изменений на сервере.

<a id="lesson-13"></a>

## 13. Чат, Socket.IO и видеопоток

### Жизненный цикл комнаты

При входе `composables/useWatchChannel.ts` регистрирует текущий канал и присоединяется к комнате. При смене `channelId` очистка эффекта покидает предыдущую комнату. Общее соединение принадлежит приложению. Уход с одной страницы не должен снимать подписки других экранов.

```ts
export const useWatchChannel = (channelId: string | null): void => {
    const dispatch = useAppDispatch();

    useEffect(() => {
        if (channelId === null) {
            return undefined;
        }
        dispatch(channelChanged(channelId));
        joinChannel(channelId);
        return () => leaveChannel();
    }, [channelId, dispatch]);
};
```

Контракт сервера — `src/core/events/events.ts`. Клиентская сторона — `lib/socket/socket.events.ts`, `models/realtime.ts`, `store/socket/eventMap.ts` и `store/socket/registerSocketListeners.ts`.

| Направление | Имя | Поля |
| --- | --- | --- |
| Клиент → сервер | `join_channel`, `leave_channel` | `channelId` |
| Клиент → сервер | `chat_send` | `channelId`, `text` |
| Сервер → клиент | `chat_message` | `id`, `channelId`, `userId`, `username`, `text`, `createdAt` |
| Сервер → клиент | `follow` | `channelId`, `userId`, `username`, `followersCount` |

Проверь границы каждого этапа. `useChat` очищает текст после отправки. `ChatGateway` читает пользователя и комнату из контекста соединения. `ChatUseCase` обрабатывает текст, проверяет ограничения, сохраняет сообщение и отправляет событие. `eventMap` вызывает `messageReceived` для получателя и для отправителя. Если добавить текст в массив ещё и по нажатию Enter, отправитель рискует увидеть дубль.

История читается через `GET /channel/:channelId/chat`. Для получения признака `hasMore` сервер запрашивает на одну запись больше размера страницы. Когда одновременно идут история и живые события, нужно уметь узнать одно сообщение в двух ответах. В изученной реализации событие получает `randomUUID()` отдельно после записи. Перед дедупликацией сравни его с id сохранённой строки. Надёжный контракт возвращал бы id и время из результата сохранения.

**Проверка.** Перейди по маршруту A → B → A в учебном интерфейсе. Одна новая реплика должна появиться один раз. Для очистки пары `socket.on(event, handler)` нужен `socket.off(event, handler)` с той же функцией.

### Как доходит видео

```text
OBS → RTMP → MediaMTX → HLS-манифест → сегменты → video
               │
               ├─ POST /stream/auth
               ├─ POST /stream/hooks/ready
               └─ POST /stream/hooks/not-ready
```

В Nest находится управление состоянием эфира, в MediaMTX — передача медиаданных. В `STREAM.md` сервера и `mediamtx.yml` описана локальная схема. События готовности обновляют `isLive`, периодическая сверка помогает восстановить состояние после пропущенного уведомления.

В React открой `lib/media/media.config.ts` и `composables/useHlsPlayer.ts`. Адрес плейлиста строится как `/{channelId}/index.m3u8` относительно HLS-хоста. Запрос манифеста и загрузка сегментов происходят отдельно. Первая попытка может получить 404, пока манифест готовится. Для повторов задержка растёт до пяти секунд. При смене канала нужно очистить таймеры и вызвать `destroy()` для старого экземпляра Hls.

**Практика без трансляции.** Нарисуй состояния `idle → loading → playing`, добавь `offline` и `error`. Объясни, откуда может взяться ситуация «чат работает, видео нет». Чат использует другое соединение, а признак `isLive` не гарантирует, что браузер уже загрузил плейлист.

<a id="lesson-14"></a>

## 14. Vue и Pinia на примере реферального кабинета

Для сравнения открой `refferal-program/refferal-project`. Здесь другая задача — партнёр хочет увидеть, какие ссылки приносят регистрации. Разберём два источника данных, которые легко спутать.

```text
src/router/router.ts → / → src/pages/DashBoard.vue
  onMounted → userStore.init()
    ├─ partnerService.getPartnerLinks() → linksData
    └─ statisticsStore.loadStatistics('month') → monthlyData
                                              → ActivityChart.vue
```

`src/api/service/partner.service.ts` вызывает `GET partner-program/partners/{partnerId}/link/referrals` и извлекает `response.data.items`. Метод `getMonthlyStats` из `src/api/service/statistic.service.ts` обращается к `partner-program/statistics/month` с параметрами `linkId`, `year`, `partnerId`, когда они заданы. Базовый URL устанавливает `src/plugins/axios/instance.ts`.

### Локальный фильтр и серверный отчёт

Открой `src/pages/DashBoard.vue`. В `filteredLinks` строка поиска сравнивается с URL и названием, а месяц — с префиксом `createdAt`. Значит, выбор января показывает ссылки, **созданные в январе**. Он не отвечает на вопрос «сколько переходов в январе получили все ссылки?». Ссылка за декабрь могла принести январские регистрации.

В `src/components/UI/ActivityChart.vue` изменения периода и ссылки приводят к загрузке статистики. При отладке считай вызовы из `userStore.init` и самого графика отдельно. У двух одинаковых запросов могут быть два разных инициатора.

### Задание на вычисляемые значения

Воспроизведём часть логики `src/stores/user.ts` на маленьком массиве.

```ts
import { computed, ref } from 'vue';

const links = ref([
  { name: 'Пост', views: 100, registrations: 10 },
  { name: 'Письмо', views: 10, registrations: 5 },
]);

const conversion = computed(() => {
  const views = links.value.reduce((sum, item) => sum + item.views, 0);
  const registrations = links.value.reduce((sum, item) => sum + item.registrations, 0);
  return views === 0 ? 0 : Number((100 * registrations / views).toFixed(1));
});

console.log(conversion.value); // 13.6
```

Почему не 30%? У первой ссылки конверсия 10%, у второй — 50%, но объём трафика разный. Общая конверсия равна `15 / 110 × 100`. Чтобы посчитать её только для видимых строк, замени исходный массив на `filteredLinks.value` в обоих вычислениях. Не меняй смысл метрики без уточнения подписи карточки.

| Задача | React | Vue |
| --- | --- | --- |
| Поле поиска | `useState` | `ref` и `v-model` |
| Производный список | Вычисление в рендере, при необходимости `useMemo` | `computed` |
| Реакция на внешний ресурс | `useEffect` с очисткой | `watch` с очисткой, `onMounted` и `onUnmounted` |
| Общее состояние | Redux Toolkit | Pinia |
| Идентичность строки | `key={link.id}` | `:key="link.id"` |

**Проверка.** Замени значения просмотров и регистраций у обеих строк на ноль. Результат должен остаться числом. Отдельно реши с владельцем метрики, показывать 0% или «нет данных» при нуле просмотров.

<a id="lesson-15"></a>

## 15. Проверки, сборка и выпуск

### Что проверять на каждом уровне

| Уровень | Пример | Наблюдаемый результат |
| --- | --- | --- |
| Функция | `parseFlag('false')` | Возвращает `false` |
| Use case | Повторный follow при `isNew = false` | Метод отдаёт состояние, повторного события нет |
| Репозиторий | Две записи одной пары | В таблице одна строка |
| Контракт | `GET /tags?limit=201` | HTTP 400 |
| React | Старый запрос завершился позже | На экране данные нового ключа |
| GraphQL, учебный стенд | Ответ с `errors` | Экран показывает ошибку вместо ложного пустого списка |
| Vue | 15 регистраций на 110 просмотров | Конверсия 13,6% |

В Nest подмени `IDataServices`, доставку событий и остальные внешние зависимости тестовыми объектами. Это позволит отдельно проверить, что решение отправить событие зависит от факта создания записи. Реальную уникальность подтверждай интеграционным тестом с отдельной PostgreSQL.

### Команды из package.json

Выполняй каждую строку только из соответствующего приложения. Таблица описывает команды для разработки. Она не является отчётом об их запуске.

| Проект | Команды |
| --- | --- |
| Nest | `npm test`, `npm run test:e2e`, `npm run build` |
| Next | `npm run typecheck`, `npm run lint`, `npm run build` |
| Vue | `npm run type-check`, `npm run lint`, `npm run build` |

У двух фронтендов нет скрипта `test`. В серверном проекте посмотри, какие файлы ищет Jest. Если unit-набор пуст, `No tests found` означает отсутствие выполненных проверок. Файл `test/auth-flow.e2e-spec.ts` использует БД и Redis и удаляет служебные ключи лимитов при подготовке. Запускай его с изолированными тестовыми сервисами. При отладке регистрации проследи, как `FakeMailService` подменяет отправку письма.

### Как собрать CI для этой системы

1. Воспроизвести окружение из lock-файла отдельно для каждого приложения. Не пересылать локальный `.env` в артефакты сборки.
2. Для Nest сгенерировать Prisma Client. Выполнить статические проверки без автоисправления и unit-тесты.
3. Поднять одноразовую БД и Redis, применить миграции и выполнить e2e. Для интерфейсов запустить соответствующие команды проверки типов и линтера.
4. Собрать приложения. Убедиться, что публичные адреса Next и Vite заданы до сборки. Проверить доступность API по адресу, который видит браузер пользователя.
5. Перед выпуском проверить совместимость старого клиента и новой схемы. Сначала добавить и заполнить новое поле, затем перевести читателей, и только после этого убирать старое.
6. После выпуска проверить каталог, вход, подписку и получение события на тестовой учётной записи. Для отката определить совместимый образ и версию схемы заранее.

В сервере есть `Dockerfile`, `docker-compose.prod.yml` и `DEPLOY.md`. Сравни их с локальным Compose. В React и Vue есть `netlify.toml`. Отдельно проверь, куда ведут API, Socket.IO и HLS. Работающая главная страница говорит только о доступности этой страницы.

### Что было в первоначальном плане

Для загрузки файлов в проекте есть S3-совместимое хранилище MinIO. Начни с `services/user.service.ts` на фронте и `POST /user/avatar` на сервере. Сравни отправку `FormData` с JSON и проверь, кто формирует multipart boundary. Ключ доступа к хранилищу остаётся на сервере.

Kafka, Kubernetes и мобильное приложение были идеями для продолжения. Прежде чем добавлять их, сформулируй отдельную задачу. Например, для мобильного клиента сначала опиши контракт каталога, сессии и повторного подключения. Для фоновых событий определи, какая потеря события недопустима и как обработать повторную доставку.

<a id="lesson-16"></a>

## 16. Итоговая работа — поиск категорий

**Задача.** На странице из главы 9 при вводе строки искать категории по всему серверному справочнику. Сохранить загрузку начального списка, показать пустой результат и ошибку отдельно. Новые серверные маршруты для REST-варианта не требуются.

### Шаг 1. Уточнить границы API

Выполни два чтения на локальной учебной базе.

```bash
curl -i 'http://localhost:4000/tags?kind=CATEGORY&limit=5'
curl -i 'http://localhost:4000/tags?kind=CATEGORY&search=music&limit=5'
```

Проверяется `title`, а не `slug`. Если в справочнике заголовок «Музыка», поиск по `music` не обязан его вернуть. Для воспроизводимой проверки скопируй часть реального заголовка из первого ответа.

### Шаг 2. Расширить сервис без поломки вызовов

Учебный вариант файла `services/tag.service.ts`. Новое поле необязательно, поэтому старые вызовы с одним аргументом сохраняются.

```ts
import { api } from '@services/api/api';
import type { Tag, TagKind } from '@models/tag';

export const TagService = {
  async list(kinds: TagKind[], search = ''): Promise<Tag[]> {
    const { data } = await api.get<Tag[]>('/tags', {
      params: {
        kind: kinds.length ? kinds.join(',') : undefined,
        search: search.trim() || undefined,
        limit: 200,
      },
    });
    return data;
  },
};
```

Для пустого списка видов пример пропускает параметр `kind`, поэтому сервер сможет вернуть теги любого вида. Для нашего экрана передавай `['CATEGORY']`. До внедрения убедись, что такое поведение подходит остальным потребителям.

### Шаг 3. Отделить текст ввода от отправляемого запроса

Создай учебный хук `composables/useCategorySearch.ts`. Пока человек печатает, значение поля обновляется сразу. Значение для запроса меняется через 300 мс после последней правки.

```ts
'use client';

import { useEffect, useState } from 'react';
import { useFetch } from '@composables/useFetch';
import { TagService } from '@services/tag.service';

export function useCategorySearch() {
  const [query, setQuery] = useState('');
  const [term, setTerm] = useState('');

  useEffect(() => {
    const timer = setTimeout(() => setTerm(query.trim()), 300);
    return () => clearTimeout(timer);
  }, [query]);

  const result = useFetch(
    'tags:CATEGORY:' + term,
    () => TagService.list(['CATEGORY'], term)
  );
  return { query, setQuery, waiting: query.trim() !== term, ...result };
}
```

В `useFetch` смена ключа перезапускает запрос. Если добавишь переключатель вида, включи его в ключ. Иначе при неизменной строке поиска результат прошлого вида останется текущим.

### Шаг 4. Оставить поле ввода на экране

В первой версии поиск был локальным, и ранний `return` при загрузке не мешал печатать. Теперь каждый новый запрос вызывает загрузку. Если вернуть только спиннер, браузер удалит поле ввода и потеряет фокус. Оставим форму на месте и заменим только область результатов.

```tsx
'use client';

import { useCategorySearch } from '@composables/useCategorySearch';

export default function CategorySearchPage() {
  const { query, setQuery, data, waiting, isLoading, error, reload } =
    useCategorySearch();
  const busy = waiting || isLoading;
  return (
    <main>
      <h1>Категории</h1>
      <label>Поиск по названию
        <input maxLength={50} value={query}
          onChange={event => setQuery(event.target.value)} />
      </label>
      <button onClick={() => setQuery('')}>Очистить</button>
      <section aria-live="polite" aria-busy={busy}>
        {busy ? <p>Ищем…</p>
          : error !== null ? <p role="alert">{error} <button onClick={reload}>Повторить</button></p>
          : !data?.length ? <p>{query.trim() ? 'Совпадений нет' : 'Каталог пуст'}</p>
          : <ul>{data.map(tag => <li key={tag.id}>{tag.title}</li>)}</ul>}
      </section>
    </main>
  );
}
```

### Приёмка

- [ ] При открытии видны только категории. Вход для чтения справочника не требуется.
- [ ] Во время ввода фокус остаётся в поле поиска.
- [ ] Если ввести три буквы с интервалом 100 мс, после начальной загрузки уходит один дополнительный запрос.
- [ ] Если ответ на первую строку опоздал, он не перезаписывает второй результат.
- [ ] Пробелы в начале и конце не меняют смысл запроса.
- [ ] Пустой ответ, ошибка сети и ожидание выглядят по-разному.
- [ ] Кнопка повтора повторяет текущую строку. Очистка возвращает каталог.
- [ ] Старые вызовы в онбординге и настройках работают с одним аргументом.
- [ ] На GraphQL-стенде для аналогичной функции добавлены аргумент `search`, переменная операции и передача фильтра в репозиторий. Исходная схема главы 10 поиска ещё не содержит.

### Итоговая самопроверка

| Вопрос | Короткий ответ |
| --- | --- |
| Почему `limit` в query требует преобразования? | В URL он передан текстом. DTO приводит его и проверяет границы. |
| Где контролировать уникальность пары? | В БД. Блокировка кнопки влияет только на один интерфейс. |
| Почему пропадают каналы с нулём подписок? | Из-за внутреннего соединения или фильтра правой стороны в `WHERE`. |
| Чем отличаются `Tag` и `TagCard`? | Первый описывает ответ REST-каталога, второй — конкретную выборку полей. |
| Можно ли заменить выборку полей GraphQL на `SELECT *` без последствий? | API может вернуть нужную форму, но БД и сервер прочтут лишние данные. |
| Почему HTTP 200 не гарантирует готовую карточку? | Нужно проверить тело, включая `errors` GraphQL и допустимые `null`. |
| Что очищать при уходе с канала? | Принадлежащие экрану комнату, таймеры, медиаресурсы и обработчики. |
| Почему график за январь отличается от списка январских ссылок? | Период активности и дата создания сущности — разные измерения. |

### Куда смотреть дальше

- [React — синхронизация через эффекты](https://react.dev/learn/synchronizing-with-effects) и локальное руководство Next в `node_modules/next/dist/docs/01-app/01-getting-started/`.
- [Nest — модули](https://docs.nestjs.com/modules) и [динамические модули](https://docs.nestjs.com/fundamentals/dynamic-modules).
- [PostgreSQL — учебник](https://www.postgresql.org/docs/15/tutorial.html) и [параметризация запросов](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html).
- [MDN — развитие HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Evolution_of_HTTP) и [Vue — вычисляемые свойства](https://vuejs.org/guide/essentials/computed.html).
- [Backend Roadmap](https://roadmap.sh/backend) и [Frontend Roadmap](https://roadmap.sh/frontend) для выбора следующей темы.
