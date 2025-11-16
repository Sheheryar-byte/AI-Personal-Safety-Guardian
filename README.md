# AI Personal Safety Guardian

A full-stack web application that detects real-world threats from image, video, audio, or text input using the Google Gemini API.

## 🎯 Features

- **Multi-Modal Threat Detection**: Analyze threats from images, videos, audio recordings, or text
- **Real-Time Analysis**: Get instant threat assessments with confidence scores
- **Actionable Recommendations**: Receive specific safety actions based on detected threats
- **Modern UI**: Beautiful, responsive interface built with Next.js and Tailwind CSS
- **Production Ready**: Configured for deployment on Vercel (frontend) and Render (backend)

## 📁 Project Structure

```
AI Personal Safety Guardian/
├── frontend/                 # Next.js frontend application
│   ├── app/                  # Next.js app router pages
│   │   ├── page.tsx         # Home page
│   │   ├── mode/[mode]/     # Dynamic mode pages
│   │   ├── results/         # Results display page
│   │   └── error/           # Error page
│   ├── components/          # React components
│   │   ├── FileUploader.tsx
│   │   ├── AudioRecorder.tsx
│   │   └── ThreatResult.tsx
│   ├── lib/                 # API client
│   │   └── api.ts
│   └── package.json
│
└── backend/                 # Node.js/Express backend
    ├── server.js            # Express server
    ├── routes/              # API route handlers
    │   ├── analyzeImage.js
    │   ├── analyzeVideo.js
    │   ├── analyzeAudio.js
    │   ├── textAnalysis.js
    │   └── safeRoute.js
    ├── controllers/         # Business logic
    │   ├── imageController.js
    │   ├── videoController.js
    │   ├── audioController.js
    │   ├── textController.js
    │   └── safeRouteController.js
    ├── utils/               # Utilities
    │   └── geminiClient.js  # Gemini API wrapper
    ├── uploads/             # Temporary file storage
    └── package.json
```

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ and npm
- Google Gemini API key ([Get one here](https://makersuite.google.com/app/apikey))

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file:
```bash
cp .env.example .env
```

4. Add your Gemini API key to `.env`:
```
GEMINI_API_KEY=your_gemini_api_key_here
PORT=8080
NODE_ENV=development
```

5. Start the server:
```bash
npm start
# or for development with auto-reload:
npm run dev
```

The backend will run on `http://localhost:8080`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env.local` file:
```bash
cp .env.local.example .env.local
```

4. Update `.env.local` with your backend URL:
```
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080
```

5. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## 🌐 Deployment

### Frontend (Vercel)

1. Push your code to GitHub
2. Import your repository in [Vercel](https://vercel.com)
3. Set the root directory to `frontend`
4. Add environment variable:
   - `NEXT_PUBLIC_API_BASE_URL`: Your backend URL (e.g., `https://your-backend.onrender.com`)
5. Deploy!

Vercel will automatically detect Next.js and use the configuration in `vercel.json`.

### Backend (Render)

#### Option 1: Using render.yaml (Recommended)

1. Push your code to GitHub
2. In Render dashboard, select "New" → "Blueprint"
3. Connect your repository
4. Render will automatically detect `render.yaml` and configure the service
5. Add environment variables:
   - `GEMINI_API_KEY`: Your Gemini API key
   - `FRONTEND_URL`: Your Vercel frontend URL

#### Option 2: Manual Setup

1. Push your code to GitHub
2. In Render dashboard, select "New" → "Web Service"
3. Connect your repository
4. Configure:
   - **Root Directory**: `backend`
   - **Build Command**: `npm install`
   - **Start Command**: `node server.js`
   - **Environment**: Node
5. Add environment variables:
   - `GEMINI_API_KEY`: Your Gemini API key
   - `PORT`: `8080` (or leave default)
   - `NODE_ENV`: `production`
   - `FRONTEND_URL`: Your Vercel frontend URL

## 📡 API Endpoints

### POST `/api/analyze-image`
Analyze an image for safety threats.

**Request**: `multipart/form-data` with `image` field

**Response**:
```json
{
  "threat_level": "high",
  "detected_risks": ["Person approaching", "Low lighting"],
  "recommended_actions": ["Move to a public area immediately"],
  "confidence": 0.91,
  "extra_info": {}
}
```

### POST `/api/analyze-video`
Analyze a video for safety threats.

**Request**: `multipart/form-data` with `video` field

### POST `/api/analyze-audio`
Analyze audio for safety threats.

**Request**: `multipart/form-data` with `audio` field

### POST `/api/text-analysis`
Analyze text for safety threats.

**Request**: `application/json`
```json
{
  "text": "I'm walking alone at night in a dark alley..."
}
```

### POST `/api/safe-route`
Analyze a route for safety (optional endpoint).

**Request**: `application/json`
```json
{
  "origin": "123 Main St",
  "destination": "456 Oak Ave",
  "routeDescription": "Walking route through downtown"
}
```

## 🛠️ Technology Stack

### Frontend
- **Next.js 14** - React framework with App Router
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS framework
- **Axios** - HTTP client

### Backend
- **Node.js** - Runtime environment
- **Express** - Web framework
- **Multer** - File upload handling
- **Google Generative AI** - Gemini API integration
- **CORS** - Cross-origin resource sharing

## 📝 Environment Variables

### Backend (.env)
```
GEMINI_API_KEY=your_gemini_api_key_here
PORT=8080
NODE_ENV=production
FRONTEND_URL=https://your-frontend.vercel.app
```

### Frontend (.env.local)
```
NEXT_PUBLIC_API_BASE_URL=https://your-backend.onrender.com
```

## 🔒 Security Notes

- Never commit `.env` files to version control
- Keep your Gemini API key secure
- File uploads are automatically cleaned up after processing
- CORS is configured to only allow requests from your frontend domain

## 🐛 Troubleshooting

### Backend Issues

- **Port already in use**: Change `PORT` in `.env` or kill the process using port 8080
- **Gemini API errors**: Verify your API key is correct and has proper permissions
- **File upload fails**: Check file size limits (10MB for images/audio, 50MB for videos)

### Frontend Issues

- **API connection errors**: Verify `NEXT_PUBLIC_API_BASE_URL` matches your backend URL
- **Build errors**: Ensure all dependencies are installed with `npm install`
- **CORS errors**: Update `FRONTEND_URL` in backend `.env` to match your frontend domain

## 📄 License

MIT License - feel free to use this project for personal or commercial purposes.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📧 Support

For issues or questions, please open an issue on GitHub.

---

Built with ❤️ using AI to help keep people safe.

