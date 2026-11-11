# 🛍️ ShopFront - Angular E-Commerce Application

## Project Overview

**ShopFront** is an e-commerce web application built with Angular as part of the RS School Angular course.

The project demonstrates modern Angular development practices, including authentication, routing, reusable components, API integration, state management, and testing.

📋 [Task requirements](https://github.com/rolling-scopes-school/tasks/tree/master/angular/tasks/angular-team-task)

## 👥 Team

- [Eka Kandelaki](https://github.com/eka8888)
- [Yana Malakhova](https://github.com/zorro-amarillo)
- [Anastasiya Yelfimova](https://github.com/s-arashu)

## 🎯 My Contributions

- **Homepage & mock data:** Home page layout (Hero, Categories, Promo, New Arrivals), `CategoryService` and `ProductService` with signal-based state, dynamic slug/image generation
- **Catalog & product details:** lazy-loaded Shop, Product Details, and Cart routes, route params, conditional cart button, reusable `QuantitySelector`
- **Search & sorting:** `SearchService` as single source of truth, `queryParams` sync, custom pure `ProductsSortPipe`, `NothingFound` empty state
- **Commercetools integration:** `HttpClient` services, fuzzy full-text search, pagination, category/price filtering, `adaptCtToProduct` adapter, 404 redirect, cart badge, `plurals` pipe
- **Cart:** initial cart logic, quantity management, localStorage persistence via `effect()`

📝 My detailed sprint-by-sprint development notes: [`development-notes/zorro-amarillo/`](./development-notes/zorro-amarillo)

## 🛠️ Technology Stack

| Category | Tools |
|---|---|
| Framework | Angular |
| Language | TypeScript |
| Styling | SCSS |
| Forms | Angular Reactive Forms |
| Reactive Programming | RxJS |
| State Management | NgRx Signal Store |
| API | Commercetools API |
| Testing | Jest |
| Linting | ESLint |

## ✨ Features

### Authentication

- Customer registration and login
- Routes protected with guards
- Token management via HTTP interceptors
- Logout

### Customer Profile

- Update personal information
- Manage addresses (shipping & billing)
- Set default addresses

### Shopping

- Product catalog
- Product details
- Search
- Shopping cart

### Angular Practices

- Standalone components
- Lazy loading
- Angular Router
- Angular Signals
- Reactive Forms
- Dependency Injection
- HttpClient & HTTP interceptors
- Unit testing

## 🚀 Deploy

👉 [ShopFront Live Demo](https://shopfront-angular.vercel.app)

## 📜 Available Scripts

| Command | Action |
|---|---|
| `npm start` / `ng serve` | Starts local development server |
| `npm run build` | Creates production-ready build |
| `npm test` | Runs unit tests |
| `npm run lint` | Checks code for style/quality issues |

## 💻 Local Setup

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- Angular CLI

Check versions:

```bash
node -v
npm -v
ng version
```

### Installation

1. Clone the repository:

```bash
git clone https://github.com/Zorro-amarillo/shopfront-angular.git
cd shopfront-angular
```

2. Install Dependencies

```bash
npm install
```

3. Start the development server

```bash
npm start
```

or

```bash
ng serve
```

4. Open your browser at:

```
http://localhost:4200
```
## 🏗️ Architecture

The project follows a feature-based architecture:

- `core/` - application-wide functionality: route guards, HTTP interceptors, global services, models, and state stores
- `features/` - business modules grouped by functionality (auth, shop, cart, home, contact, about)
- `layout/` - overall page layout and routing structure
- `shared/` - reusable components, services, pipes, interfaces, constants, adapters, and utilities

Built with Angular best practices: standalone components, lazy loading, reactive forms, Angular Signals, RxJS, dependency injection, HTTP interceptors, and state management.

## 📌 Notes

This project is a fork of the original team project repository: [shopfront-angular](https://github.com/eka8888/shopfront-angular)

Developed as part of the [RS School Angular Course](https://rs.school/courses/angular).
