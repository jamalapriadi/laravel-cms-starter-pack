# 🚀 BlockPress CMS (Laravel 13 + Inertia + React)

![PHP](https://img.shields.io/badge/PHP-%5E8.3-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-3-9553E9?style=flat-square&logo=inertia&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)

A modern **Laravel 13 CMS Starter Pack + Block-Based Page Builder System** inspired by WordPress Gutenberg and Webflow.

This project combines a traditional CMS architecture (Posts, Categories, RBAC) with a **modern block-based editor system**, making it suitable for building:

- SaaS CMS platforms
- Ticketing systems
- E-commerce content pages
- Landing page builders
- Wedding invitation websites
- Game top-up platforms
- Custom web applications

---

## 🌐 Overview

BlockPress is designed as a **headless-ready, extensible CMS** where content is no longer stored as HTML, but as structured **block trees**.

Instead of editing rich text, everything is built using reusable blocks.

---

## ✨ Key Features

### 🧱 Block-Based Page Builder

- Drag & drop editor (powered by `dnd-kit`)
- Nested block structure (tree system)
- Real-time editing canvas
- Sidebar block library
- Block inspector (property editor)

Supported blocks:

- Text
- Paragraph
- Heading
- Image
- Button
- List
- Quote
- Code

Fully extensible — custom block types can be added easily.

---

### 🧠 Modern Content Architecture

- Posts separated from Blocks (normalized relational design)
- Recursive parent-child block structure
- JSON-based props & styles per block
- Translation-ready (`block_translations`)
- Order-based drag & drop system

---

### 🗂️ CMS Features (Like WordPress)

- Post Management (Create / Edit / Delete)
- Draft / Publish / Trash system
- Soft delete (recycle bin support)
- Slug auto-generation
- Featured image (meta system)
- Category & Tag system (Taxonomy-based)

---

### 🔐 RBAC (Role-Based Access Control)

- Admin / Editor / Author roles
- Permission-based access system
- Secure dashboard control

---

### ⚡ Backend (Laravel 13)

- Clean Service Layer Architecture (`PostService`)
- Transaction-safe operations
- Recursive block storage engine
- Taxonomy relationship system
- Meta system for flexible content extension

---

### 🎨 Frontend (React + Inertia.js)

- Inertia.js SPA-like experience
- React-based block editor
- Tailwind CSS v4 UI system
- Live preview editing
- Sidebar + Canvas + Inspector layout
- Dynamic block rendering system

---

## 🧩 Architecture Overview

```mermaid
flowchart LR
    UI["React + Inertia Page Builder (dnd-kit)"] --> Controller["Laravel 13 Controllers & FormRequests"]
    Controller --> Service["Service Layer (PostService & Block Tree Engine)"]
    Service --> DB[("Normalized DB: posts, blocks, block_translations, taxonomies")]
    Service --> API["Headless JSON Block API"]
    API --> Frontend["Frontend Renderers (Inertia / Astro)"]
```

---

## ⚙️ Getting Started

### Requirements

- PHP `^8.3` & Composer
- Node.js `>=20` & npm
- MySQL / PostgreSQL / SQLite

### Installation

```bash
git clone https://github.com/jamalapriadi/laravel-cms-starter-pack.git
cd laravel-cms-starter-pack

composer install
npm install

cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan storage:link
```

### Run Development Server

```bash
composer run dev
```

---

## 🔗 Related Ecosystem

- [laravel-inertia-block-editor](https://github.com/jamalapriadi/laravel-inertia-block-editor) — Reusable Laravel + Inertia + React block editor package
- [laravel-dynamic-content-builder](https://github.com/jamalapriadi/laravel-dynamic-content-builder) — Reusable dynamic content types & custom fields builder
- [astro-block-cms](https://github.com/jamalapriadi/astro-block-cms) — Zero-JS Astro integration & JSON block renderer for headless frontends

---

## 📝 License

This project is open-sourced under the [MIT License](LICENSE).
