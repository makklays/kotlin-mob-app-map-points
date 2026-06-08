# Kotlin Android - Map Points

📁 Архитектурная структура папок

```
com.techmatrix18.mappoints/
│
├── data/                         # СЛОЙ ДАННЫХ (Data Layer)
│   ├── database/                 # Локальная база данных (Room)
│   │   ├── AppDatabase.kt        # Главный класс базы данных
│   │   └── UserDao.kt            # SQL-запросы к базе (DAO)
│   │
│   ├── network/                  # Всё, что связано с интернетом (Бэкенд)
│   │   ├── ApiClient.kt          # Настройка библиотеки (Retrofit / Ktor)
│   │   └── ApiService.kt         # Интерфейс запросов к вашему серверу
│   │
│   ├── model/                    # Модели данных (Сущности)
│   │   ├── entity/               # Таблицы для локальной базы данных (@Entity)
│   │   │   └── UserEntity.kt
│   │   └── dto/                  # Модели для ответов из интернета (Data Transfer Object)
│   │       └── UserResponse.kt
│   │
│   └── repository/               # РЕПОЗИТОРИИ
│       ├── UserRepository.kt     # Интерфейс репозитория
│       └── UserRepositoryImpl.kt # Логика: когда брать данные из сети, а когда из базы
│
├── ui/                           # СЛОЙ ИНТЕРФЕЙСА (UI Layer)
│   ├── screens/                  # Экранные «Сцены» (Вместо HTML)
│   │   ├── home/                 # Главный экран
│   │   │   └── HomeScreen.kt
│   │   ├── map/                  # Экран с картой
│   │   │   └── MapScreen.kt
│   │   └── users/                # Экран со списком пользователей
│   │       ├── SystemUsersScreen.kt
│   │       └── SystemUsersViewModel.kt # Логика экрана (держит состояние, таймер)
│   │
│   ├── components/               # Переиспользуемые элементы (Кнопки, карточки)
│   │   └── UserRow.kt            # Строка таблицы пользователя
│   │
│   └── theme/                    # Стили, цвета, шрифты приложения
│       ├── Color.kt
│       ├── Theme.kt
│       └── Type.kt
│
└── MainActivity.kt               # Входная точка (Запускает главный экран навигации)
```
