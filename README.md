# WEBD 172 — Lecture 11C JWT Authentication Demo

This project extends the Lecture 11B registration/login demo and adds:

- JSON Web Tokens (JWT)
- `jsonwebtoken`
- `.env` configuration with `dotenv`
- Bearer tokens
- authentication middleware
- `jwt.verify()`
- `req.user`
- a protected `/api/profile` route

## Install

```bash
npm install
```

## Environment File

Copy `.env.example` and rename the copy to `.env`.

You can generate a secret by doing the following:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Then add your secret:

```text
JWT_SECRET=your_long_random_secret_here
```

```bash
npm install dotenv
```

Do not commit `.env` to GitHub.

## Start MongoDB

This demo uses:

```text
mongodb://127.0.0.1:27017/authApi
```

## Start the Server

```bash
npm start
```

or:

```bash
npm run dev
```

Server:

```text
http://localhost:3000
```

## Register

POST:

```text
http://localhost:3000/api/register
```

JSON body:

```json
{
  "name": "Johnny-Sante Shulbe",
  "email": "johnny@example.com",
  "password": "Sante123"
}
```

```json
{
  "name": "Alex Smith",
  "email": "alex@example.com",
  "password": "Smith123"
}
```

```json
{
  "name": "Kelly Malcom",
  "email": "kelly@example.com",
  "password": "Malcom123"
}
```

## Login

POST:

```text
http://localhost:3000/api/login
```

JSON body:

```json
{
  "email": "johnny@example.com",
  "password": "Sante123"
}
```

```json
{
  "email": "alex@example.com",
  "password": "Smith123"
}
```

```json
{
  "email": "kelly@example.com",
  "password": "Malcom123"
}
```

A successful login now returns a token:

```json
{
  "message": "Login successful",
  "token": "..."
}
```

Copy the token.

## Protected Profile Route

GET:

```text
http://localhost:3000/api/profile
```

First test it without a token. You should receive:

```text
401 Unauthorized
```

Then add this request header:

```text
Authorization: Bearer YOUR_TOKEN_HERE
```

A valid token should return the user's profile without the password field.

```json
{
  "user": {
    "_id": "6b0d160f844c2b729c6eef32",
    "name": "Johnny-Sante Shulbe",
    "email": "johnny@example.com",
    "__v": 0
  }
}
```

```json
{
  "user": {
    "_id": "6b0d1666844c2b729c6eef33",
    "name": "Alex Smith",
    "email": "alex@example.com",
    "__v": 0
  }
}
```

```json
{
  "user": {
    "_id": "6b0d169e844c2b729c6eef34",
    "name": "Kelly Malcom",
    "email": "kelly@example.com",
    "__v": 0
  }
}
```

## create a new repository on the command line

```text
echo "# WEBD172-homework11-auth-api" >> README.md
git init
git add .
git commit -m "authenticate Token"
git branch -M main
git remote add origin https://github.com/johnnysanteshulbe/WEBD172-homework11-auth-api.git
git push -u origin main
```

## GitHub repository URL

```text
https://github.com/johnnysanteshulbe/WEBD172-homework11-auth-api
```
