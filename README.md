# Практична робота з Docker, Express та MongoDB

**Автор:** Oleksandr Komnatskyi  
**Тема:** Контейнеризація Express додатка з MongoDB  
**Технології:** Docker, Docker Compose, Express.js, MongoDB  

---

## **Опис проекту** 📋

Це практична робота з Docker, що базується на основі створеного та робочого Express сервера з попереднього проекту. Проект демонструє створення, конфігурування та запуск Express-додатків у Docker контейнерах з інтеграцією MongoDB за допомогою Docker Compose.

**Мета завдання:** Навчитися створювати, конфігурувати та запускати Express-додатки у Docker контейнерах, інтегруючи їх з базою даних MongoDB за допомогою Docker Compose.

## **Структура проекту** 📁

```
hw04-mongodb-docker/
├── Dockerfile                    # Конфігурація Docker контейнера
├── docker-compose.yml           # Оркестрація сервісів
├── .dockerignore               # Файли для виключення з образу
├── .env.docker                 # Environment змінні для Docker
├── package.json                # Залежності Node.js
├── src/
│   ├── server.mjs             # Express сервер з грацефульним shutdown
│   ├── config/
│   │   ├── database.mjs       # Підключення до MongoDB
│   │   └── passport.mjs       # Конфігурація аутентифікації
│   ├── controllers/           # Бізнес логіка
│   ├── models/               # Моделі даних для MongoDB
│   ├── routes/               # API маршрути
│   ├── middleware/           # Проміжне ПЗ
│   └── views/                # Шаблони Pug/EJS
└── public/                   # Статичні файли
```

---

## **Інструкція з розгортання Docker контейнера** 🚀

### **Передумови**

1. **Встановіть Docker Desktop**
   - Завантажте з https://www.docker.com/products/docker-desktop
   - Увімкніть віртуалізацію в BIOS (Intel VT-x / AMD-V)
   - Перезапустіть систему після встановлення

2. **Перевірте встановлення:**
   ```bash
   docker --version
   docker compose version
   ```

### **Крок 1: Клонування та підготовка**

```bash
# Перейдіть до директорії проекту
cd hw04-mongodb-docker

# Перевірте наявність необхідних файлів
ls -la
```

**Очікувані файли:**
- `Dockerfile` - конфігурація контейнера додатка
- `docker-compose.yml` - оркестрація сервісів
- `.env.docker` - змінні середовища для контейнерів

### **Крок 2: Запуск Docker Compose**

```bash
# Запустіть всі сервіси (Express + MongoDB)
docker compose up --build

# Або у фоновому режимі
docker compose up -d --build
```

**Очікувані повідомлення:**
```
✅ MongoDB готовий до підключень
🚀 Server is running on port 3000
🌐 http://localhost:3000
```

### **Крок 3: Перевірка запущених контейнерів**

```bash
# Перевірте статус контейнерів
docker compose ps

# Переглядайте логи в реальному часі
docker compose logs -f app
```

---

## **Тестування сервера** 🧪

### **1. Перевірка доступності додатка**

**Відкрийте браузер:**
```
http://localhost:3000
```

**Очікуваний результат:**
- Головна сторінка Express додатка
- Форма авторизації або дашборд
- Відсутність помилок у логах

### **2. Тестування автоматичної синхронізації коду**

Завдяки volumes у docker-compose.yml, зміни в коді відобразяються автоматично:

1. **Відкрийте файл для редагування:**
   ```bash
   # Приклад: додайте console.log в контролер
   echo 'console.log("🔄 Код оновлено:", new Date());' >> src/controllers/HomeController.mjs
   ```

2. **Перевірте логи контейнера:**
   ```bash
   docker compose logs -f app
   ```

3. **Оновіть браузер** - зміни мають бути видимі без перезапуску контейнера

### **3. Тестування підключення до MongoDB**

**Перевірте логи MongoDB:**
```bash
docker compose logs mongodb
```

**Тестові дії:**
- Спробуйте зареєструватися на сайті
- Авторизуйтеся з тестовими даними
- Перевірте створення/читання даних

---

## **Конфігурація Docker** ⚙️

### **Основні конфігураційні файли:**

- **`Dockerfile`** - конфігурація образу Express додатка з Node.js LTS
- **`docker-compose.yml`** - оркестрація сервісів (app + MongoDB) з налаштуваннями мережі та volumes
- **`.dockerignore`** - файли для виключення з Docker образу (node_modules, .git, .env)
- **`.env.docker`** - змінні середовища для контейнерів (MONGODB_URI, NODE_ENV, PORT)

---

## **Корисні команди Docker** 🛠️

### **Управління контейнерами:**

```bash
# Запуск сервісів
docker compose up --build

# Запуск у фоновому режимі
docker compose up -d --build

# Зупинка всіх сервісів
docker compose down

# Перезапуск конкретного сервісу
docker compose restart app

# Перегляд логів
docker compose logs app
docker compose logs mongodb
docker compose logs -f app  # в реальному часі
```

### **Діагностика:**

```bash
# Статус контейнерів
docker compose ps

# Підключення до контейнера
docker compose exec app sh
docker compose exec mongodb mongosh

# Інформація про образи
docker images

# Очищення системи
docker system prune
```

### **Перегляд ресурсів:**

```bash
# Використання ресурсів
docker stats

# Інспекція контейнера
docker compose exec app env
```

---

## **Можливі проблеми та рішення** 🚨

### **Проблема: "Virtualization support not detected"**

**Рішення:**
1. Увімкніть віртуалізацію в BIOS (Intel VT-x / AMD-V)
2. Використайте WSL 2 backend в Docker Desktop
3. Альтернативно - локальний запуск без Docker

### **Проблема: Порт 3000 зайнятий**

**Рішення:**
```bash
# Зміна порту в docker-compose.yml
ports:
  - "3001:3000"  # використати порт 3001 замість 3000
```

### **Проблема: MongoDB не запускається**

**Рішення:**
```bash
# Очистити volumes та перезапустити
docker compose down -v
docker compose up --build
```

### **Проблема: Код не оновлюється автоматично**

**Рішення:**
```bash
# Перевірити volumes в docker-compose.yml
# Перезапустити контейнер
docker compose restart app
```

---

## **Технічні особливості** 📋

### **Коректний Shutdown**

Сервер налаштований для коректного завершення роботи:
- Обробка сигналів SIGINT/SIGTERM
- Закриття MongoDB підключення
- 5-секундний таймаут для примусового завершення

### **Volumes для розробки**

Налаштована синхронізація між локальною системою та контейнером:
- `./src:/app/src` - код сервера
- `./views:/app/views` - шаблони
- `./public:/app/public` - статичні файли
- `/app/node_modules` - виключено з синхронізації

### **Environment змінні**

Контейнер використовує `.env.docker` для конфігурації:
- `MONGODB_URI` - підключення до MongoDB контейнера
- `NODE_ENV=development` - режим розробки
- `PORT=3000` - порт додатка

---

**Результат:** Повністю контейнеризований Express додаток з MongoDB, готовий для розробки та деплою.