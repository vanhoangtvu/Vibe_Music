# 🎧 VibeCloud Music

A modern music streaming platform with live broadcast capabilities, built with Spring Boot 3 and Next.js 14.

## ✨ Features

### User Features
- 🎵 **Music Streaming** - HLS-based audio streaming
- 📤 **Upload & Share** - Upload your own music (MP3, WAV, FLAC)
- 📋 **Playlists** - Create and manage custom playlists
- ❤️ **Social** - Like, comment, and follow artists
- 🔴 **Live Broadcast** - Real-time synchronized music listening
- 🎨 **Modern UI** - Beautiful, responsive interface with dark mode

### Admin Features
- 👥 **User Management** - Manage user accounts and permissions
- 🎵 **Content Moderation** - Approve and moderate uploaded tracks
- 📊 **Analytics** - Track statistics and user engagement
- 🔴 **Live Control** - Start, pause, and manage live broadcasts

## 🛠️ Tech Stack

### Backend
- **Spring Boot 3.2** - Java 17
- **MySQL** - Database
- **MinIO** - Object storage
- **Redis** - Caching
- **RabbitMQ** - Message queue
- **FFmpeg** - Audio processing & HLS conversion
- **JWT** - Authentication
- **WebSocket** - Real-time features

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type safety
- **TailwindCSS** - Styling
- **shadcn/ui** - UI components
- **HLS.js** - Audio streaming
- **Zustand** - State management
- **SockJS + STOMP** - WebSocket client

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- Java 17 (for local development)
- Node.js 20+ (for local development)
- FFmpeg (for local development)

### Using Docker Compose (Recommended)

```bash
# Clone the repository
git clone <repository-url>
cd VibeCloud_Music

# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down
```

Services will be available at:
- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:8080
- **MinIO Console**: http://localhost:9001
- **RabbitMQ Management**: http://localhost:15672

### Local Development

#### Backend

```bash
cd backend

# Install dependencies
mvn clean install

# Run application
mvn spring-boot:run
```

#### Frontend

```bash
cd frontend

# Install dependencies
npm install

# Run development server
npm run dev
```

## 📁 Project Structure

```
VibeCloud_Music/
├── backend/
│   ├── src/main/java/com/vibecloud/music/
│   │   ├── config/          # Configuration classes
│   │   ├── controller/      # REST controllers
│   │   ├── dto/             # Data Transfer Objects
│   │   ├── entity/          # JPA entities
│   │   ├── enums/           # Enumerations
│   │   ├── exception/       # Exception handlers
│   │   ├── repository/      # Data repositories
│   │   ├── security/        # Security & JWT
│   │   └── service/         # Business logic
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── app/             # Next.js app router
│   │   ├── components/      # React components
│   │   ├── lib/             # Utilities & API client
│   │   └── types/           # TypeScript types
│   └── package.json
├── nginx/
│   └── nginx.conf           # Nginx configuration
└── docker-compose.yml       # Docker services
```

## 🔑 Environment Variables

### Backend (.env or application.yml)
```yaml
spring.datasource.url=jdbc:mysql://localhost:3306/VibeCloud_Music
spring.datasource.password=1111
app.jwt.secret=your-secret-key
app.minio.endpoint=http://localhost:9000
```

### Frontend (.env.local)
```
NEXT_PUBLIC_API_URL=http://localhost:8080/api
NEXT_PUBLIC_WS_URL=http://localhost:8080/ws
```

## 📚 API Documentation

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user

### Tracks
- `POST /api/tracks/upload` - Upload track
- `GET /api/tracks/{id}` - Get track details
- `PUT /api/tracks/{id}` - Update track
- `DELETE /api/tracks/{id}` - Delete track
- `GET /api/tracks/public/popular` - Get popular tracks
- `GET /api/tracks/public/recent` - Get recent tracks
- `GET /api/tracks/search` - Search tracks

### Social
- `POST /api/social/tracks/{id}/like` - Like track
- `DELETE /api/social/tracks/{id}/like` - Unlike track
- `POST /api/social/tracks/{id}/comments` - Add comment
- `GET /api/social/tracks/{id}/comments` - Get comments
- `POST /api/social/users/{id}/follow` - Follow user
- `DELETE /api/social/users/{id}/follow` - Unfollow user

### Live Broadcast (Admin)
- `POST /api/live/start` - Start broadcast
- `POST /api/live/stop` - Stop broadcast
- `POST /api/live/pause` - Pause broadcast
- `POST /api/live/resume` - Resume broadcast
- `GET /api/live/current` - Get current broadcast

## 🎯 Key Features Explained

### HLS Streaming
Audio files are automatically converted to HLS format using FFmpeg:
- Segmented into 10-second chunks
- AAC codec, 192kbps bitrate
- Stored in MinIO object storage
- Streamed via HLS.js on frontend

### Live Broadcast
Synchronized music listening across all users:
- Admin starts a live broadcast
- WebSocket notifies all clients
- Clients calculate playback offset
- Everyone hears the same part at the same time

### Authentication
JWT-based authentication with role-based access control:
- User registration with email verification
- Password encryption with BCrypt
- Access & refresh tokens
- Role-based permissions (USER, ADMIN)

## 🧪 Testing

```bash
# Backend tests
cd backend
mvn test

# Frontend tests
cd frontend
npm test
```

## 📝 Default Credentials

### Application
**Admin account is automatically created on first startup:**
- Username: `admin`
- Password: `vanhoangadmin123`
- Email: admin@vibecloud.com
- Role: ADMIN

**Test User:**
- Username: `testuser`
- Password: `123456`

### Services
- **MySQL**: root / 1111
- **MinIO**: minioadmin / minioadmin
- **RabbitMQ**: guest / guest

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- Spring Boot for the amazing framework
- Next.js team for the modern React framework
- shadcn for the beautiful UI components
- FFmpeg for audio processing capabilities

## 📧 Contact

For questions or support, please open an issue on GitHub.

---

**Made with ❤️ by the VibeCloud Team**

# Vibe_Music
