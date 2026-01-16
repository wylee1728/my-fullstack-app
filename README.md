# My Fullstack App

A modern fullstack application template featuring a FastAPI backend with OpenAI ChatGPT integration and a React + Vite frontend with Tailwind CSS and shadcn/ui components.

## Project Structure

```
my-fullstack-app/
├── backend/                 # Python FastAPI backend
│   ├── main.py             # FastAPI application with endpoints
│   ├── requirements.txt    # Python dependencies
│   ├── .env.example        # Environment variables template
│   ├── .gitignore          # Backend gitignore
│   └── tests/              # Test directory
│       └── __init__.py
└── frontend/               # React + Vite frontend
    ├── src/
    │   ├── App.jsx         # Main application component
    │   ├── main.jsx        # React entry point
    │   ├── index.css       # Global styles with Tailwind
    │   ├── components/
    │   │   └── ui/         # shadcn/ui components
    │   │       ├── button.jsx
    │   │       ├── card.jsx
    │   │       ├── input.jsx
    │   │       └── textarea.jsx
    │   └── lib/
    │       └── utils.js    # Utility functions
    ├── package.json        # Node dependencies
    ├── vite.config.js      # Vite configuration
    ├── tailwind.config.js  # Tailwind CSS configuration
    ├── postcss.config.js   # PostCSS configuration
    ├── eslint.config.js    # ESLint configuration
    ├── index.html          # HTML entry point
    └── .gitignore          # Frontend gitignore
```

## Features

### Backend (FastAPI)
- **FastAPI Framework**: Modern, fast Python web framework with async support
- **OpenAI Integration**: Built-in ChatGPT API integration for AI-powered features
- **CORS Middleware**: Pre-configured for frontend communication
- **Environment Configuration**: Secure API key management with python-dotenv
- **Request Validation**: Pydantic models for robust data validation
- **Comprehensive Error Handling**: User-friendly error messages
- **Auto-generated Documentation**: Swagger UI at `/docs`

#### API Endpoints
- `GET /` - Health check endpoint
- `GET /test` - Test backend connectivity
- `POST /chat` - OpenAI ChatGPT integration
  - Request: `{"message": "your message", "model": "gpt-4-turbo-preview"}`
  - Response: AI response with token usage statistics

### Frontend (React + Vite)
- **React 19**: Latest React with hooks and modern patterns
- **Vite 7**: Lightning-fast development server with HMR
- **Tailwind CSS 3**: Utility-first CSS framework
- **shadcn/ui Components**: Beautiful, accessible UI primitives
- **Framer Motion**: Smooth animations and micro-interactions
- **Lucide Icons**: Modern icon library
- **Axios**: Promise-based HTTP client
- **Responsive Design**: Mobile-first approach

## Getting Started

### Prerequisites
- Python 3.8 or higher
- Node.js 18 or higher
- npm or yarn package manager
- OpenAI API key (get one at https://platform.openai.com/)

### Backend Setup

1. **Navigate to the backend directory:**
   ```bash
   cd backend
   ```

2. **Create and activate a virtual environment:**

   **Windows:**
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```

   **macOS/Linux:**
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Create environment file:**
   ```bash
   cp .env.example .env
   ```

5. **Add your OpenAI API key to `.env`:**
   ```
   OPENAI_API_KEY=your_actual_api_key_here
   ```

6. **Run the backend server:**
   ```bash
   python -m uvicorn main:app --reload
   ```

   The backend will be available at `http://localhost:8000`
   API documentation will be at `http://localhost:8000/docs`

### Frontend Setup

1. **Open a new terminal and navigate to the frontend directory:**
   ```bash
   cd frontend
   ```

2. **Install Node dependencies:**
   ```bash
   npm install
   ```

3. **Start the development server:**
   ```bash
   npm run dev
   ```

   The frontend will be available at `http://localhost:5173`

## Usage

1. Make sure both backend and frontend servers are running
2. Open your browser to `http://localhost:5173`
3. Click "Ping /test Endpoint" to verify backend connectivity
4. Enter a message in the chat box and click "Send Message" to test the OpenAI integration

## Available Scripts

### Backend
- `python -m uvicorn main:app --reload` - Start development server with hot reload
- `python -m uvicorn main:app` - Start production server
- `python -m pytest` - Run tests

### Frontend
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint

## Environment Variables

### Backend (.env)
```env
OPENAI_API_KEY=your_openai_api_key_here
COHERE_API_KEY=your_cohere_api_key_here  # Optional
ANTHROPIC_API_KEY=your_anthropic_api_key_here  # Optional
```

## Customization

### Adding New API Endpoints
Edit `backend/main.py` to add new FastAPI endpoints:

```python
@app.get("/your-endpoint")
async def your_endpoint():
    return {"message": "Hello from your endpoint"}
```

### Adding New React Components
Create new components in `frontend/src/components/`:

```jsx
export function YourComponent() {
  return <div>Your component content</div>
}
```

### Styling with Tailwind
Use Tailwind utility classes directly in your JSX:

```jsx
<div className="flex items-center justify-center p-4 bg-blue-500 text-white">
  Styled with Tailwind
</div>
```

### Adding shadcn/ui Components
The template includes Button, Card, Input, and Textarea. To add more shadcn/ui components, visit [ui.shadcn.com](https://ui.shadcn.com/) and copy the component code into `frontend/src/components/ui/`.

## Deployment

### Backend
- Deploy to services like Heroku, Railway, or DigitalOcean
- Set environment variables in your hosting platform
- Use `uvicorn main:app --host 0.0.0.0 --port $PORT`

### Frontend
- Build the frontend: `npm run build`
- Deploy the `dist` folder to Vercel, Netlify, or any static hosting
- Update the `API_URL` in `App.jsx` to your backend URL

## Technology Stack

### Backend
- **FastAPI** (0.115.6) - Web framework
- **Uvicorn** (0.34.0) - ASGI server
- **OpenAI** (1.58.1) - OpenAI API client
- **Pydantic** (2.10.5) - Data validation
- **python-dotenv** (1.0.1) - Environment management

### Frontend
- **React** (19.2.0) - UI library
- **Vite** (7.2.4) - Build tool
- **Tailwind CSS** (3.4.17) - CSS framework
- **Axios** (1.13.2) - HTTP client
- **Framer Motion** (11.11.17) - Animation library
- **Lucide React** (0.469.0) - Icons
- **class-variance-authority** (0.7.0) - Component variants
- **clsx** (2.1.1) + **tailwind-merge** (2.5.5) - Class utilities

## Troubleshooting

### Backend Issues
- **CORS errors**: Make sure `allow_origins` in `main.py` matches your frontend URL
- **API key errors**: Verify your OpenAI API key is set correctly in `.env`
- **Port conflicts**: Change the port in the uvicorn command if 8000 is in use

### Frontend Issues
- **Module not found**: Run `npm install` again
- **API connection errors**: Ensure backend is running on `http://localhost:8000`
- **Build errors**: Clear node_modules and reinstall: `rm -rf node_modules && npm install`

## Contributing

Feel free to submit issues and enhancement requests!

## License

This project is open source and available under the MIT License.
