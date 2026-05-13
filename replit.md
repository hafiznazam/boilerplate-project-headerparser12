# Request Header Parser Microservice

A freeCodeCamp API microservice project built with Node.js and Express.

## Overview

This app parses request headers and returns the client's IP address, preferred language, and software (user agent) via the `/api/whoami` endpoint.

## Project Structure

- `index.js` - Main Express server
- `views/index.html` - Frontend HTML page
- `public/style.css` - Stylesheet
- `.env` - Environment variables (PORT=5000)

## API Endpoints

- `GET /` - Serves the frontend page
- `GET /api/hello` - Returns `{"greeting": "hello API"}`
- `GET /api/whoami` - Returns `{"ipaddress":"...","language":"...","software":"..."}`

## Setup

- Runtime: Node.js 20
- Package manager: npm
- Port: 5000
- Host: 0.0.0.0

## Running

```bash
npm install
node index.js
```

## Dependencies

- `express` - Web framework
- `cors` - Cross-origin resource sharing
- `dotenv` - Environment variable management
