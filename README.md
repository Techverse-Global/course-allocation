# Course Allocation System

A Laravel-based web application designed to empower faculty administrators to efficiently assign courses to lecturers across various academic levels. This system streamlines course management and allocation while preventing duplicate course assignments.

## Features

- **Lecturer Management**: Add, edit, delete, and search lecturers from different departments
- **Course Management**: Add and manage courses across departments with duplicate assignment prevention
- **Course Allocation**: Assign courses to lecturers based on designated teaching levels and semesters
- **Level Management**: Organize courses systematically by academic levels
- **Role-based Access**: Secure authentication with admin privileges (via Laravel Fortify & Laratrust)
- **Responsive UI**: Built with Tailwind CSS and Alpine.js

## Tech Stack

- **Backend**: Laravel 9.x (PHP 8.0+)
- **Frontend**: Livewire 2.x, Alpine.js 3.x, Tailwind CSS 3.x
- **Database**: MySQL
- **Authentication**: Laravel Fortify
- **Authorization**: Laratrust (Role-based permissions)
- **Build Tool**: Laravel Mix

## System Requirements

### Hardware
- 1GB RAM minimum
- 20GB storage
- 1.2GHz processor or higher

### Software
- PHP 8.0 or higher
- MySQL Database
- Composer
- Node.js & NPM
- Web Server (WAMP, XAMPP, or Laragon)
- Git (optional)

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/oyenet1/course_allocation.git
cd course_allocation
```

### 2. Install Dependencies

```bash
composer install
npm install
npm run dev
```

### 3. Environment Setup

```bash
cp .env.example .env
php artisan key:generate
```

### 4. Database Configuration

Update `.env` with your database credentials:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=course_allocation
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

### 5. Run Migrations & Seeders

```bash
php artisan migrate:fresh --seed
```

### 6. Start Development Server

```bash
php artisan serve
```

Visit `http://127.0.0.1:8000` in your browser.

## System Architecture

### Use Case Diagram
Shows interactions between users (administrators) and the system.

![Use Case Diagram](public/img/Course_allocation_system_Usecase_diagram.png)

### Data Flow Diagram
Illustrates how data moves through the system between processes and data sources.

![Data Flow Diagram](public/img/Course_allocation_system_Dataflow_diagram.png)

### Entity Relationship Diagram
Shows relationships between database entities (Lecturers, Courses, Levels, Allocations).

![ERD](public/img/erd.png)

## Usage

### Managing Lecturers
- Add lecturers from various departments
- Search and filter lecturers
- Delete lecturers from the system

![Add Lecturer](public/img/add%20lecturer.jpeg)
![Lecturers Table](public/img/lecturers%20table.jpeg)

### Managing Courses
- Add courses across different departments
- Prevent duplicate course assignments
- View all courses in a structured table

![Add Course](public/img/add%20course.jpeg)
![Courses Table](public/img/courses%20table..jpeg)

### Course Allocation
- Assign courses to specific lecturers
- Designate academic levels and semesters
- View and manage existing allocations
- Remove course assignments when needed

![Allocation Form](public/img/allocation%20form.jpeg)
![Allocation Table](public/img/allocation%20table.jpeg)

### Managing Levels
- Add academic levels (e.g., 100L, 200L, 300L)
- Associate courses with levels
- Remove levels from the system

![Add Level](public/img/Add%20Level.PNG)
![Level Table](public/img/Level%20Table.PNG)

## Available Scripts

| Command | Description |
|---------|-------------|
| `php artisan serve` | Start development server |
| `php artisan migrate:fresh --seed` | Reset database with seed data |
| `npm run dev` | Compile assets for development |
| `npm run watch` | Watch files for changes |
| `npm run prod` | Compile assets for production |

## Project Structure

```
course_allocation/
├── app/
│   ├── Http/Controllers/    # Application controllers
│   ├── Models/              # Eloquent models
│   └── Helpers/             # Custom helper functions
├── config/                  # Configuration files
├── database/
│   ├── migrations/          # Database migrations
│   └── seeders/             # Database seeders
├── resources/
│   ├── views/               # Blade templates
│   └── css/                 # Tailwind stylesheets
├── routes/
│   └── web.php              # Web routes
└── public/img/              # Screenshots and diagrams
```

## License

This project is open-source and available under the [MIT License](LICENSE).

## Credits

Developed for faculty administration to simplify academic course allocation processes.
