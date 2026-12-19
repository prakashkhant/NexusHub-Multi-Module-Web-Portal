# NexusHub — Multi-Module Web Portal

NexusHub is a PHP-based multi-module web application created as a **B.Sc. Computer Science academic project**. It brings educational resources, news, entertainment, blogs, and other digital content together in a centralized platform, with a user-facing portal and an administrative interface.

**[View Project Repository](https://github.com/prakashkhant/modules_project)**

## Project Overview

The objective of NexusHub is to provide a common platform where users can access content across multiple categories. The project explores PHP-based web development, database integration, user management, session handling, and content administration.

## Application Modules

| Module | Description |
| --- | --- |
| Blogs | Browse and explore blog content by category. |
| News | Access news content from the portal. |
| Entertainment | Explore entertainment content and categories. |
| Programming | Access programming-related resources. |
| Languages | Browse language-related learning content. |
| Photography | Explore photo content and galleries. |
| User Accounts | Register, sign in, sign out, and access user profiles. |
| Admin Dashboard | Manage users and portal content, including adding, updating, and deleting items. |

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | PHP |
| Database | SQL database dumps (MySQL local setup) |
| Documents | Dompdf library |
| Local development | XAMPP / PHP-enabled Apache server |

## Project Structure

```text
NexusHub/
├── css/                    # Stylesheets
├── js/                     # Client-side scripts
├── images/                 # Image assets
├── layouts/                # Reusable layout files
├── database/               # Database-related files
├── documents/              # Project documents
├── dompdf/                 # PDF library
├── index.php               # Main application page
├── admin_dashboard.php     # Administrative interface
├── login_regs.php          # Login and registration interface
├── user_profile.php        # User profile
├── nexushub.sql            # Database export
└── nexushub_030324.sql     # Additional database export
```

Other PHP files implement individual content categories and management operations.

## Getting Started

### Prerequisites

- PHP and Apache (XAMPP is suitable for local development)
- MySQL-compatible database server and phpMyAdmin
- A modern web browser
- Git (optional)

### Installation

1. Clone the repository or download the source code:

   ```bash
   git clone https://github.com/prakashkhant/modules_project.git
   ```

2. Copy the downloaded project folder into the XAMPP `htdocs` directory and rename the local folder to `NexusHub` if needed.
3. Start Apache and MySQL in the XAMPP Control Panel.
4. Open phpMyAdmin, create the database required by the application's configuration, and import the appropriate NexusHub SQL export. Review the available exports and choose the correct one rather than importing both into the same database.
5. Update the application's database configuration to match your local environment.
6. Open [http://localhost/NexusHub/](http://localhost/NexusHub/) in a browser.

Use only sanitized sample data for demonstrations. Keep real user records, passwords, and database credentials out of public commits.

## Academic Project

- **Degree:** B.Sc. Computer Science
- **Institution:** Narmada College of Science and Commerce
- **Project type:** Academic web development project

## Developer

**Prakashkumar Khant**

[GitHub](https://github.com/prakashkhant) · [LinkedIn](https://www.linkedin.com/in/prakashkumar-khant-b6012a2a0)

NexusHub represents my early experience in multi-module web application development, database-driven content management, and PHP programming.
