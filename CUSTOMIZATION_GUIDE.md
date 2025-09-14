# 🎨 Руководство по кастомизации сайта LuxuryCats

## 📖 Содержание
1. [Изменение изображений котов](#изменение-изображений-котов)
2. [Редактирование текстов](#редактирование-текстов)
3. [Настройка цветов и дизайна](#настройка-цветов-и-дизайна)
4. [Удаление/добавление функций](#удалениедобавление-функций)
5. [Управление базой данных](#управление-базой-данных)
6. [Настройка платежных систем](#настройка-платежных-систем)

---

## 🐱 Изменение изображений котов

### Замена существующих изображений:
1. **Загрузите новые изображения** в папку `src/assets/`
2. **Переименуйте файлы** или обновите импорты в файлах:
   - `src/pages/Index.tsx` - главная страница
   - `src/pages/Catalog.tsx` - каталог котов

### Пример замены изображения:
```typescript
// В файле src/pages/Index.tsx
import heroCat1 from "@/assets/your-new-hero-image.jpg";

// Замените существующий импорт на новый:
// import heroCat1 from "@/assets/hero-cat-1.jpg";
```

### Добавление новых котов в каталог:
1. Откройте `src/pages/Catalog.tsx`
2. Найдите массив `mockCats`
3. Добавьте нового кота:
```javascript
{ 
  id: 6, 
  name: "Новое имя", 
  breed: "Порода", 
  age: "X месяцев", 
  price: 200000, 
  image: yourNewImage, 
  gender: "Мальчик/Девочка", 
  status: "available" 
}
```

---

## ✏️ Редактирование текстов

### Главная страница (`src/pages/Index.tsx`):
- **Заголовок сайта**: строка 18 `LuxuryCats`
- **Основной текст**: строки 21-24
- **Названия секций**: ищите теги `<h2>` и `<h3>`

### Навигация (`src/components/layout/Navigation.tsx`):
```typescript
// Измените пункты меню в массиве:
const menuItems = [
  { name: "Ваш новый пункт", href: "/your-path" },
  // ... остальные пункты
];
```

### Страницы контента:
- `src/pages/AboutCats.tsx` - О котах
- `src/pages/AboutBreeders.tsx` - О заводчиках  
- `src/pages/Contacts.tsx` - Контакты
- `src/pages/Warranty.tsx` - Гарантии

---

## 🎨 Настройка цветов и дизайна

### Основные цвета (файл `src/index.css`):
```css
:root {
  /* Роскошные цвета - измените HSL значения */
  --luxury-gold: 45 100% 51%;           /* Золотой */
  --luxury-platinum: 0 0% 85%;          /* Платиновый */
  --luxury-emerald: 150 100% 40%;       /* Изумрудный */
  --luxury-sapphire: 220 100% 50%;      /* Сапфировый */
  --luxury-burgundy: 350 80% 40%;       /* Бордовый */
}
```

### Градиенты:
```css
--gradient-luxury-gold: linear-gradient(135deg, hsl(var(--luxury-gold)), hsl(var(--luxury-gold-light)));
```

### Тени и эффекты:
```css
--shadow-luxury-medium: 0 10px 30px -5px hsl(var(--luxury-gold) / 0.3);
```

### Конфигурация Tailwind (`tailwind.config.ts`):
- Добавляйте новые цвета в секцию `colors`
- Настраивайте анимации в `keyframes` и `animation`

---

## 🗑️ Удаление/добавление функций

### Удаление чата:
1. Уберите `<ChatWidget />` из `src/App.tsx`
2. Удалите файл `src/components/chat/ChatWidget.tsx`

### Удаление аутентификации:
1. Удалите `<AuthProvider>` из `src/App.tsx`
2. Уберите маршрут `/auth` из роутера
3. Удалите файлы:
   - `src/contexts/AuthContext.tsx`
   - `src/pages/Auth.tsx`

### Добавление новой страницы:
1. Создайте файл `src/pages/YourPage.tsx`:
```typescript
import React from "react";

const YourPage = () => {
  return (
    <div className="min-h-screen bg-gradient-hero pt-24 pb-12">
      <div className="max-w-4xl mx-auto px-4">
        <h1 className="text-4xl font-display font-bold text-luxury-gold">
          Ваша страница
        </h1>
      </div>
    </div>
  );
};

export default YourPage;
```

2. Добавьте маршрут в `src/App.tsx`:
```typescript
import YourPage from "@/pages/YourPage";
// ...
<Route path="/your-path" element={<YourPage />} />
```

---

## 💾 Управление базой данных

### Добавление котов через админ-панель:
1. Войдите как администратор
2. Перейдите в `/admin`
3. Используйте вкладку "Добавить котенка"

### Прямое редактирование в Supabase:
1. Зайдите в панель Supabase
2. Перейдите в "Table Editor"
3. Выберите нужную таблицу (`cats`, `orders`, etc.)
4. Редактируйте данные

### Создание нового заводчика:
```sql
INSERT INTO breeders (name, email, phone, location, experience_years, description)
VALUES ('Имя', 'email@example.com', '+7xxxxxxxxxx', 'Город', 5, 'Описание');
```

---

## 💳 Настройка платежных систем

### Изменение крипто-адресов (`src/components/payment/PaymentMethods.tsx`):
```typescript
const cryptoAddresses = {
  usdt_trc20: 'ВАШ_НОВЫЙ_АДРЕС',
  usdt_bep20: 'ВАШ_НОВЫЙ_АДРЕС',
  ton: 'ВАШ_НОВЫЙ_АДРЕС',
  sol: 'ВАШ_НОВЫЙ_АДРЕС',
  usdt_erc20: 'ВАШ_НОВЫЙ_АДРЕС'
};
```

### Интеграция со Stripe:
1. Получите API ключи в Stripe Dashboard
2. Создайте Edge Function в Supabase
3. Обновите обработчик `handleCardPayment`

---

## 🔧 Полезные команды разработки

```bash
# Запуск в режиме разработки
npm run dev

# Сборка для продакшена  
npm run build

# Проверка типов
npm run type-check

# Линтинг кода
npm run lint
```

---

## 🎯 Быстрые изменения

### Смена названия сайта:
1. `src/pages/Index.tsx` - основной заголовок
2. `index.html` - тег `<title>`
3. `src/components/layout/Navigation.tsx` - логотип

### Изменение контактной информации:
- `src/pages/Contacts.tsx` - вся контактная информация
- `src/components/chat/ChatWidget.tsx` - контакты в чате

### Настройка цен:
- `src/pages/Catalog.tsx` - цены в каталоге
- Админ-панель - для добавления новых цен

---

💡 **Совет**: Всегда делайте резервную копию перед внесением изменений!