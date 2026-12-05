# Cloud Gallery

Cloud Gallery is a full-stack image gallery application built with Node.js, Express, MongoDB, and AWS S3/CloudFront.

## Overview

Users can register and sign in, upload and manage images, browse the public gallery, like images, organize images into albums, and download or copy image links. Users can edit or delete their own images, while administrators can manage all images.

## Main features

- User registration and login
- JWT-based authentication
- Public image gallery and search
- Image upload with size and file type validation
- Image titles and lightbox viewing
- Likes and personal albums
- Account image management
- Admin dashboard
- AWS S3 storage with CloudFront delivery
- Docker support

## Technology stack

- Node.js 20+
- Express
- MongoDB and Mongoose
- JWT and bcrypt
- AWS SDK, S3, and CloudFront
- Multer
- HTML, CSS, and JavaScript
- Docker

## Getting started

1. Install Node.js 20 or newer and npm.
2. Install project dependencies with `npm install`.
3. Create the required environment configuration for MongoDB and AWS.
4. Start the application with `node server.js`.
5. Open `http://localhost:3000/` in a browser.

This project also includes a Dockerfile for containerized deployment.

## Project structure

- `server.js` - Application entry point
- `routes/` - API route definitions
- `controllers/` - Image and album request handling
- `middlewares/` - Authentication, uploads, and error handling
- `models/` - MongoDB data models
- `services/` - AWS S3 integration
- `public/` - Browser pages, JavaScript, and styles
- `tests/` - Reserved for automated tests
