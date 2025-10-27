# Bookly

**Bookly** is a hotel booking web application built with **ReactJS**, **Django**, and **MySQL**.  
It provides a platform for users to manage hotel listings, view locations on an interactive map, and perform CRUD operations seamlessly.

---

## Features

- **Hotel Management** – Create, read, update, and delete hotel listings.  
- **Interactive Maps** – Integrated with **React Leaflet** for visualizing hotel locations.  
- **Geolocation Support** – Uses PSA-sourced data to accurately map user-input addresses.  
- **Full-Stack Integration** – REST API powered by **Django ORM** and **Django REST Framework**.
- **Property Type Filtering** – Filter rooms based on categories like **Hotels**, **Motels**, **Apartments**, and **Villas**.  
- **Amenities Display** – Each room type includes key amenities such as Wi-Fi, Parking, Pool Access, and more.  
- **Dynamic Homepage** – Displays property categories and featured brands dynamically using mapped data.  
- **Leaflet Geocoding Integration** – Auto-adjusts property map pins based on address, region, and city input.  
- **Booking Modal Flow** – Multi-step booking process with personal info collection and transaction review.  
- **Authentication System** – User registration and login with **Django Token Authentication** and **Axios** token management on the frontend.

---

### User Features
- **Dual Role System** – Users can act as either a **Room Provider** or a **Guest**, allowing both booking and property hosting.  
- **Room Listing Management** – Providers can upload room details, prices, images, and amenities.  
- **Booking Flow** – Guests can select check-in/check-out dates, review booking details, and confirm reservations.  
- **Transaction System** – Each booking is linked to a transaction record for transparency.  
- **Search & Filter** – Find properties by name, type (Hotel, Apartment, Villa, etc.), or price range.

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

## About

**Romory ([@xRomory](https://github.com/xRomory))**  
**Course:** Information Management  
**Project:** 2nd Year - 3rd Term Course Project (A.Y. 2024-2025)
**GitHub:** [https://github.com/xRomory](https://github.com/xRomory)
