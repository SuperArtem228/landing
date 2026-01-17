# 📁 Структура проекта

## Основные файлы (нужны для работы):

### Конфигурация:
- `package.json` - зависимости и скрипты
- `tsconfig.json` - настройки TypeScript
- `next.config.js` - настройки Next.js
- `tailwind.config.ts` - настройки TailwindCSS
- `postcss.config.js` - настройки PostCSS
- `vercel.json` - настройки для Vercel
- `.eslintrc.json` - настройки линтера
- `.gitignore` - что игнорировать в Git

### Код приложения:
- `app/` - страницы Next.js (App Router)
  - `layout.tsx` - главный layout
  - `page.tsx` - главная страница
  - `globals.css` - глобальные стили
- `components/` - React компоненты (11 файлов)
- `data/` - данные для сайта (6 файлов)

### Автогенерируемые (не трогать):
- `next-env.d.ts` - типы Next.js (автоматически)
- `node_modules/` - зависимости (не коммитить)
- `.next/` - сборка (не коммитить)
- `package-lock.json` - версии зависимостей

## Итого:
- **Конфигурация:** 8 файлов
- **Код:** 20 файлов (app + components + data)
- **Документация:** README.md
- **Всего:** ~29 файлов (без node_modules)

Это нормальная структура для Next.js проекта! 🚀
