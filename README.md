# REST API Checkpoint

Simple Express + Mongoose REST API for a `User` model.

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create `config/.env` with your MongoDB connection string:
   ```env
   PORT=5000
   MONGO_URI=mongodb://127.0.0.1:27017/checkpoint_rest_api
   ```
3. Start the server:
   ```bash
   npm start
   ```

## Routes

- `GET /users`
- `POST /users`
- `PUT /users/:id`
- `DELETE /users/:id`
