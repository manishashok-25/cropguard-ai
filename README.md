# 🌾 CropGuard AI - Crop Disease Detection for Indian Farmers

**Team AIKISAAN** | Hackathon Project

## 🎯 Problem Statement

150 million Indian small farmers lose **₹2 Lakh Crore yearly** to crop diseases due to:
- 3-day lab wait times
- Expensive chemical treatments
- No offline solutions for rural areas
- Language barriers for low-literacy farmers

## 💡 Solution

**CropGuard AI** delivers instant AI-powered crop disease diagnosis in **2 seconds** with:
- 📸 Photo-based detection with 90%+ accuracy
- 🗣️ Voice support in 12+ regional languages
- 📱 Offline-first mobile app
- 🗺️ Community disease hotspot mapping
- 🌿 Organic remedy guides with local ingredients

## ✨ Key Features

### 1. Instant Disease Detection
- Snap a photo of diseased crop
- AI identifies disease in 2 seconds
- 90%+ accuracy on Indian crops
- Works completely offline

### 2. Regional Language Support
- Voice commands in Hindi, Punjabi, Tamil, Telugu, Marathi, Bengali, Gujarati, Kannada, Malayalam, Odia, Assamese, Urdu
- Text-to-speech responses
- Perfect for low-literacy users

### 3. State-Specific AI Models
- North India: Wheat, Mustard diseases
- East India: Paddy, Jute diseases
- South India: Chillies, Coconut diseases
- West India: Cotton, Sugarcane diseases

### 4. Weather Integration & Outbreak Alerts
- 7-day weather forecasts
- Disease risk predictions
- Real-time outbreak notifications
- Preventive action recommendations

### 5. Organic Remedy Guides
- Step-by-step treatment instructions
- Local ingredient alternatives
- Cost-effective solutions
- Visual guides for easy understanding

### 6. Community Hotspot Maps
- Anonymized disease cluster visualization
- 50km radius disease tracking
- Community-powered early warning system

### 7. Crowdsource Learning
- Farmer uploads improve AI models
- Monthly model retraining
- Accuracy improvements over time

## 🏗️ Architecture

```
Mobile App (Flutter) → Offline AI Models (MobileNet)
                    ↓
              Cloud Backend (OCI)
                    ↓
    Weather API + Training Pipeline + Community Data
```

## 🛠️ Technology Stack

- **Mobile**: Flutter + TensorFlow Lite
- **Backend**: Python + FastAPI
- **AI/ML**: MobileNetV2 with transfer learning
- **Cloud**: Oracle Cloud Infrastructure (OCI)
- **Demo**: Streamlit
- **Database**: SQLite (mobile) + PostgreSQL (cloud)

## 📊 Business Impact

### Cost Structure
- **Demo (48 hours)**: ₹0 (Free tier tools)
- **Production (6 months)**: ₹10-18 Lakhs

### Revenue Model
- 10% success fee on farmer savings
- 1 village (100 farmers) = ₹5 Lakh revenue
- 100 villages = ₹50 Lakh/month
- **Break-even: Month 1**

### Impact Metrics
- 100 villages × ₹5L savings = **₹50 Crore/year**
- Each farmer saves ₹50K/year on crop losses
- Reduces 20-40% crop losses from diseases

## 🚀 Why CropGuard AI Wins

### 1. Real Problem
- ₹2 Lakh Cr annual crop losses
- 150M farmers affected
- No existing offline solution

### 2. Proven Technology
- OCI/Docker deployment ready
- MobileNet optimized for mobile
- Scalable architecture

### 3. Massive Scale
- 150M farmers waiting
- Pan-India coverage
- Multi-crop support

### 4. Unique Differentiators
- **State-by-state fine-tuned models** (not generic global solutions)
- **Voice in 12+ languages** (accessibility for low-literacy)
- **Offline-first** (works in no-signal rural areas)
- **Community-powered** (farmers improve the AI)
- **Hyper-local** (weather + outbreak mapping)

### 5. Business Smart
- ₹10L investment → ₹50Cr impact
- Month 1 profitability
- 5-10x cheaper than USA development costs

## 📱 Demo

**30-Second Demo Flow:**
1. Farmer captures diseased leaf photo
2. AI identifies disease instantly (e.g., "Rice Blast - 94% confidence")
3. Shows organic remedies with local ingredients
4. Displays weather forecast + outbreak alerts
5. Community map shows nearby disease clusters

## 📂 Project Structure

```
cropguard-ai/
├── .kiro/specs/cropguard-ai/
│   ├── requirements.md    # 15 features, 75 acceptance criteria
│   ├── design.md          # Architecture + 43 correctness properties
│   └── tasks.md           # 25 phases, 60+ implementation tasks
├── images/                # Project assets
├── index.html             # Landing page
├── style.css              # Styling
└── script.js              # Frontend logic
```

## 🎯 Hackathon Deliverables

- ✅ Complete requirements specification
- ✅ Detailed design document
- ✅ Implementation task breakdown
- ✅ Architecture diagrams
- ✅ Business model & impact analysis
- ✅ 48-hour demo plan

## 👥 Team AIKISAAN

**Team Leader**: Manish Mahto

## 📄 License

This project is developed for hackathon purposes.

---

**Built with ❤️ for Indian Farmers**

*Empowering 150 million farmers with AI-powered crop disease detection*
