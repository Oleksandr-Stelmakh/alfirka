# Карта проекта Alfirka

Справочный документ для дальнейшей разработки. Описано только то, что было открыто и связано по файлам проекта. Если связь или функция проверена не до конца, это указано отдельно.

Ничего, кроме этого файла, при составлении карты не изменялось.

## 1. Общая архитектура и технологии

Alfirka — действующий сайт зефирных букетов и кофейни.

- Сервер: Laravel 13, PHP 8.3 (`composer.json`).
- Страницы: Vue 3 через Inertia.js. Отдельного `routes/api.php` нет. Laravel отдаёт имя Vue-страницы и данные.
- Ссылки на маршруты во Vue строит Ziggy: вызов `route('имя')`.
- Сборка: Vite. Точки входа: `resources/css/app.css` и `resources/js/app.js` (`vite.config.js`).
- Стили: Tailwind CSS 4 (`@tailwindcss/vite` в `package.json`, импорт в `resources/css/app.css`).
- В зависимостях фронтенда также есть `lucide-vue-next`. Где именно эти иконки используются на страницах, при обходе не проверялось.
- HTML-каркас один: `resources/views/app.blade.php`. В нём подключаются иконки, манифест, Open Graph, `@routes`, Vite и `@inertia`.
- Точка входа Vue: `resources/js/app.js`. Имя страницы из Laravel (`Gallery/Index`) ищется как `resources/js/Pages/Gallery/Index.vue`.
- Общие данные всех Inertia-страниц задаёт `app/Http/Middleware/HandleInertiaRequests.php`.
- Очередь используется для уведомлений о заказе: `app/Jobs/SendTelegramNotification.php` и `app/Jobs/SendEmailNotification.php`.

## 2. Структура основных папок

| Папка | Назначение |
|---|---|
| `app/Http/Controllers` | Публичные страницы каталога и товара, приём заказа |
| `app/Http/Controllers/Admin` | Вход, панель, товары, варианты, фото, администраторы, объявление |
| `app/Models` | Товары, варианты, фото, заказы, позиции заказа, пользователи, визиты, объявление |
| `app/Services` | Сборка заказа, Telegram, картинка карточки заказа |
| `app/Jobs` | Отложенная отправка заказа в Telegram и на почту |
| `app/Http/Middleware` | Общие данные Inertia, учёт визитов, проверка администратора |
| `app/Http/Requests` | Проверка формы заказа: `StoreOrderRequest.php` |
| `app/Mail` | Письмо о заказе: `OrderCreatedMail.php` (файл найден, текст письма построчно не разбирался) |
| `routes/web.php` | Все маршруты сайта |
| `routes/console.php` | Только стандартная команда `inspire` |
| `database/migrations` | 19 миграций |
| `database/seeders` | `DatabaseSeeder` вызывает `BouquetsSeeder`. Содержимое сидера букетов построчно не разбиралось |
| `resources/js/Pages` | Страницы Inertia сайта и админки |
| `resources/js/Components` | Блоки страниц |
| `resources/js/Composables` | Корзина в браузере и тема оформления |
| `resources/js/Layouts` | Оболочка сайта `MainLayout.vue` |
| `resources/js/utils` | `slugify.js` (файл есть, логика построчно не разбиралась) |
| `resources/css/app.css` | Подключение Tailwind, тёмная тема, правка автозаполнения полей |
| `resources/views` | Каркас `app.blade.php`. Также есть шаблон письма `emails/order-created.blade.php` (построчно не разбирался) и стандартный `welcome.blade.php` |
| `config` | Настройки Laravel. Проверен диск `public` в `config/filesystems.php`: корень `storage/app/public` |
| `tests` | Стандартные примеры Laravel: `tests/Feature/ExampleTest.php`, `tests/Unit/ExampleTest.php`, `tests/TestCase.php`. Сценарии магазина в этих файлах не просматривались построчно |

Служебный адрес `/up` подключён в `bootstrap/app.php` как проверка, что приложение живо.

## 3. Основные маршруты и контроллеры

Файл маршрутов: `routes/web.php`.

### Публичный сайт

| Адрес | Имя | Кто отвечает | Что отдаёт |
|---|---|---|---|
| `GET /` | `home` | замыкание в `routes/web.php` | `Home/Index`, без данных из базы |
| `GET /gallery` | `gallery` | `CatalogController@index` | `Gallery/Index` и список товаров |
| `GET /coffee-shop` | `coffee-shop` | замыкание | `CoffeeShop/Index`, без данных из базы |
| `GET /about` | `about` | замыкание | `About/Index`, без данных из базы |
| `GET /contacts` | `contacts` | замыкание | `Contacts/Index`, без данных из базы |
| `GET /products/{slug}` | `products.show` | `App\Http\Controllers\ProductController@show` | `Product/Show` и один товар |
| `GET /cart` | `cart.index` | замыкание | `Cart/Index`, без данных из базы |
| `POST /orders` | `orders.store` | `OrderController@store` | не страница, а возврат назад с сообщением об успехе |

Меню сайта задано в `resources/js/Components/Common/Header.vue`: Головна, Каталог, Кав'ярня, Про нас, Контакти.

### Админка

Вход и выход не входят в группу с проверкой администратора:

| Адрес | Имя | Контроллер |
|---|---|---|
| `GET /admin/login` | `admin.login` | `Admin\AuthController@showLogin` |
| `POST /admin/login` | `admin.login.store` | `Admin\AuthController@login` |
| `POST /admin/logout` | `admin.logout` | `Admin\AuthController@logout` |
| `GET /admin` | `admin.dashboard` | `Admin\DashboardController@index`, middleware `admin` |

Остальные адреса админки собраны в группу с префиксом `/admin`, именем `admin.` и middleware `admin`:

- объявление: `GET /admin/announcements`, `PUT /admin/announcements`;
- администраторы: список, создание, сохранение, редактирование, обновление, удаление;
- товары: список, создание, сохранение, редактирование, обновление, удаление;
- варианты товара: создание, сохранение, редактирование, обновление, удаление внутри `/admin/products/{product}/variants`;
- общие фото товара: загрузка, назначение главного, удаление;
- фото варианта: загрузка, назначение главного, удаление.

Проверка `admin` находится в `app/Http/Middleware/AdminMiddleware.php`. Если пользователь не вошёл, его отправляют на `admin.login`. Если вошёл, но `is_admin` ложно, ответ 403.

В `bootstrap/app.php` к веб-группе добавлены `HandleInertiaRequests` и `TrackSiteVisit`. Псевдоним `admin` указывает на `AdminMiddleware`.

## 4. Модели и связи между ними

Проверены файлы в `app/Models`.

### Product (`app/Models/Product.php`)

Поля, которые можно массово заполнять: `slug`, `title`, `description`, `full_description`, `badge`, `is_active`, `sort_order`.

- `variants()` — много `ProductVariant`.
- `images()` — много `ProductImage`, но только строки, у которых `product_variant_id` пустой. Фото вариантов эта связь не возвращает.

### ProductVariant (`app/Models/ProductVariant.php`)

Поля: `product_id`, `name`, `box_size`, `flowers_count`, `price`, `sort_order`.

- `product()` — принадлежит товару.
- `images()` — много `ProductImage` этого варианта.

### ProductImage (`app/Models/ProductImage.php`)

Поля: `product_id`, `product_variant_id`, `path`, `is_main`, `sort_order`.

- `product()` — принадлежит товару.
- `variant()` — принадлежит варианту по полю `product_variant_id`. Вариант может отсутствовать: тогда это общее фото товара.

### Order (`app/Models/Order.php`)

Поле `UPDATED_AT` отключено: у заказа нет обновления времени изменения.

Заполняемые поля: `name`, `phone`, `email`, `comment`, старые поля `product_variant_id`, `bouquet_slug`, `bouquet_title`, `size`, `price`, а также `total_price`.

- `items()` — много `OrderItem`.

### OrderItem (`app/Models/OrderItem.php`)

Хранит снимок позиции: товар, вариант, фото, названия, размер коробки, количество цветов, путь к фото, количество, цена за штуку и сумма строки.

- `order()`, `product()`, `variant()`, `image()`.

Связи с товаром, вариантом и фото могут оборваться: в миграции `order_items` эти внешние ключи nullable и при удалении родителя ставятся в `null`. Названия при этом остаются в текстовых полях. Это видно по миграции `database/migrations/2026_11_06_120000_create_order_items_table.php` и по комментарию в ней.

### User (`app/Models/User.php`)

Обычная модель входа Laravel. В списке заполняемых полей только `name`, `email`, `password`. Поле `is_admin` туда не входит. Оно приводится к boolean. Скрыты `password` и `remember_token`.

### SiteAnnouncement (`app/Models/SiteAnnouncement.php`)

Поля: `message`, `starts_at`, `ends_at`, `theme`, `is_enabled`, `can_be_closed`. Даты и два флага приводятся к типам даты и boolean. Связей с другими моделями в файле нет.

### SiteVisit (`app/Models/SiteVisit.php`)

Поля: `session_id`, `visit_date`. Связей с другими моделями в файле нет.

### Категории

Таблицы категорий в моделях нет. Миграция `database/migrations/2026_11_02_135302_remove_categories_and_category_id_from_products.php` удаляет внешний ключ `products.category_id`, само поле и таблицу `categories`.

## 5. Frontend: страницы, компоненты, Composables и Layouts

Страницы лежат в `resources/js/Pages`. Оболочка сайта — `resources/js/Layouts/MainLayout.vue`: шапка, основная область, подвал. Проп `fullScreen` убирает верхний отступ у `main`.

Оболочка админки — не Layout, а компонент `resources/js/Components/Admin/AdminLayout.vue`: шапка админки, боковое меню, вспышки успеха и ошибки.

### Страницы сайта

| Файл | Что показывает |
|---|---|
| `Pages/Home/Index.vue` | `Hero`, `Features`, `GalleryPreview`, `Process`, `CoffeeShopPreview`. Товары с сервера на эту страницу не приходят |
| `Pages/Gallery/Index.vue` | `GalleryCatalog` со списком `products` |
| `Pages/Product/Show.vue` | `ProductPage` с объектом `product` |
| `Pages/Cart/Index.vue` | корзина и форма `ProductOrderForm`. Страница построчно не разбиралась, проверены импорты и место, где считается цена на экране |
| `Pages/CoffeeShop/Index.vue` | `CoffeeShopPage` без props с сервера |
| `Pages/About/Index.vue` | файл есть. Состав блоков построчно не разбирался |
| `Pages/Contacts/Index.vue` | файл есть. Состав блоков построчно не разбирался |

### Страницы админки

Файлы есть и привязаны к контроллерам. Разметка форм построчно не разбиралась:

- `Pages/Admin/Auth/Login.vue`
- `Pages/Admin/Dashboard.vue`
- `Pages/Admin/Products/Index.vue`, `Create.vue`, `Edit.vue`
- `Pages/Admin/ProductVariants/Create.vue`, `Edit.vue`
- `Pages/Admin/Admins/Index.vue`, `Create.vue`, `Edit.vue`
- `Pages/Admin/Announcements/Edit.vue`

### Компоненты, которые проверены по коду

- `Components/Common/Header.vue` — меню, ссылка на Instagram `https://www.instagram.com/alfirka_if/`, корзина через `useCart`, переключатель темы, мобильное меню, `AnnouncementBar`.
- `Components/Common/AnnouncementBar.vue` — полоса объявления. Полностью прочитан шаблон начала файла; логика показа и закрытия ниже по файлу не дочитывалась.
- `Components/Gallery/GalleryCatalog.vue` — сетка карточек или текст «Наразі композицій немає».
- `Components/Gallery/BouquetCard.vue` — карточка товара и переход на `products.show`.
- `Components/Product/ProductPage.vue` — галерея, описание, выбор варианта, добавление в корзину.
- `Components/Product/ProductGallery.vue` — большое фото, стрелки, миниатюры.
- `Components/Product/ProductOrderForm.vue` — отправка заказа через `router.post(route("orders.store"), ...)`. Остальная разметка формы построчно не разбиралась.
- `Components/Admin/AdminSidebar.vue` — пункты: Панель керування, Товари, Адміністратори, Оголошення на сайті.
- `Components/Admin/AdminLayout.vue` — каркас админки и вспышки.

Остальные компоненты в `Components/Home`, `Components/About`, `Components/CoffeeShop`, `Components/Contacts`, `Components/UI`, `Components/Icons` найдены по именам файлов. Их внутренний код построчно не разбирался, кроме того, что главная страница их подключает, а кофейня подключает `CoffeeShopPage`.

### Composables

`resources/js/Composables/useCart.js`

- Общее состояние корзины для всего приложения.
- Ключ в `localStorage`: `alfirka-cart`.
- Позиции сливаются, если совпадают вариант и фото (`variantId` и `imageId`).
- Количество одной позиции ограничено от 1 до 99.
- Сумма в корзине считается на экране. В комментарии файла сказано, что окончательную стоимость считает сервер.
- `hasInvalidItems` истинен, если у позиции нет `variantId` или `imageId`.

`resources/js/Composables/useTheme.js`

- Режимы `light`, `dark`, `system`.
- Выбор хранится в `localStorage` под ключом `alfirka-theme-mode`.
- На `<html>` вешается или снимается класс `dark`.
- `initTheme()` вызывается в `resources/js/app.js` до монтирования приложения.

## 6. Как данные проходят от базы данных до отображения на сайте

Общий путь для страниц с данными из базы:

1. Браузер открывает адрес из `routes/web.php`.
2. Контроллер читает модели.
3. Для фото вызывается `Storage::url`, чтобы отдать браузеру адрес файла, а не внутренний путь диска.
4. `Inertia::render` передаёт имя страницы и данные.
5. `HandleInertiaRequests` добавляет ко всем страницам вспышки `flash.success` и `flash.error`, а также `siteAnnouncement`.
6. `app.js` находит Vue-файл в `Pages` и показывает его внутри данных Inertia.
7. Страница передаёт данные в компоненты.

Объявление для полосы на сайте берётся так: запись `site_announcements` с `id = 1`, `is_enabled = true` и `ends_at` позже текущего времени. Если записи нет, на фронтенд уходит `null`. В объект попадают `id`, `message`, `starts_at`, `ends_at`, `theme`, `can_be_closed`, `updated_at`.

Визиты пишет `TrackSiteVisit` на каждый веб-запрос, адрес которого не начинается с `admin/`. Создаётся одна запись на пару `session_id` и сегодняшняя дата (`firstOrCreate`). Уникальность этой пары задана миграцией `2026_09_14_144928_create_site_visits_table.php`.

### Каталог

`CatalogController@index` выбирает товары с `is_active = true`, подгружает варианты и общие фото, сортирует по `sort_order`. Адреса фото проставляет и общим фото, и фото вариантов. Фото вариантов в этом контроллере в `with([...])` заранее не указаны: в запросе есть `variants` и `images`, но нет `variants.images`. При обходе `$variant->images` Laravel догружает их отдельно. На странице товара (`ProductController@show`) `variants.images` подгружаются сразу.

### Страница товара

`ProductController@show` ищет активный товар по `slug`. Если его нет, срабатывает `firstOrFail`. Дальше данные уходят в `Product/Show`.

### Заказ

1. Корзина живёт только в браузере (`useCart`).
2. `ProductOrderForm` отправляет `POST` на `orders.store`.
3. `StoreOrderRequest` проверяет имя, телефон, почту, комментарий и массив `items` (от 1 до 30 позиций). У позиции обязательны `variant_id`, `image_id` и `quantity` от 1 до 99. Цену с клиента сервер не принимает.
4. `OrderService::create` в транзакции заново находит вариант активного товара и фото, которое принадлежит этому товару и либо общее, либо этого варианта. Цену берёт из `product_variants.price`. Считает сумму. Создаёт `Order` и строки `OrderItem`.
5. Старые поля заказа заполняются первой позицией. `orders.size` получает первые 10 символов названия варианта (`mb_substr`).
6. `OrderController` ставит в очередь `SendTelegramNotification` и `SendEmailNotification`.
7. Ответ — `back()` с текстом «Ваше замовлення успішно відправлено!».

Письмо уходит только если включён `config('services.mail.notifications_enabled')`, адресат — `config('mail.from.address')`. Telegram-сообщение уходит только если включён `config('services.telegram.notifications_enabled')`. Оба задания делают до 3 попыток с паузами 10, 60 и 300 секунд. Текст сообщения Telegram и сборка картинки заказа в `TelegramService` и `OrderCardImageService` построчно не разбирались. Проверено, что `TelegramService` вызывает HTTP API Telegram и использует `OrderCardImageService`.

Главная, кофейня, «О нас», контакты и сама страница корзины из базы товары не читают. Корзина при открытии `/cart` восстанавливается из `localStorage`.

## 7. Каталог товаров, варианты, изображения и галерея

### Что хранится

Товар — это композиция: адрес `slug`, название, короткий и полный текст, бейдж, флаг активности, порядок.

Вариант — размер или исполнение: название до 50 символов, размер коробки, количество цветов, цена целым числом, порядок. Изначально `flowers_count` был числом. Миграции `2026_10_22_170702_change_flowers_count_to_string_in_product_variants_table.php` и `2026_11_18_154447_increase_box_size_and_flowers_count_length_in_product_variants_table.php` сделали `flowers_count` и `box_size` строками до 255 символов.

Фото лежат в одной таблице `product_images`.

- Общее фото товара: `product_variant_id` пустой.
- Фото варианта: заполнены и `product_id`, и `product_variant_id`.
- Файл сохраняется на диск `public` в папку `products` (`ProductImageController`).
- Разрешены jpg, jpeg, png, webp, размер до 10 МБ.
- Первое фото в своей группе становится главным (`is_main`). Если удалить главное, главным назначается следующее по `sort_order`, затем по `id`.

Удаление варианта удаляет его записи фото и файлы с диска `public`. Удаление товара в `Admin\ProductController@destroy` загружает связь `images()`. Эта связь не включает фото вариантов, поэтому в этом методе с диска удаляются только общие фото. Строки фото вариантов из базы уйдут каскадом вместе с товаром (`cascadeOnDelete` у `product_id` в миграции `product_images`). Удаляются ли при этом файлы фото вариантов с диска, в просмотренном коде `destroy` товара не видно.

### Как это видно на сайте

`BouquetCard` для картинки карточки берёт общее фото товара с `is_main`, иначе первое общее фото. Фото варианта на карточке каталога не используются. Подпись размера и количества цветов берётся у первого варианта в списке. Цена «Від» — минимальная цена среди вариантов.

`ProductGallery` при выборе варианта показывает его фото, если они есть. Если своих фото нет, показывает общие фото товара. Сначала выбирается фото с `is_main`, иначе первое. Стрелки и миниатюры переключают фото и передают родительской странице весь объект фото, включая `id`.

`ProductPage` по умолчанию выбирает первый вариант (`bouquet.variants[0]`). В корзину кладётся `productId`, `variantId`, `imageId`, название и данные для показа. Если нет выбранного варианта или фото, добавление не выполняется.

## 8. Административная панель

Вход: email и пароль, `Auth::attempt`. Сообщения об ошибках на украинском. После входа сессия обновляется и открывается `admin.dashboard`. Выход очищает сессию и возвращает на страницу входа.

`AdminMiddleware` не проверяет, что вошедший пользователь — администратор, на самих маршрутах входа и выхода. Панель и управление данными защищены middleware `admin`.

### Панель

`DashboardController@index` считает и отдаёт в `Admin/Dashboard`:

- визиты за сегодня и за месяц;
- визиты по месяцам, последние 6 месяцев, через `DATE_FORMAT`;
- заказы за сегодня и за месяц;
- сумму и среднее за месяц по полю `orders.price`, не по `total_price`;
- 5 последних заказов с полями `id`, `name`, `phone`, `bouquet_title`, `size`, `price`, `created_at`;
- 5 популярных названий за месяц по полю `bouquet_title`;
- график числа заказов по дням текущего месяца.

Позиции `order_items` панель в этом контроллере не читает.

### Товары и варианты

Список товаров сортируется по `sort_order`, затем по названию. Создание и обновление проверяют название, уникальный `slug`, описания, бейдж, активность и порядок. Сообщения валидации на украинском.

На странице редактирования товара подгружаются только общие фото и список вариантов. Фото вариантов на этой странице контроллер не подгружает. Они подгружаются на странице редактирования варианта.

Контроллер варианта проверяет, что вариант принадлежит этому товару, иначе 404. Контроллер фото так же проверяет, что фото относится к нужному товару и к общему набору или к нужному варианту.

### Администраторы

Список — пользователи с `is_admin = true`. Новый администратор создаётся как `User`, затем отдельно записывается `is_admin = true`. Пароль при создании обязателен, при редактировании необязателен, минимум 8 символов и подтверждение. Нельзя удалить свой аккаунт и нельзя удалить последнего администратора.

### Объявление

Одна запись с `id = 1`, метод `updateOrCreate`. Поля: текст до 2000 символов, начало и конец, цвет в виде `#` и 6 шестнадцатеричных знаков, включено ли объявление, можно ли его закрыть. Конец должен быть позже начала. Время разбирается в часовом поясе `config('app.timezone')`, по умолчанию в этом контроллере указан запасной пояс `Europe/Kyiv`. Фактическое значение в `config/app.php` при обходе не сверялось.

Пункты меню админки перечислены в `AdminSidebar.vue`.

## 9. Особенности, которые важно учитывать при изменении кода

- Новую страницу с данными из базы нужно проводить тем же путём: маршрут в `routes/web.php`, выборка в контроллере, файл в `resources/js/Pages`, куски экрана в `Components`. Отдельного API нет.
- Тексты интерфейса, которые уже проверены в контроллерах, `StoreOrderRequest` и компонентах каталога, написаны по-украински.
- Цену заказа нельзя брать из корзины браузера. Её заново читает `OrderService` из `product_variants.price`.
- Связь `Product::images()` скрывает фото вариантов. Выборка «все фото товара» через эту связь будет неполной.
- В каталоге фото вариантов догружаются при обращении к связи, а не одним заранее описанным `with('variants.images')`. На странице товара они подгружаются сразу.
- Карточка каталога показывает только общие фото. Свои фото варианта видны на странице товара.
- Заказ хранит и старые колонки одного букета, и таблицу `order_items` с общей суммой `total_price`. Старые колонки заполняются первой позицией. Панель считает деньги и популярность по старым полям `price` и `bouquet_title`.
- В миграции `order_items` поле `flowers_count` — целое число, а у варианта оно уже строка до 255 символов. Поле `box_size` у позиции заказа в той же миграции — строка 50 символов, у варианта уже 255. Поле `orders.size` — строка 10 символов. Как база ведёт себя при длинном тексте количества цветов, при обходе кода не запускалось.
- Объявление на сайте — всегда строка с `id = 1`, не список объявлений.
- `is_admin` не входит в fillable модели `User`. В `AdminController` флаг записывается отдельно после создания.
- Фото сохраняются на диск `public`. Для показа на сайте путь превращается через `Storage::url`.
- Письмо и Telegram ставятся в очередь. Сохранится ли заказ без работающей очереди, по коду контроллера видно, что запись заказа происходит до `dispatch`. Дойдёт ли уведомление сразу, зависит от очереди. Это в работающем окружении не проверялось.
- Визит пишется и на страницы без товаров, если адрес не из `admin/`.
- У модели `Order` нет `updated_at`.
- Категорий товаров в текущих моделях и маршрутах нет.
- Тесты магазина в просмотренных именах файлов `tests` не найдены. Содержимое примерных тестов построчно не читалось.

## 10. Что изучено не полностью

Полностью прочитаны и связаны между собой:

- `routes/web.php`, `routes/console.php`, `bootstrap/app.php`;
- все файлы в `app/Models`;
- все контроллеры в `app/Http/Controllers` и `app/Http/Controllers/Admin`;
- `HandleInertiaRequests`, `AdminMiddleware`, `TrackSiteVisit`;
- `StoreOrderRequest`, `OrderService`;
- начало заданий очереди и проверка флагов отправки в `SendEmailNotification` и `SendTelegramNotification`;
- `resources/js/app.js`, `resources/views/app.blade.php`, `resources/css/app.css`, `vite.config.js`;
- `useCart.js`, `useTheme.js`;
- страницы `Home/Index`, `Gallery/Index`, `Product/Show`, `CoffeeShop/Index`;
- `GalleryCatalog`, `BouquetCard`, `ProductPage`, `ProductGallery`, `Header`, `AdminSidebar`, `MainLayout`, начало `AdminLayout` и `AnnouncementBar`;
- миграции товаров, вариантов, фото, заказов, позиций заказа, визитов, объявлений, удаления категорий, смены типа `flowers_count` и длины `box_size`.

Изучено частично, без построчного разбора всего файла:

- `TelegramService` и `OrderCardImageService`;
- `OrderCreatedMail` и `resources/views/emails/order-created.blade.php`;
- `Pages/Cart/Index.vue` и `ProductOrderForm.vue` (проверена отправка на `orders.store` и связь с `useCart`);
- формы админки товаров, вариантов, администраторов, объявления и `Pages/Admin/Dashboard.vue`;
- блоки «О нас», контактов, меню кофейни и секции главной страницы кроме самого списка подключаемых компонентов;
- `AnnouncementBar.vue` после начала шаблона;
- `database/seeders/BouquetsSeeder.php`;
- стандартные миграции `users`, `cache`, `jobs` (имена файлов есть, тела не читались);
- конфиги, кроме диска `public` в `config/filesystems.php` и строки запасного часового пояса в контроллере объявления;
- `resources/js/utils/slugify.js`;
- тесты в `tests`.

Не открывались построчно: каталог `vendor`, собранные файлы фронтенда, загруженные фото в `storage`, файл `.env`.
