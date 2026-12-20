# Alma Connect

Alma Connect is a full-stack alumni association platform built with the MERN stack. It helps students, alumni, and administrators stay connected through networking, real-time communication, events, career support, and fundraising.

## Highlights

- Role-based access for students, alumni, and administrators
- Real-time chat and video rooms with Socket.IO and WebRTC
- Alumni and event discovery
- AI-powered career guidance and chatbot features
- Resume upload and PDF parsing
- Fundraising and Razorpay donation integration
- Notification and admin dashboards

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | React, React Router, Tailwind CSS, Bootstrap, Axios |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Tokens (JWT), bcrypt |
| Real-time features | Socket.IO, WebRTC |
| AI and services | OpenAI API, Razorpay |

## Architecture

```text
React frontend
      |
      | REST API / WebSockets
      v
Express backend
      |
      +--> MongoDB
      +--> OpenAI API
      +--> Razorpay
```

## Project Structure

```text
Alma-Connect/
|-- Backend/
|   |-- config/       # Database configuration
|   |-- controllers/  # Request and business logic
|   |-- middleware/   # Authentication middleware
|   |-- models/       # Mongoose models
|   |-- routes/       # Express API routes
|   `-- server.js     # Backend entry point
|-- Frontend/
|   |-- public/       # Static assets
|   `-- src/          # React application
|-- LICENSE
`-- README.md
```

## Prerequisites

- Node.js 18 or later
- npm
- MongoDB, either local or hosted
- API keys for any integrations you want to use

## Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/ShridhiGupta/Alma-Connect.git
cd Alma-Connect
```

### 2. Configure the backend

```bash
cd Backend
npm install
```

Create `Backend/.env` manually.

```dotenv
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/alma-connect
JWT_SECRET=replace-with-a-long-random-secret

OPENAI_API_KEY=your-openai-api-key
OPENAI_MODEL=gpt-3.5-turbo

RAZORPAY_KEY_ID=your-razorpay-key-id
RAZORPAY_KEY_SECRET=your-razorpay-key-secret
```

Start the backend:

```bash
npm run dev
```

The API runs at `http://localhost:5000` by default.

### 3. Configure the frontend

Open a second terminal from the repository root:

```bash
cd Frontend
npm install
```

Create `Frontend/.env` if you need to override the default API addresses:

```dotenv
REACT_APP_API_BASE_URL=http://localhost:5000/api
REACT_APP_SOCKET_URL=http://localhost:5000
```

Start the React development server:

```bash
npm start
```

The frontend normally runs at `http://localhost:3000`. 

## Available Scripts

### Backend

| Command | Purpose |
| --- | --- |
| `npm start` | Start the server with Node.js |
| `npm run dev` | Start the server with Nodemon |

### Frontend

| Command | Purpose |
| --- | --- |
| `npm start` | Start the React development server |
| `npm run build` | Create a production build |
| `npm test` | Run the test runner |

## User Roles

| Role | Access |
| --- | --- |
| Student | Browse alumni and events, communicate, and use career guidance |
| Alumni | Network with students and contribute to events and mentorship |
| Admin | Manage users and platform content |

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `PORT` | No | Backend port. Defaults to `5000` |
| `MONGO_URI` | Yes | MongoDB connection string |
| `JWT_SECRET` | Yes | Secret used to sign authentication tokens |
| `OPENAI_API_KEY` | For AI features | OpenAI API key |
| `OPENAI_MODEL` | No | OpenAI model name. Defaults to `gpt-3.5-turbo` |
| `RAZORPAY_KEY_ID` | For donations | Razorpay key ID |
| `RAZORPAY_KEY_SECRET` | For donations | Razorpay key secret |
| `REACT_APP_API_BASE_URL` | No | Frontend REST API base URL |
| `REACT_APP_SOCKET_URL` | No | Socket.IO server URL |

## Contributing

1. Fork the repository.
2. Create a feature branch.
3. Make and test your changes.
4. Open a pull request with a clear description.

## License

This project is licensed under the terms included in the [LICENSE](./LICENSE) file.
