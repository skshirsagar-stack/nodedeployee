# Node.js Application with Docker

A simple Node.js application with Express.js, Docker, and docker-compose support.

## Prerequisites

- Node.js 18+ (for local development)
- Docker and Docker Compose (for containerized deployment)

## Project Structure

```
.
├── server.js              # Main application file
├── package.json          # Project dependencies and scripts
├── Dockerfile            # Docker image configuration
├── docker-compose.yml    # Docker Compose configuration
├── .gitignore           # Git ignore rules
└── README.md            # This file
```

## Local Development

### Installation

```bash
npm install
```

### Running the Application

```bash
npm start
```

The application will start on `http://localhost:3000`

### Development Mode (with auto-reload)

```bash
npm run dev
```

## Docker Deployment

### Build and Run with Docker Compose

```bash
docker-compose up -d
```

The application will be available at `http://localhost:3000`

### View Logs

```bash
docker-compose logs -f app
```

### Stop the Application

```bash
docker-compose down
```

### Build Docker Image Manually

```bash
docker build -t node-app .
```

### Run Docker Container Manually

```bash
docker run -p 3000:3000 node-app
```

## API Endpoints

- `GET /` - Welcome message
- `GET /health` - Health check endpoint

## Environment Variables

- `PORT` - Server port (default: 3000)
- `NODE_ENV` - Environment mode (default: production)

## Development

To modify the application, edit `server.js` and restart the server.

## License

MIT
