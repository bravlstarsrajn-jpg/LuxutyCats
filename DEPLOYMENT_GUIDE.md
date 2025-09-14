# 🚀 Руководство по развертыванию и хостингу LuxuryCats

## 📋 Содержание
1. [Развертывание на Vercel](#развертывание-на-vercel)
2. [Развертывание на Netlify](#развертывание-на-netlify)
3. [Развертывание на собственном сервере](#развертывание-на-собственном-сервере)
4. [Настройка домена](#настройка-домена)
5. [Настройка Supabase для продакшена](#настройка-supabase-для-продакшена)
6. [Мониторинг и аналитика](#мониторинг-и-аналитика)

---

## 🟢 Развертывание на Vercel (Рекомендуется)

### Автоматическое развертывание через GitHub:

1. **Подключите GitHub репозиторий**:
   ```bash
   # Создайте репозиторий на GitHub
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/ваш-username/ваш-репозиторий.git
   git push -u origin main
   ```

2. **Зайдите на Vercel**:
   - Перейдите на [vercel.com](https://vercel.com)
   - Войдите через GitHub
   - Нажмите "New Project"
   - Выберите ваш репозиторий

3. **Настройте переменные окружения**:
   ```
   VITE_SUPABASE_URL=https://ваш-проект.supabase.co
   VITE_SUPABASE_ANON_KEY=ваш-анонимный-ключ
   ```

4. **Deploy**! Vercel автоматически соберет и развернет проект.

### Ручное развертывание:
```bash
# Установите Vercel CLI
npm i -g vercel

# В корне проекта выполните
vercel

# Следуйте инструкциям в терминале
```

---

## 🔵 Развертывание на Netlify

### Через веб-интерфейс:

1. **Подготовьте сборку**:
   ```bash
   npm run build
   ```

2. **Зайдите на Netlify**:
   - Перейдите на [netlify.com](https://netlify.com)
   - Нажмите "Deploy manually"
   - Загрузите папку `dist`

### Автоматическое развертывание:

1. **Подключите GitHub репозиторий**
2. **Настройте команды сборки**:
   - Build command: `npm run build`
   - Publish directory: `dist`

3. **Добавьте переменные окружения** в настройках сайта

4. **Создайте файл `netlify.toml`**:
   ```toml
   [build]
     publish = "dist"
     command = "npm run build"

   [[redirects]]
     from = "/*"
     to = "/index.html"
     status = 200
   ```

---

## 🖥️ Развертывание на собственном сервере

### Использование Docker:

1. **Создайте Dockerfile**:
   ```dockerfile
   FROM node:18-alpine as build
   
   WORKDIR /app
   COPY package*.json ./
   RUN npm ci
   
   COPY . .
   RUN npm run build
   
   FROM nginx:alpine
   COPY --from=build /app/dist /usr/share/nginx/html
   COPY nginx.conf /etc/nginx/nginx.conf
   
   EXPOSE 80
   CMD ["nginx", "-g", "daemon off;"]
   ```

2. **Создайте nginx.conf**:
   ```nginx
   events {
     worker_connections 1024;
   }
   
   http {
     include       /etc/nginx/mime.types;
     default_type  application/octet-stream;
     
     server {
       listen 80;
       server_name localhost;
       root /usr/share/nginx/html;
       index index.html;
       
       location / {
         try_files $uri $uri/ /index.html;
       }
     }
   }
   ```

3. **Соберите и запустите**:
   ```bash
   docker build -t luxurycats .
   docker run -p 80:80 luxurycats
   ```

### Развертывание на Ubuntu сервере:

1. **Подготовьте сервер**:
   ```bash
   # Обновите систему
   sudo apt update && sudo apt upgrade -y
   
   # Установите Node.js и npm
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt-get install -y nodejs
   
   # Установите Nginx
   sudo apt install nginx -y
   ```

2. **Клонируйте проект**:
   ```bash
   git clone https://github.com/ваш-username/ваш-репозиторий.git
   cd ваш-репозиторий
   npm install
   npm run build
   ```

3. **Настройте Nginx**:
   ```bash
   sudo nano /etc/nginx/sites-available/luxurycats
   ```
   
   ```nginx
   server {
       listen 80;
       server_name ваш-домен.com;
       root /path/to/your/project/dist;
       index index.html;
       
       location / {
           try_files $uri $uri/ /index.html;
       }
   }
   ```

4. **Активируйте сайт**:
   ```bash
   sudo ln -s /etc/nginx/sites-available/luxurycats /etc/nginx/sites-enabled/
   sudo nginx -t
   sudo systemctl restart nginx
   ```

---

## 🌐 Настройка домена

### Покупка домена:

**Рекомендуемые регистраторы**:
- **REG.RU** - российский регистратор
- **Namecheap** - международный
- **GoDaddy** - популярный выбор
- **CloudFlare** - с дополнительными возможностями

### Настройка DNS:

1. **Для Vercel**:
   ```
   Тип: A
   Имя: @
   Значение: 76.76.19.61
   
   Тип: CNAME  
   Имя: www
   Значение: cname.vercel-dns.com
   ```

2. **Для Netlify**:
   ```
   Тип: A
   Имя: @
   Значение: 75.2.60.5
   
   Тип: CNAME
   Имя: www
   Значение: ваш-сайт.netlify.app
   ```

3. **Для собственного сервера**:
   ```
   Тип: A
   Имя: @
   Значение: IP-адрес-вашего-сервера
   
   Тип: A
   Имя: www
   Значение: IP-адрес-вашего-сервера
   ```

### Настройка SSL (HTTPS):

**Автоматически** (для Vercel/Netlify):
- SSL сертификаты выдаются автоматически

**Для собственного сервера**:
```bash
# Установите Certbot
sudo apt install certbot python3-certbot-nginx

# Получите сертификат
sudo certbot --nginx -d ваш-домен.com -d www.ваш-домен.com

# Автообновление
sudo crontab -e
# Добавьте строку:
0 12 * * * /usr/bin/certbot renew --quiet
```

---

## 🗄️ Настройка Supabase для продакшена

### Создание продакшн проекта:

1. **Зайдите в Supabase Dashboard**
2. **Создайте новый проект** для продакшена
3. **Скопируйте схему** из dev проекта:
   ```sql
   -- Экспортируйте схему из dev проекта
   -- Импортируйте в продакшн проект
   ```

### Настройка безопасности:

1. **RLS политики** должны быть активны
2. **API ключи** - используйте продакшн ключи
3. **CORS настройки**:
   ```
   Allowed origins: https://ваш-домен.com
   ```

### Переменные окружения для продакшена:
```bash
# Замените на продакшн значения
VITE_SUPABASE_URL=https://ваш-продакшн-проект.supabase.co
VITE_SUPABASE_ANON_KEY=ваш-продакшн-анонимный-ключ
```

---

## 📊 Мониторинг и аналитика

### Google Analytics 4:

1. **Создайте аккаунт GA4**
2. **Добавьте тег в index.html**:
   ```html
   <!-- Google tag (gtag.js) -->
   <script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
   <script>
     window.dataLayer = window.dataLayer || [];
     function gtag(){dataLayer.push(arguments);}
     gtag('js', new Date());
     gtag('config', 'G-XXXXXXXXXX');
   </script>
   ```

### Yandex.Metrica (для России):

```html
<!-- Yandex.Metrika counter -->
<script type="text/javascript">
   (function(m,e,t,r,i,k,a){m[i]=m[i]||function(){(m[i].a=m[i].a||[]).push(arguments)};
   m[i].l=1*new Date();k=e.createElement(t),a=e.getElementsByTagName(t)[0],k.async=1,k.src=r,a.parentNode.insertBefore(k,a)})
   (window, document, "script", "https://mc.yandex.ru/metrika/tag.js", "ym");

   ym(XXXXXXXX, "init", {
        clickmap:true,
        trackLinks:true,
        accurateTrackBounce:true
   });
</script>
```

### Мониторинг производительности:

**Vercel Analytics** (встроенная):
- Автоматически включается на Vercel

**Web Vitals**:
```typescript
// src/lib/analytics.ts
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

function sendToAnalytics(metric: any) {
  // Отправляйте метрики в вашу аналитику
  console.log(metric);
}

getCLS(sendToAnalytics);
getFID(sendToAnalytics);
getFCP(sendToAnalytics);
getLCP(sendToAnalytics);
getTTFB(sendToAnalytics);
```

---

## 🛠️ Автоматизация развертывания (CI/CD)

### GitHub Actions (.github/workflows/deploy.yml):

```yaml
name: Deploy to Production

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Build
      run: npm run build
      env:
        VITE_SUPABASE_URL: ${{ secrets.VITE_SUPABASE_URL }}
        VITE_SUPABASE_ANON_KEY: ${{ secrets.VITE_SUPABASE_ANON_KEY }}
    
    - name: Deploy to Vercel
      uses: amondnet/vercel-action@v25
      with:
        vercel-token: ${{ secrets.VERCEL_TOKEN }}
        vercel-org-id: ${{ secrets.ORG_ID }}
        vercel-project-id: ${{ secrets.PROJECT_ID }}
        vercel-args: '--prod'
```

---

## 🚨 Чек-лист перед запуском

- [ ] Все переменные окружения настроены для продакшена
- [ ] SSL сертификат активен
- [ ] Supabase RLS политики включены
- [ ] Google Analytics/Yandex.Metrica подключены
- [ ] Резервное копирование базы данных настроено
- [ ] Мониторинг работоспособности настроен
- [ ] DNS записи корректно настроены
- [ ] Тестирование на мобильных устройствах проведено

---

## 📞 Техническая поддержка

**Vercel**: [vercel.com/support](https://vercel.com/support)  
**Netlify**: [netlify.com/support](https://netlify.com/support)  
**Supabase**: [supabase.com/support](https://supabase.com/support)

---

💡 **Совет**: Всегда тестируйте развертывание на тестовом домене перед переходом в продакшн!