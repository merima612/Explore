# Explore — Backend REST API

**Explore** is a web platform designed for discovering travel destinations and booking accommodations, and this repository provides its **backend REST API** service. The application enables users to browse destinations and accommodation listings, create and manage bookings, and submit reviews, supported by user registration, login, and role-based access control.

The backend follows a layered architecture (**Routes → Services → DAO**) to separate HTTP routing, business logic, and database access, paired with JSON Web Token (JWT) authentication and an interactive OpenAPI/Swagger UI documentation interface for testing and frontend integration.

---

## About the Application

Explore structures its core travel and booking workflows around dedicated backend modules:

* **Authentication & Authorization:** User sign-up and sign-in, JWT token issuance and verification via `AuthMiddleware`, and role definitions in `roles.php`
* **User Management:** Managing user accounts, profiles, and permissions
* **Destinations:** Listing and managing travel destinations on the platform
* **Accommodations:** Managing accommodation listings associated with destinations
* **Bookings:** Creating, viewing, and managing accommodation reservations
* **Reviews:** Publishing and reading user ratings and feedback
* **API Documentation:** Built-in Swagger UI under `public/v1/docs/` for inspecting and testing endpoints

---

## Tech Stack

* **Language:** PHP (`backend/`)
* **Micro-framework:** Flight (`mikecao/flight`)
* **Authentication:** JWT (`firebase/php-jwt`) and middleware (`middleware/AuthMiddleware.php`)
* **API Documentation:** OpenAPI / Swagger UI (`zircote/swagger-php` and `public/v1/docs/`)
* **Database:** SQL schema/script (`rest/database/explore_db.sql`) and PDO DAO layer (`rest/dao/`)
* **Dependency Management:** Composer (`composer.json`, `composer.lock`, `vendor/`)

---

## Project Structure

* `backend/index.php` — main application entry point and route registration
* `backend/.htaccess` — URL rewriting rules for Apache/web server
* `backend/data/roles.php` — user role definitions
* `backend/middleware/AuthMiddleware.php` — authentication and request authorization middleware
* `backend/public/v1/docs/` — Swagger UI assets and OpenAPI setup scripts (`index.php`, `swagger.php`, `doc_setup.php`)[cite: 1]
* `backend/rest/config.php` — application and database configuration[cite: 1]
* `backend/rest/database/explore_db.sql` — SQL database schema and/or seed script[cite: 1]
* `backend/rest/dao/` — Data Access Object classes (`BaseDao`, `Database`, `AuthDao`, `UserDao`, `DestinationDao`, `AccommodationDao`, `BookingDao`, `ReviewDao`)[cite: 1]
* `backend/rest/services/` — business logic service layer (`BaseService`, `AuthService`, `UserService`, `DestinationService`, `AccommodationService`, `BookingService`, `ReviewService`)[cite: 1]
* `backend/rest/routes/` — REST route definitions (`AuthRoutes`, `UserRoutes`, `DestinationRoutes`, `AccommodationRoutes`, `BookingRoutes`, `ReviewRoutes`)[cite: 1]
* `backend/vendor/` — Composer dependencies and third-party libraries[cite: 1]
