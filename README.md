# Larabbs - Laravel BBS

A modern forum application built with Laravel 9.x featuring user authentication, topics, replies, categories, and notifications.

## Features

- User registration/login with email verification
- Topic creation and management
- Reply system with notifications
- Category organization
- Image uploads
- Admin panel
- Role-based permissions

## Installation

1. Clone repository and cd into directory
2. Run `composer install`
3. Run `npm install`
4. Copy `.env.example` to `.env` and configure
5. Run `php artisan key:generate`
6. Run `php artisan migrate`
7. Run `php artisan db:seed` (optional)
8. Run `npm run dev`
9. Run `php artisan storage:link`

## Usage

- Start server: `php artisan serve`
- Queue worker: `php artisan queue:work`
- Frontend dev: `npm run watch`
- Tests: `php artisan test`

## API Endpoints

### Authentication
- `POST /register` - User registration
- `POST /login` - User login
- `POST /logout` - User logout

### Topics
- `GET /topics` - List topics (params: order, page)
- `POST /topics` - Create topic (auth required)
- `GET /topics/{id}` - Show topic
- `PUT /topics/{id}` - Update topic (auth required)
- `DELETE /topics/{id}` - Delete topic (auth required)

### Replies
- `POST /replies` - Create reply (auth required)
- `DELETE /replies/{id}` - Delete reply (auth required)

### Categories
- `GET /categories/{id}` - Show category

### Users
- `GET /users/{id}` - Show user profile
- `PUT /users/{id}` - Update user profile (auth required)

### Notifications
- `GET /notifications` - List notifications (auth required)

### Image Upload
- `POST /upload_image` - Upload image (auth required)

### API Auth
- `GET /api/user` - Get authenticated user (Bearer token required)

## License

MIT License
