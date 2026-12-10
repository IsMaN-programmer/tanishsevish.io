
<div align="center">

<img src="./img/love.ico" width="90" alt="Tanish Sevish Logo"/>

# Tanish Sevish

### Discover. Connect. Build Relationships.

A student-oriented matchmaking web application
designed to help university students discover
new connections based on their preferences
and academic year.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=for-the-badge&logo=github&logoColor=white)

![Last Commit](https://img.shields.io/github/last-commit/IsMaN-programmer/tanishsevish.io?style=flat-square)
![Repo Size](https://img.shields.io/github/repo-size/IsMaN-programmer/tanishsevish.io?style=flat-square)
![Languages](https://img.shields.io/github/languages/count/IsMaN-programmer/tanishsevish.io?style=flat-square)
![Stars](https://img.shields.io/github/stars/IsMaN-programmer/tanishsevish.io?style=flat-square)

[Overview](#overview) ·
[Features](#features) ·
[Tech Stack](#tech-stack) ·
[Architecture](#architecture) ·
[Installation](#installation)

</div>

---

## Overview

**Tanish Sevish** is a lightweight, student-oriented
matchmaking web application prototype initially
designed for the student community of Turin
Polytechnic University in Tashkent, Uzbekistan.

The project explores how a simple digital
interface can help students discover potential
connections based on their preferences
and academic year.

Built entirely with HTML, CSS, and Vanilla
JavaScript, the application demonstrates
frontend development without external
frameworks or a dedicated backend.

## Project Vision

Tanish Sevish explores the intersection of:

- Student communities
- Digital matchmaking
- Social discovery
- Multilingual user experiences
- Lightweight web applications
- Responsible online communication

The project aims to provide a simple
and accessible student discovery experience.

## Features

### Student Discovery

- Preference-based selection
- Academic year filtering
- First through fourth-year categories
- Dedicated discovery pages
- Student profile cards
- Simple and intuitive navigation

### Profile Management

- Client-side profile creation
- Profile photo selection
- Name and academic year fields
- Relationship status selection
- Telegram contact links
- Local profile deletion
- Required field validation

### Local Data Storage

- Browser-based LocalStorage
- Local profile persistence
- Automatic loading of saved profiles
- Image conversion using FileReader
- Category-specific profile storage

Profile information is stored locally in
the user's browser rather than in a
centralized database.

### Communication

- Telegram contact integration
- External communication links
- Dedicated project Telegram channel

The application does not implement
an internal messaging system.

### User Experience

- Responsive CSS layouts
- Interactive selection controls
- Dynamic DOM updates
- Mobile-friendly interface
- Framework-free frontend
- Client-side navigation

### Multilingual Interface

The landing page supports three languages:

| Language | Code |
|----------|------|
| English | EN |
| Russian | RU |
| Uzbek | UZ |

Users can switch between languages
directly from the navigation bar.

## How It Works

1. Open the application.
2. Select a preferred partner category.
3. Choose an academic year.
4. Navigate to the corresponding discovery page.
5. Explore locally available profiles.
6. Create a profile using the provided form.
7. Use Telegram links for external communication.

The current version demonstrates the
interaction flow using client-side storage.

## User Journey

```mermaid
flowchart TD
    A[Landing Page] --> B[Select Preference]
    B --> C[Select Academic Year]
    C --> D[Discovery Page]
    D --> E[Browse Local Profiles]
    D --> F[Create Profile]
    F --> G[Browser LocalStorage]
    G --> E
    E --> H[Telegram Contact]
```

## Tech Stack

### Frontend

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

### Development & Hosting

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?style=flat-square&logo=github&logoColor=white)

### Technology Overview

| Technology | Purpose |
|------------|---------|
| HTML5 | Application structure |
| CSS3 | Styling and responsive layouts |
| JavaScript | Application logic |
| DOM API | Dynamic interface updates |
| LocalStorage | Browser-based data persistence |
| FileReader API | Local profile image processing |
| Telegram Links | External communication |
| Git | Version control |
| GitHub Pages | Static website hosting |

## Architecture

Tanish Sevish follows a client-side
multi-page architecture.

The application does not require a backend
server, database service, package manager,
or frontend framework.

```mermaid
flowchart TD
    A[HTML Pages] --> B[JavaScript Logic]
    A --> C[CSS Styling]
    B --> D[Preference Selection]
    B --> E[Page Navigation]
    B --> F[Profile Management]
    B --> G[Language Switching]
    F --> H[(LocalStorage)]
    F --> I[FileReader API]
    F --> J[Telegram Links]
```

### Application Layers

| Layer | Responsibility |
|-------|----------------|
| Presentation | HTML pages and CSS |
| Application Logic | Vanilla JavaScript |
| Navigation | Preference-based page routing |
| Storage | Browser LocalStorage |
| Media | Client-side image processing |
| Communication | External Telegram links |

## Project Structure

```text
tanishsevish.io/
├── img/                  # Images and visual assets
├── index.html            # Landing page
├── result.html           # Discovery page - year 1
├── result2.html          # Discovery page - year 2
├── result3.html          # Discovery page - year 3
├── result4.html          # Discovery page - year 4
├── resultgirl.html       # Alternative category - year 1
├── resultgirl2.html      # Alternative category - year 2
├── resultgirl3.html      # Alternative category - year 3
├── resultgirl4.html      # Alternative category - year 4
├── agree.html            # User agreement page
├── User_Agreement_StudentDatingPlatform_UZB.txt
├── script.js             # Application logic
├── styles.css            # Global styles
└── README.md             # Project documentation
```

## Installation

### Prerequisites

- Modern web browser
- Git
- Optional local development server

No external dependencies, npm packages,
or compilation steps are required.

### 1. Clone the repository

```bash
git clone https://github.com/IsMaN-programmer/tanishsevish.io.git
cd tanishsevish.io
```

### 2. Run locally

The application can be opened through
`index.html` in a web browser.

For more consistent browser storage behavior,
using a local HTTP server is recommended.

### 3. Start a local server

If Python 3 is installed:

```bash
python -m http.server 8000
```

On systems where Python is available as
`python3`:

```bash
python3 -m http.server 8000
```

Open the application:

```text
http://localhost:8000
```

Alternatively, the project can be opened
using the Live Server extension in VS Code.

## Deployment

The application is suitable for static
website hosting.

### GitHub Pages

1. Open the repository settings.
2. Navigate to the Pages section.
3. Select Deploy from a branch.
4. Choose the main branch.
5. Select the root directory.
6. Save the configuration.

No build command is required.

### Other Hosting Platforms

The application can also be deployed to:

- Vercel
- Netlify
- Cloudflare Pages
- Traditional static web hosting

## Data Storage

The application uses the browser's
LocalStorage API to store locally
created profiles.

The stored information may include:

- Profile name
- Academic year
- Relationship status
- Profile image
- Telegram contact URL
- Local profile identifier

Data is specific to the browser and
website origin.

It is not synchronized between users,
devices, or different browsers.

Clearing browser storage may remove
locally saved profiles.

## Privacy & Responsible Use

Tanish Sevish is an independent student
project and is not an official resource
of Turin Polytechnic University.

The project's user agreement specifies
that users must be current university
students and at least 18 years old.

Users should:

- Respect other individuals' privacy.
- Obtain consent before sharing personal data.
- Avoid harassment and inappropriate behavior.
- Use the application responsibly.
- Avoid uploading sensitive personal information.

The current prototype does not implement
verified authentication, age verification,
or server-side moderation.

### User Agreement

- [Read User Agreement](./agree.html)
- [Download User Agreement](./User_Agreement_StudentDatingPlatform_UZB.txt)

## Current Project Status

Tanish Sevish is a frontend prototype
demonstrating student discovery,
profile management, multilingual interfaces,
and browser-based data persistence.

The current implementation does not
include a centralized backend, shared
user database, verified accounts, or
production-grade access control.

Further development and security improvements
are required before operating the project
as a public matchmaking service.

## Proposed Roadmap

### Frontend Foundation

- [x] Landing page
- [x] Preference selection
- [x] Academic year selection
- [x] Discovery pages
- [x] Profile creation interface
- [x] LocalStorage integration
- [x] Multilingual landing page
- [x] Telegram contact links
- [x] User agreement

### Future Improvements

- [ ] Refactor JavaScript into reusable modules
- [ ] Improve page-specific event handling
- [ ] Sanitize user-generated content
- [ ] Validate external contact URLs
- [ ] Improve accessibility
- [ ] Expand multilingual support
- [ ] Backend API development
- [ ] Secure user authentication
- [ ] Centralized database
- [ ] Consent and privacy controls
- [ ] Student and age verification
- [ ] Profile reporting and moderation
- [ ] Automated testing

## Learning Outcomes

This project demonstrates practical
experience with:

- Semantic HTML structure
- CSS layouts and responsive design
- JavaScript event handling
- DOM manipulation
- Client-side state management
- Browser storage APIs
- Image processing with FileReader
- Multilingual interface development
- Static website deployment

## Author

<div align="center">

### Sardor Ismanov — IsMaN

**Full-Stack Developer | AI & Technology Enthusiast**

Building practical digital products
and exploring new technologies.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/IsMaN-programmer)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sardor-ismanov-a27b3b3a7/)
[![Telegram](https://img.shields.io/badge/Telegram-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/IsMaN_Official)

</div>

## Project Community

[![Telegram Channel](https://img.shields.io/badge/Project_Telegram_Channel-229ED9?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/tanishsevish_channel)

---

<div align="center">

# Tanish Sevish

**Discover. Connect. Build Relationships.**

*Connecting students through digital experiences.*

Designed and developed by **IsMaN**

</div>
