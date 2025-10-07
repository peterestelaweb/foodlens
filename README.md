# FoodLens MVP

AI-powered food nutrition analysis application built with React, FastAPI, and YOLOv8n.

## Features

- 📸 **Photo Capture**: Take photos or upload images of food
- 🤖 **AI Detection**: Automatically detect food items using YOLOv8n
- 🍎 **Food Recognition**: Map detected items to USDA food database
- 📊 **Nutrition Analysis**: Calculate calories, protein, carbs, fat, and fiber
- 📱 **PWA Support**: Install as a mobile app
- 🔒 **Privacy First**: Images auto-delete after 48 hours

## Architecture

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   Frontend  │    │   Backend   │    │  Inference  │    │   Database  │
│   (React)   │◄──►│  (FastAPI)  │◄──►│   (YOLO)    │◄──►│  (Postgres) │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
         │                    │                    │
         ▼                    ▼                    ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   R2 Storage│    │   Cloud Run │    │   Supabase  │
│   (Images)  │    │   (Docker)  │    │    (Auth)   │
└─────────────┘    └─────────────┘    └─────────────┘
```

## Tech Stack

- **Frontend**: React 18, TypeScript, Tailwind CSS, Vite, PWA
- **Backend**: FastAPI, SQLAlchemy, PostgreSQL
- **Inference**: YOLOv8n, Cloud Run, Docker
- **Storage**: Cloudflare R2 (images), Neon/PostgreSQL (data)
- **Deployment**: Docker Compose, Cloud Run, Cloudflare Pages

## Quick Start

### Prerequisites

- Docker & Docker Compose
- Node.js 18+
- PostgreSQL (or use Docker Compose)
- Cloudflare R2 account

### Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd foodlens
```

2. Copy environment variables:
```bash
cp .env.example .env
```

3. Edit `.env` with your configuration:
```bash
# Database
DATABASE_URL=postgresql://foodlens:foodlens123@localhost:5432/foodlens

# Cloudflare R2
R2_ACCOUNT_ID=your_account_id
R2_ACCESS_KEY_ID=your_access_key_id
R2_SECRET_ACCESS_KEY=your_secret_access_key
R2_BUCKET_NAME=foodlens-images
```

4. Run with Docker Compose:
```bash
docker-compose up -d
```

5. Access the application:
- Frontend: http://localhost:3000
- Backend API: http://localhost:8000
- Inference API: http://localhost:8001

### Development

#### Frontend Only
```bash
cd frontend
npm install
npm run dev
```

#### Backend Only
```bash
cd backend
pip install -r requirements.txt
python seed_usda_data.py
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

#### Inference Only
```bash
cd inference
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8001
```

## API Endpoints

### Backend (Port 8000)

- `POST /images/presign` - Get presigned URL for image upload
- `POST /analyze` - Analyze image and detect foods
- `GET /analyses` - Get all analyses
- `GET /analyses/{id}` - Get specific analysis
- `POST /analyses/{id}/confirm` - Confirm food selections
- `GET /health` - Health check

### Inference (Port 8001)

- `POST /detect` - Run YOLO detection on image
- `GET /health` - Health check

## Usage

1. **Take Photo**: Click "Take Photo" to capture or upload an image
2. **Review Detections**: AI detects food items and suggests matching foods
3. **Select Foods**: Choose the correct food from suggestions and adjust portion size
4. **View Results**: See detailed nutrition information for your meal
5. **Save History**: All analyses are saved for future reference

## Performance Targets

- Upload Time: ≤ 3 seconds
- End-to-End Analysis: ≤ 8 seconds
- Nutrition Calculation: ≤ 1 second
- Cost: ≤ $0.01 per 1000 analyses

## Privacy & Security

- Images stored temporarily in private R2 bucket
- Auto-deletion after 48 hours
- No user registration required (anonymous usage)
- HTTPS only in production
- CORS configured for security

## Deployment

### Production Deployment

1. **Database**: Use Neon PostgreSQL or similar managed service
2. **Storage**: Configure Cloudflare R2 with lifecycle rules
3. **Inference**: Deploy to Cloud Run with auto-scaling
4. **Backend**: Deploy to Cloud Run or similar service
5. **Frontend**: Deploy to Cloudflare Pages or Vercel

### Cloudflare R2 Lifecycle Rule

```json
{
  "rules": [
    {
      "id": "delete-old-images",
      "status": "enabled",
      "action": {
        "type": "Delete"
      },
      "condition": {
        "age": 2
      }
    }
  ]
}
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

MIT License - see LICENSE file for details

## Support

For issues and questions:
- Create an issue in the repository
- Check the documentation
- Review the example environment file

---

**FoodLens MVP** - Built with ❤️ for healthy eating# foodlens
