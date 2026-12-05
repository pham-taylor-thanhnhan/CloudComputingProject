# Cloud Gallery

Cloud Gallery is a full-stack image gallery application built with Node.js, Express, MongoDB, and Amazon S3/CloudFront. It provides user registration and login, image uploads, public image browsing, personal albums, likes, image management, and an admin dashboard.

The project uses:

- **Node.js and Express 5** for the HTTP server and REST API
- **MongoDB with Mongoose** for users, images, and albums
- **JWT and bcrypt** for authentication and password hashing
- **Amazon S3** for image object storage
- **Amazon CloudFront** for serving uploaded images
- **Multer** for multipart uploads with image type and size validation
- **Vanilla HTML, CSS, and JavaScript** for the browser interface
- **Docker** for containerized deployment

## Features

### Public gallery

- Displays all uploaded images in descending upload order
- Searches images by title in the browser
- Opens images in a lightbox
- Copies image URLs to the clipboard
- Downloads images through the CloudFront link

### Accounts

- Registers new user accounts
- Logs in with a username and password
- Issues JWT tokens valid for 24 hours
- Stores the token and basic user data in browser `localStorage`
- Protects account, upload, and album operations with JWT authentication

### Image management

- Uploads JPG, JPEG, PNG, and WEBP files
- Limits uploads to 5 MB
- Supports an optional image title
- Lists every image on the public gallery
- Lists the signed-in user's uploads
- Allows the uploader or an admin to rename or delete an image
- Deletes the image metadata from MongoDB and the object from S3

### Albums and likes

- Automatically creates a system `Liked` album for each user
- Allows users to create, rename, and delete custom albums
- Adds or removes images from custom albums
- Adds or removes images from the `Liked` album
- Restricts album access to its owner

### Admin dashboard

- Lists all uploaded images
- Shows each image title and uploader
- Allows an admin to delete any image
- Restricts dashboard access by the JWT role claim

## Architecture

```text
Browser
  |
  | HTTP / JSON / multipart form data
  v
Express server (server.js)
  |-- Static files from public/
  |-- /api/auth/*             Authentication
  |-- /api/upload             Image upload
  |-- /api/images/*           Image operations
  |-- /api/albums/*           Album operations
  `-- /api/admin/dashboard    Admin access check
  |
  +--> MongoDB Atlas/MongoDB via Mongoose
  |
  `--> Amazon S3 via AWS SDK
           |
           `--> Amazon CloudFront public URL
```

The browser sends a JWT as `Authorization: Bearer <token>` for protected requests. Public gallery and public image listing operations do not require authentication.

## Project structure

```text
.
|-- Dockerfile
|-- package.json
|-- server.js
|-- controllers/
|   |-- albumController.js
|   `-- imageController.js
|-- middlewares/
|   |-- auth.js
|   |-- errorHandler.js
|   `-- upload.js
|-- models/
|   |-- Album.js
|   |-- Image.js
|   `-- User.js
|-- public/
|   |-- index.html
|   |-- account.html
|   |-- admin.html
|   |-- login.html
|   |-- register.html
|   |-- js/app.js
|   |-- pages/
|   `-- styles/
|-- routes/
|   |-- albums.js
|   |-- auth.js
|   `-- images.js
|-- services/
|   `-- s3.js
`-- tests/
```

## Prerequisites

Install the following:

- Node.js 20 or newer
- npm
- MongoDB or a MongoDB Atlas database
- An AWS account
- An S3 bucket
- AWS credentials with read/write access to the bucket
- Optional: Docker and Docker Compose

## Environment variables

Create a `.env` file in the repository root:

```dotenv
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/cloud_gallery
JWT_SECRET=replace-with-a-long-random-secret

AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your-access-key-id
AWS_SECRET_ACCESS_KEY=your-secret-access-key
AWS_BUCKET_NAME=your-s3-bucket-name
CLOUDFRONT_URL=https://your-cloudfront-distribution.example
```

### Variable reference

| Variable | Required | Description |
|---|---:|---|
| `PORT` | No | HTTP port. Defaults to `3000`. |
| `MONGODB_URI` | Yes | MongoDB or MongoDB Atlas connection string. |
| `JWT_SECRET` | Yes | Secret used to sign and verify JWT tokens. |
| `AWS_REGION` | Yes | AWS region containing the S3 bucket. |
| `AWS_ACCESS_KEY_ID` | Yes | AWS access key ID. |
| `AWS_SECRET_ACCESS_KEY` | Yes | AWS secret access key. |
| `AWS_BUCKET_NAME` | Yes | S3 bucket used to store uploaded objects. |
| `CLOUDFRONT_URL` | Yes | CloudFront base URL, without a trailing slash. |

Do not commit `.env`, AWS credentials, or JWT secrets to source control.

## AWS setup

1. Create an S3 bucket for uploaded images.
2. Create CloudFront distribution that serves the S3 bucket as its origin.
3. Configure public or authenticated access according to your deployment requirements.
4. Set `CLOUDFRONT_URL` to the distribution domain, for example:

   ```text
   https://d111111abcdef8.cloudfront.net
   ```

5. Grant the configured AWS identity permission for S3 operations used by the application:

   - `s3:PutObject`
   - `s3:DeleteObject`

The application stores the returned CloudFront URL in MongoDB. Deletion reconstructs the S3 key by removing the `CLOUDFRONT_URL` prefix from the stored URL.

## Local development

### 1. Install dependencies

```powershell
npm install
```

### 2. Configure environment variables

Create `.env` as described above.

### 3. Start the server

```powershell
node server.js
```

Alternatively, run the server with a development process manager such as `nodemon`:

```powershell
npx nodemon server.js
```

Open `http://localhost:3000/pages/index.html` or `http://localhost:3000/`.

The root `index.html` redirects browsers to `/pages/index.html`.

## Docker

Build the image:

```powershell
docker build -t cloud-gallery .
```

Run the container:

```powershell
docker run --name cloud-gallery --env-file .env -p 3000:3000 cloud-gallery
```

The container runs `node server.js` on port `3000`.

## Browser pages

| Page | Purpose |
|---|---|
| `/pages/index.html` | Public image gallery |
| `/pages/login.html` | Login form |
| `/pages/register.html` | Registration form |
| `/pages/account.html` | Uploads, user images, likes, and albums |
| `/pages/album.html?id=<albumId>` | Album details and album image management |
| `/pages/admin.html` | Admin image management dashboard |

The JWT and user object are stored in browser `localStorage`. Calling `Log out` removes these values and returns the user to the public gallery.

## REST API

All protected endpoints require:

```http
Authorization: Bearer <jwt>
```

### Authentication

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | No | Register a `user` account |
| `POST` | `/api/auth/login` | No | Login and receive a JWT |

Registration body:

```json
{
  "username": "newuser",
  "password": "secure-password"
}
```

Login body:

```json
{
  "username": "newuser",
  "password": "secure-password"
}
```

Login response:

```json
{
  "success": true,
  "token": "<jwt>",
  "user": {
    "id": "<mongo-user-id>",
    "username": "newuser",
    "role": "user"
  }
}
```

Registration always assigns the `user` role. To create or promote an admin, update the user's `role` field in MongoDB directly.

### Images

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| `POST` | `/api/upload` | Yes | Upload one image |
| `GET` | `/api/images` | No | List all images |
| `GET` | `/api/me/images` | Yes | List the signed-in user's images |
| `PATCH` | `/api/images/:id` | Owner or admin | Rename an image |
| `DELETE` | `/api/images/:id` | Owner or admin | Delete an image |
| `POST` | `/api/images/:id/like` | Yes | Toggle an image in the user's `Liked` album |

Example multipart upload:

```powershell
curl.exe -X POST "http://localhost:3000/api/upload" `
  -H "Authorization: Bearer $TOKEN" `
  -F "image=@G:\photos\example.jpg" `
  -F "title=Example image"
```

Example title update:

```powershell
curl.exe -X PATCH "http://localhost:3000/api/images/<image-id>" `
  -H "Authorization: Bearer $TOKEN" `
  -H "Content-Type: application/json" `
  -d "{\"title\":\"New title\"}"
```

Upload validation:

- Maximum size: 5 MB
- Allowed MIME types: `image/jpeg`, `image/png`, `image/jpg`, `image/webp`
- Accepted field name for multipart upload: `image`

### Albums

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| `GET` | `/api/albums` | Yes | List the signed-in user's albums |
| `GET` | `/api/albums/:id` | Owner | Get an album |
| `POST` | `/api/albums` | Yes | Create an album |
| `PATCH` | `/api/albums/:id` | Owner | Rename an album |
| `DELETE` | `/api/albums/:id` | Owner | Delete a custom album |
| `POST` | `/api/albums/:albumId/images` | Owner | Add an image to an album |
| `DELETE` | `/api/albums/:albumId/images/:imageId` | Owner | Remove an image from an album |

Create album body:

```json
{
  "name": "Travel"
}
```

Add image body:

```json
{
  "imageId": "<mongo-image-id>"
}
```

### Admin

| Method | Endpoint | Authentication | Description |
|---|---|---|---|
| `GET` | `/api/admin/dashboard` | Admin | Confirm admin dashboard access |

## Data models

### User

- `username`: required and unique
- `password`: bcrypt hash
- `role`: `user` or `admin`
- `createdAt` and `updatedAt`

### Image

- `title`: required
- `url`: CloudFront URL
- `uploadedBy`: reference to `User`
- `createdAt`

### Album

- `name`: required and trimmed
- `owner`: reference to `User`
- `isSystem`: identifies the automatic `Liked` album
- `images`: references to `Image`
- `createdAt` and `updatedAt`

## Error responses

The API generally returns JSON responses in this form:

```json
{
  "success": false,
  "error": "A human-readable error message"
}
```

Typical status codes:

| Status | Meaning |
|---:|---|
| `400` | Invalid input or malformed request |
| `401` | Missing, invalid, or expired JWT |
| `403` | Valid JWT without sufficient ownership or role |
| `404` | Resource not found |
| `500` | Server, database, or service error |

## Tests

The `tests/` directory currently has no test files, and `package.json` does not define a working test runner. The test script is currently a placeholder:

```text
npm test
```

Before production use, add focused tests for authentication, authorization, image validation, album ownership, S3 operations, and MongoDB behavior.

## Security notes

- Passwords are hashed with bcrypt.
- Registration cannot assign an admin role.
- JWT-protected routes verify tokens and role or ownership claims.
- Image and album mutations are restricted by ownership or admin role.
- Uploaded original filenames are sanitized before object key creation.
- Browser-facing image values are HTML-escaped and URLs are encoded where appropriate.
- Keep `JWT_SECRET` private and rotate it if it is exposed.
- Replace local AWS credentials with an IAM role or workload identity in production where possible.
- Add HTTPS, stricter user validation, rate limiting, and centralized logging before Internet-facing production deployment.

## Troubleshooting

### MongoDB connection failure

- Verify `MONGODB_URI`.
- Confirm MongoDB is running or that the Atlas IP allowlist permits the server.
- Confirm database credentials and network access.

### JWT invalid or expired

- Log in again to receive a new token.
- Ensure `JWT_SECRET` is the same value used when starting the server.
- Send the token as `Authorization: Bearer <token>`.

### S3 upload failure

- Verify the AWS region, bucket name, credentials, and IAM permissions.
- Confirm the bucket exists and the application identity can call `PutObject`.
- Check that `CLOUDFRONT_URL` is a valid distribution base URL.

### Image deleted from MongoDB but not S3

The delete controller logs S3 deletion errors but continues deleting MongoDB metadata. Confirm CloudFront/S3 URLs and IAM `DeleteObject` permission if this occurs.

## License

No license is currently defined in `package.json`. Add a license if the project will be distributed publicly.
