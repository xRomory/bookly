# Bookly

**Bookly** is a hotel booking web application built with **ReactJS**, **Django**, and **MySQL**.  
It provides a platform for users to manage hotel listings, view locations on an interactive map, and perform CRUD operations seamlessly.

---

## Features

- **Hotel Management** – Create, read, update, and delete hotel listings.  
- **Interactive Maps** – Integrated with **React Leaflet** for visualizing hotel locations.  
- **Geolocation Support** – Uses PSA-sourced data to accurately map user-input addresses.  
- **Responsive UI** – Built with **TailwindCSS** and **SCSS** for fast, adaptive styling.  
- **Full-Stack Integration** – REST API powered by **Django ORM** and **Django REST Framework**.  

---

## Tech Stack

**Frontend:** ReactJS, TailwindCSS, SCSS, React-Leaflet  
**Backend:** Django, Django REST Framework, MySQL  

---

## Installation & Setup

### Prerequisites
- Node.js  
- Python 3.x  
- MySQL  

### Frontend Setup
```bash
# Clone the frontend branch
git clone -b bookly-frontend https://github.com/xRomory/bookly.git
cd bookly

# Install dependencies
npm install
```

### Backend Setup
```bash
# Run migrations
python manage.py migrate

# Start the development server
python manage.py runserver
```

## Key Dependencies

- [ReactJS](https://react.dev/)
- [TailwindCSS](https://tailwindcss.com/)
- [React Leaflet](https://react-leaflet.js.org/)
- [SASS / SCSS](https://sass-lang.com/)
- [Django](https://www.djangoproject.com/)
- [Django REST Framework](https://www.django-rest-framework.org/)

---

## Author

**Romory ([@xRomory](https://github.com/xRomory))**  
**Program:** Information Management  
**Project:** 2nd Year - 3rd Term Course Project (A.Y. 2024-2025)
**GitHub:** [https://github.com/xRomory](https://github.com/xRomory)
