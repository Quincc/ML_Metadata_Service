---
name: ML_Metadata_Service
colors:
  primary: "#1f1e1a"
  secondary: "#6d655a"
  accent: "#b14d22"
  neutral: "#f4efe7"
  success: "#245f45"
  danger: "#8c3425"
typography:
  body:
    fontFamily: "Avenir Next, Segoe UI, sans-serif"
rounded:
  md: "16px"
  lg: "22px"
  xl: "28px"
---

# Интерфейс ML_Metadata_Service

## Обзор

Серверный интерфейс объединяет обзор, карточки сущностей, поиск, сравнение, отчёты, архив и журнал аудита.

## Компоненты и оформление

Оформление находится в app/static/styles.css, общие компоненты — в app/templates/components. Цвет акцента и семантические цвета заданы отдельными CSS-переменными.

## Проверка взаимодействия

Откройте UI и Swagger. Создайте источник и датасет, добавьте версию, затем проверьте связанные сущности и аудит.

[Запуск](README.md) · [Поток данных и исходники](ARCHITECTURE.md)
