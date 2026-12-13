# CivicGram — Location-Based Civic Engagement Platform

CivicGram is a web-based civic engagement platform designed to help citizens document and share public infrastructure issues through location-tagged photographic reports.

The platform combines evidence capture, GPS location data, interactive maps and community participation to create a centralized space for reporting and discovering civic issues.

Citizens can capture photographs with location and timestamp information, publish reports, explore reported issues on an interactive map and support reports submitted by other community members.

Developed as a collaborative college project by **Pravin Gaikwad and a teammate**.

> **Project Status:** College / academic project. The repository contains a single-page web application. Features described below are based on the submitted application source code.

## Project Overview

CivicGram focuses on making civic reporting more visual, location-aware and community-driven.

Instead of relying only on text-based complaints, users can submit photographic evidence containing geographical information and explore reported issues through an interactive map.

## Application Preview

The interface is designed for both mobile and desktop screens.

### Live Feed

Browse community-submitted civic reports, including photographs, descriptions, categories and location information.

| Mobile View | Desktop View |
|---|---|
| ![Live Feed Mobile](assets/screenshots/live-feed-mobile.png) | ![Live Feed Desktop](assets/screenshots/live-feed-desktop.png) |

### Secure Trace — Report Capture

Capture photographic evidence with location details, GPS coordinates, timestamps and satellite map references.

| Mobile View | Desktop View |
|---|---|
| ![Report Capture Mobile](assets/screenshots/report-capture-mobile.png) | ![Report Capture Desktop](assets/screenshots/report-capture-desktop.png) |

### Interactive Map

Explore submitted reports through geographical markers on an interactive map.

| Mobile View | Desktop View |
|---|---|
| ![Interactive Map Mobile](assets/screenshots/national-map-mobile.png) | ![Interactive Map Desktop](assets/screenshots/national-map-desktop.png) |

### Report Details

View individual reports, photographs and descriptions, and participate through comments and community actions.

| Mobile View | Desktop View |
|---|---|
| ![Report Details Mobile](assets/screenshots/report-detail-mobile.png) | ![Report Details Desktop](assets/screenshots/report-detail-desktop.png) |

### User Profile

View user information, submitted reports, saved reports and social connections.

| Mobile View | Desktop View |
|---|---|
| ![User Profile Mobile](assets/screenshots/user-profile-mobile.png) | ![User Profile Desktop](assets/screenshots/user-profile-desktop.png) |

### Authentication

Register or log in through the application's authentication interface.

| Mobile View | Desktop View |
|---|---|
| ![Authentication Mobile](assets/screenshots/authentication-mobile.png) | ![Authentication Desktop](assets/screenshots/authentication-desktop.png) |

## Key Features

- **Civic Issue Reporting** — Submit reports about roads, trash, safety, streetlights, water and parks.
- **GPS-Enabled Evidence Capture** — Capture photographs using the device camera with geographical information.
- **Location & Timestamp Overlay** — Add address information, GPS coordinates, UTC timestamp and satellite map imagery to captured evidence.
- **Interactive Map** — Explore submitted reports through a Leaflet-powered map.
- **Community Live Feed** — Browse reports submitted by other users.
- **Community Actions** — Support reports through upvotes, comments and saved posts.
- **User Profiles** — Maintain personal profiles with photographs, biographies and social information.
- **Follow System** — Follow other community members and explore their profiles.
- **Report Management** — Edit report descriptions and delete submitted reports.
- **Image Uploads** — Upload photographic evidence and profile images using ImgBB.
- **Responsive Interface** — Mobile-friendly navigation and a desktop sidebar.
- **Theme Customization** — Switch between Indigo and Emerald themes and enable Dark Mode.
- **Authentication** — User registration and login through Supabase Auth.

## Technology Stack

| Area | Technology |
|---|---|
| Structure | HTML5 |
| Styling | Tailwind CSS |
| Programming | JavaScript (ES6+) |
| Backend & Database | Supabase |
| Database Engine | PostgreSQL |
| Authentication | Supabase Auth |
| Maps | Leaflet.js |
| Map Data | OpenStreetMap |
| Satellite Imagery | Esri World Imagery |
| Image Hosting | ImgBB API |
| Geolocation | Browser Geolocation API |
| Image Processing | HTML5 Canvas API |
| Icons | Lucide |
| Fonts | Google Fonts |

## Application Architecture

CivicGram uses a single-page application architecture. Its frontend is contained in one HTML file, while external services provide authentication, database operations, mapping and image hosting.

```text
              Citizen / User
                    |
                    v
               CivicGram UI
                 index.html
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Supabase   Leaflet    Browser
       Backend     Maps     APIs
          |         |         |
          v         v         v
      PostgreSQL  OpenStreetMap  GPS
       Database   & Esri      Camera
          |
          v
      User Profiles
      Civic Reports
      Comments
      Upvotes
      Saved Posts
      Follow System

                    |
                    v
                 ImgBB API
                Image Hosting
```

## How It Works

1. Users register or log in through Supabase Authentication.
2. The application retrieves user profiles and community reports from Supabase.
3. Users can capture photographs using their device camera.
4. The application obtains geographical information through the browser's Geolocation API.
5. Captured evidence is processed using the HTML5 Canvas API, including location and timestamp information.
6. Images are uploaded to ImgBB, while report information is stored in Supabase.
7. Reports appear in the community feed and interactive map.
8. Other users can interact with reports through community actions.

## Project Structure

CivicGram uses a simple single-file frontend architecture.

```text
CivicGram/
│
├── index.html
├── README.md
│
└── assets/
    └── screenshots/
        ├── live-feed-mobile.png
        ├── live-feed-desktop.png
        ├── report-capture-mobile.png
        ├── report-capture-desktop.png
        ├── national-map-mobile.png
        ├── national-map-desktop.png
        ├── report-detail-mobile.png
        ├── report-detail-desktop.png
        ├── user-profile-mobile.png
        ├── user-profile-desktop.png
        ├── authentication-mobile.png
        └── authentication-desktop.png
```

The HTML file contains the application's markup, styling and JavaScript functionality. External libraries and services are loaded through CDN links and APIs.

## Getting Started

### Prerequisites

- A modern web browser.
- Internet connection.
- Access to the configured Supabase project.
- A configured ImgBB API key.

### Run Locally

Clone the repository:

```bash
git clone https://github.com/pravinga513/CivicGram.git
```

Navigate to the project directory:

```bash
cd CivicGram
```

Open `index.html` in a browser, or use a local development server.

For example, with VS Code, you can use the Live Server extension.

### Backend Configuration

The application relies on external services:

- **Supabase:** Authentication and database operations.
- **ImgBB:** Image uploads.
- **OpenStreetMap / Esri:** Map tiles and satellite imagery.

A working Supabase project with the database tables and permissions expected by the application is required.

Browser camera and geolocation access generally require HTTPS or localhost.

> **Security:** Do not publish private API keys or service-role credentials. Configure appropriate Supabase Row Level Security policies and rotate any credentials that have been exposed.

## Project Objective

The objective of CivicGram was to explore how web technologies, geographical data and cloud-based services can be combined to create a community-driven civic reporting platform.

The project provided practical experience in frontend development, backend integration, database operations, authentication, geolocation, interactive mapping and image processing.

## Development Team

**Pravin Gaikwad & Project Teammate**

Developed collaboratively as a college academic project.

## Project Information

| Detail | Information |
|---|---|
| Project Name | CivicGram |
| Project Type | College Team Project |
| Application Type | Web Application |
| Architecture | Single-Page Application |
| Frontend | HTML, Tailwind CSS, JavaScript |
| Backend | Supabase |
| Database | PostgreSQL |
| Repository | GitHub |
| Development | Pravin Gaikwad & Teammate |

---

*CivicGram — Turning civic observations into community action.*
