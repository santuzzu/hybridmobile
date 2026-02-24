# CLAUDE.md — conFusion Hybrid Mobile App

This document describes the structure, conventions, and workflows for the **conFusion** Ionic hybrid mobile application. It is intended to help AI assistants understand the project quickly and contribute effectively.

---

## Project Overview

**conFusion** is a restaurant mobile app built with **Ionic 1 / AngularJS 1.x** and packaged with **Apache Cordova**. It allows users to browse a restaurant menu, view dish details and reviews, read about the company, and contact the restaurant.

A local **json-server** instance acts as the REST API backend, serving data from a flat JSON file.

---

## Repository Layout

```
hybridmobile/
├── conFusion/              # Main Ionic application
│   ├── hooks/              # Cordova build lifecycle hooks
│   │   └── after_prepare/
│   ├── scss/               # SCSS source files
│   │   └── ionic.app.scss  # Main stylesheet (imports Ionic + custom vars)
│   ├── www/                # Compiled web assets (served by Cordova/browser)
│   │   ├── css/            # Compiled CSS output from Gulp/Sass
│   │   ├── img/            # App images
│   │   ├── js/             # Application JavaScript
│   │   │   ├── app.js          # Angular module definition + routing
│   │   │   ├── controllers.js  # All Angular controllers
│   │   │   └── services.js     # All Angular services/factories
│   │   ├── lib/            # Third-party libraries (Ionic, Angular — managed by Bower)
│   │   ├── templates/      # Angular HTML view templates
│   │   │   ├── sidebar.html
│   │   │   ├── home.html
│   │   │   ├── menu.html
│   │   │   ├── dishdetail.html
│   │   │   ├── aboutus.html
│   │   │   ├── contactus.html
│   │   │   ├── login.html
│   │   │   ├── favorites.html  # stub — not yet implemented
│   │   │   └── reserve.html    # stub — not yet implemented
│   │   └── index.html      # Application entry point
│   ├── bower.json          # Frontend dependencies (Ionic 1.3.1)
│   ├── .bowerrc            # Bower install dir → www/lib
│   ├── package.json        # npm build-tool dependencies (Gulp, Sass, etc.)
│   ├── gulpfile.js         # Gulp task definitions
│   ├── ionic.config.json   # Ionic CLI config
│   ├── config.xml          # Cordova app configuration
│   └── .editorconfig       # Code style settings
├── json-server/
│   ├── db.json             # Flat JSON database (REST API data)
│   └── public/             # Static assets served by json-server
└── week1/                  # Week 1 assignment snapshot (reference only)
```

---

## Technology Stack

| Layer | Technology | Version |
|---|---|---|
| Mobile framework | Ionic | 1.3.1 |
| JS framework | AngularJS | bundled with Ionic |
| REST client | angular-resource ($resource) | bundled with Ionic |
| Routing | ionic `$stateProvider` (ui-router) | bundled with Ionic |
| Mobile bridge | Apache Cordova | (config.xml) |
| CSS preprocessor | Sass (via gulp-sass) | ^2.0.4 |
| Build tool | Gulp | ^3.5.6 |
| Package manager (frontend) | Bower | ^1.3.3 |
| Backend (dev only) | json-server | local |

---

## Application Architecture

The app follows the **Ionic 1 / AngularJS MVC** pattern:

```
app.js          →  Module bootstrap, UI-Router state definitions
controllers.js  →  View logic ($scope bindings, event handlers)
services.js     →  Data access layer ($resource wrappers)
templates/      →  HTML views (ion-* components)
```

### Angular Module Hierarchy

```
conFusion                    (app.js)
├── conFusion.controllers    (controllers.js)
└── conFusion.services       (services.js — depends on ngResource)
```

### Routing States (app.js)

| State | URL | Controller | Template |
|---|---|---|---|
| `app` | `/app` | `AppCtrl` | `templates/sidebar.html` (abstract) |
| `app.home` | `/app/home` | `IndexController` | `templates/home.html` |
| `app.menu` | `/app/menu` | `MenuController` | `templates/menu.html` |
| `app.dishdetails` | `/app/menu/:id` | `DishDetailController` | `templates/dishdetail.html` |
| `app.aboutus` | `/app/aboutus` | `AboutController` | `templates/aboutus.html` |
| `app.contactus` | `/app/contactus` | `ContactController` | `templates/contactus.html` |

Default route: `/app/home`

### Controllers (controllers.js)

| Controller | Responsibility |
|---|---|
| `AppCtrl` | Root controller; manages login modal via `$ionicModal` |
| `IndexController` | Home page: fetches featured dish (id:0), promotion (id:0), leader (id:3) |
| `MenuController` | Menu list with tab-based category filtering (tab 1=all, 2=appetizer, 3=mains, 4=dessert) |
| `DishDetailController` | Fetches a single dish by `$stateParams.id` |
| `DishCommentController` | Submits new comments; calls `menuFactory.getDishes().update()` (PUT) |
| `AboutController` | Fetches about-us text and full leadership list |
| `ContactController` | Fetches contact info (id:0) |
| `FeedbackController` | Submits feedback form; validates channel selection |

### Services (services.js)

All services use Angular's `$resource` and the `baseURL` constant (`http://localhost:3000/`).

| Service | Type | Endpoints |
|---|---|---|
| `baseURL` | constant | `http://localhost:3000/` |
| `menuFactory` | service | `getDishes()` → `/dishes/:id` (GET, PUT), `getPromotion()` → `/promotions/:id` |
| `corporateFactory` | service | `getLeadership()` → `/leadership/:id` |
| `contactusFactory` | factory | `/contactus/:id` |
| `aboutFactory` | factory | `/aboutus/:id` |
| `feedbackFactory` | factory | `/feedback/:id` |

---

## Backend — json-server

The development backend is a `json-server` instance reading from `json-server/db.json`.

**REST collections available:**

| Collection | Path |
|---|---|
| Dishes | `/dishes` |
| Promotions | `/promotions` |
| Leadership | `/leadership` |
| Contact Us | `/contactus` |
| About Us | `/aboutus` |
| Feedback | `/feedback` |

**Start the backend:**
```bash
cd json-server
json-server --watch db.json
# Runs at http://localhost:3000
```

---

## Development Workflow

### Prerequisites

- Node.js + npm
- Ionic CLI (`npm install -g ionic`)
- Cordova CLI (`npm install -g cordova`)
- Bower (`npm install -g bower`)
- Gulp (`npm install -g gulp`)
- json-server (`npm install -g json-server`)

### Initial Setup

```bash
cd conFusion
npm install          # Install Gulp and build tools
gulp install         # Install Bower dependencies (Ionic → www/lib)
```

### Running in Browser (development)

```bash
# Terminal 1 — start backend
cd json-server
json-server --watch db.json

# Terminal 2 — serve the app
cd conFusion
ionic serve
```

### Build Tasks (Gulp)

All commands run from the `conFusion/` directory.

| Command | Action |
|---|---|
| `gulp` or `gulp sass` | Compile `scss/ionic.app.scss` → `www/css/ionic.app.css` + minified `.min.css` |
| `gulp watch` | Watch SCSS files and recompile on change |
| `gulp install` | Run Bower install (requires git) |

### Running on a Device / Emulator

```bash
cd conFusion
ionic platform add android   # or ios
ionic build android
ionic run android
```

---

## Coding Conventions

### JavaScript

- **Inline array dependency injection** is used throughout — always declare dependencies as strings in the array:
  ```js
  .controller('MyCtrl', ['$scope', 'myFactory', function($scope, myFactory) { ... }])
  ```
- **'use strict'** is declared at the top of `services.js`; follow this pattern in new service files.
- **Async patterns**: use `.$promise.then(successFn, errorFn)` when you need to react after a `$resource` call resolves.
- Error handling in controllers: set `$scope.message` on failure, toggle a boolean (`showDish`, `showMenu`) on success.

### Naming Conventions

| Entity | Convention | Example |
|---|---|---|
| Controllers | PascalCase + `Controller` | `MenuController`, `DishDetailController` |
| Services (service syntax) | camelCase + `Factory` | `menuFactory`, `corporateFactory` |
| Factories (factory syntax) | camelCase + `Factory` | `contactusFactory`, `feedbackFactory` |
| Angular modules | dot-namespaced | `conFusion`, `conFusion.controllers` |
| Constants | UPPERCASE | `baseURL` |
| Templates | lowercase, no separators | `dishdetail.html`, `aboutus.html` |

### Templates

- All templates are Ionic HTML using `<ion-*>` components.
- Views are rendered inside `<ion-nav-view name="mainContent">` (defined in `sidebar.html`).
- Use `ng-show` / `ng-hide` with a boolean scope flag (e.g., `showDish`) to toggle loading states.

### Stylesheets

- Custom styles go in `scss/ionic.app.scss` (Ionic variables) or `www/css/style.css` (one-off overrides).
- Always run `gulp sass` after editing SCSS; never edit the generated `www/css/ionic.app.css` directly.
- Ionic's built-in color names (`royal`, `positive`, `calm`, `balanced`, `energized`, `assertive`, `dark`) are preferred over raw hex values.

---

## Key Files to Know

| File | Purpose |
|---|---|
| `conFusion/www/js/app.js` | Module setup and all UI-Router state definitions |
| `conFusion/www/js/controllers.js` | All controller logic |
| `conFusion/www/js/services.js` | All data services + `baseURL` constant |
| `conFusion/www/index.html` | App bootstrap; script/style load order |
| `conFusion/www/templates/sidebar.html` | Root layout with `<ion-side-menu>` and nav links |
| `conFusion/scss/ionic.app.scss` | SCSS entry point |
| `conFusion/config.xml` | Cordova app ID, plugins, platform preferences |
| `json-server/db.json` | All development data |

---

## Cordova Plugins (config.xml)

| Plugin | Version | Purpose |
|---|---|---|
| cordova-plugin-device | 1.1.2 | Device info |
| cordova-plugin-console | 1.0.3 | Console logging on device |
| cordova-plugin-whitelist | 1.2.2 | Network access policy |
| cordova-plugin-splashscreen | 3.2.2 | Splash screen |
| cordova-plugin-statusbar | 2.1.3 | Status bar styling |
| ionic-plugin-keyboard | 2.2.1 | Keyboard behaviour |

---

## Testing

There is currently **no test framework configured** in this project. It is a learning/course project. If tests are added, the recommended approach for Ionic 1 / AngularJS is:

- **Unit tests**: Karma + Jasmine (test controllers and services in isolation with `$httpBackend`)
- **E2E tests**: Protractor

---

## Incomplete / Stub Features

The following templates exist but have no routes or controllers wired up yet:

- `www/templates/favorites.html` — Favorites list
- `www/templates/reserve.html` — Table reservation

When implementing these, follow the existing pattern:
1. Add a `$state` in `app.js`
2. Add a controller in `controllers.js`
3. Add a service/factory in `services.js` if a new endpoint is needed
4. Add a sidebar nav link in `templates/sidebar.html`

---

## Git Branching

Development uses feature branches with the prefix `claude/`. Push changes to the designated branch and never directly to `main`/`master` without review.
