# 🏦 Voice Banking System for Rural India

## 🌟 Overview

An AI-driven, voice-based banking system designed specifically for rural and semi-urban areas in India. This system enables users to perform complete banking operations using voice commands in their regional language, with support for offline/SMS fallback and IVR calling.

### ✨ Key Features

- 🗣️ **Multi-lingual Voice Banking** - Support for 9+ Indian languages (Hindi, Odia, Bengali, Tamil, Telugu, Kannada, Marathi, Gujarati, English)
- 🔐 **Voiceprint Authentication** - Biometric security using voice recognition
- 💰 **Complete Banking Operations** - Balance inquiry, money transfer, transaction history, mobile recharge
- 📱 **SMS Fallback** - Works offline with SMS commands
- 📞 **IVR Support** - Call-based banking for feature phones
- 🎯 **Accessibility First** - Designed for elderly and low-literacy users
- 🔒 **Bank-grade Security** - End-to-end encryption, PIN authentication, rate limiting
- 💳 **UPI Integration** - Real-time money transfers via UPI/IMPS

---

## 🎯 Target Users

- 👨‍🌾 Rural and semi-urban residents
- 👵 Elderly citizens with limited tech literacy
- 📵 Users with feature phones or low internet connectivity
- 🗣️ Regional language speakers
- ♿ Users requiring accessibility features

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Voice Banking System                    │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐ │
│  │   Frontend   │    │   Backend    │    │   Database   │ │
│  │   (Web/App)  │◄──►│  (Node.js)   │◄──►│  (MongoDB)   │ │
│  └──────────────┘    └──────────────┘    └──────────────┘ │
│         │                    │                              │
│         ▼                    ▼                              │
│  ┌──────────────┐    ┌──────────────┐                     │
│  │ Voice Input  │    │   Services   │                     │
│  │  Recording   │    │              │                     │
│  └──────────────┘    └──────────────┘                     │
│                             │                              │
│         ┌───────────────────┼───────────────────┐         │
│         ▼                   ▼                   ▼         │
│  ┌────────────┐      ┌────────────┐     ┌────────────┐  │
│  │  Whisper   │      │    GPT     │     │   OpenAI   │  │
│  │ Speech API │      │  NLP Model │     │    TTS     │  │
│  └────────────┘      └────────────┘     └────────────┘  │
│         │                   │                   │         │
│         └───────────────────┴───────────────────┘         │
│                             │                              │
│                             ▼                              │
│                    ┌──────────────────┐                   │
│                    │  Payment Gateway │                   │
│                    │  (UPI/Razorpay)  │                   │
│                    └──────────────────┘                   │
│                                                             │
│  Alternative Channels:                                     │
│  ┌────────────┐           ┌────────────┐                 │
│  │    SMS     │           │    IVR     │                 │
│  │  (Twilio)  │           │  (Twilio)  │                 │
│  └────────────┘           └────────────┘                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📋 Prerequisites

### Required Software
- Node.js (v18 or higher)
- MongoDB (v6 or higher)
- npm or yarn

### API Keys Required
1. **OpenAI** - For Whisper (speech-to-text), GPT (NLP), and TTS
2. **Twilio** - For SMS and IVR support (optional)
3. **Razorpay** - For UPI/payment integration (optional)

---

## 🚀 Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd AI_Based_Banking_for_RemotAreas
```

### 2. Install Backend Dependencies
```bash
cd backend
npm install
```

### 3. Install Frontend Dependencies (if using separate frontend)
```bash
cd ../frontend
npm install
```

### 4. Configure Environment Variables

Copy `.env.example` to `.env` in the backend folder:

```bash
cp .env.example .env
```

Edit `.env` and add your API keys:

```env
# Essential Configuration
NODE_ENV=development
PORT=5000
MONGODB_URI=mongodb://localhost:27017/voice_banking
JWT_SECRET=your_secure_jwt_secret

# OpenAI API (Required for voice features)
OPENAI_API_KEY=sk-your-openai-api-key-here

# Twilio (Optional - for SMS/IVR)
TWILIO_ACCOUNT_SID=your_twilio_sid
TWILIO_AUTH_TOKEN=your_twilio_token
TWILIO_PHONE_NUMBER=+1234567890

# Razorpay (Optional - for real payments)
RAZORPAY_KEY_ID=rzp_test_your_key
RAZORPAY_KEY_SECRET=your_secret

# Security
ENCRYPTION_KEY=your_32_character_encryption_key_here
SESSION_SECRET=your_session_secret
```

### 5. Start MongoDB

```bash
# On Windows
net start MongoDB

# On Linux/Mac
sudo systemctl start mongod
```

### 6. Run the Application

**Backend:**
```bash
cd backend
npm start
```

**Frontend (serve static files):**
```bash
cd frontend
# Open index.html in browser or use a local server
python -m http.server 8000
# or
npx serve .
```

---

## 📱 Usage

### Web Interface

1. Open `http://localhost:8000` in your browser
2. Select your preferred language
3. Login with demo credentials or register
4. Click the microphone icon and speak your command

### Voice Commands Examples

#### Hindi
- "Mera balance batao" → Check balance
- "Ramesh ko 500 rupees bhejo" → Transfer ₹500 to Ramesh
- "Pichli 5 transactions sunao" → Hear last 5 transactions
- "Mobile recharge karo" → Recharge mobile

#### Odia
- "Mora balance kaha" → Check balance
- "Ramesh ku 500 tanka pathao" → Transfer ₹500 to Ramesh

#### English
- "Tell me my balance" → Check balance
- "Send 500 rupees to Ramesh" → Transfer money

### SMS Commands

Send SMS to the system number (if Twilio configured):

```
BAL                    → Check balance
SEND 500 9876543210 1234  → Transfer ₹500 (PIN required)
TXN                    → Last transactions
RECH 100 9876543210 1234  → Recharge ₹100
HELP                   → Get help
```

### IVR (Phone Banking)

Call the system number and follow voice prompts:
- Press 1 for balance
- Press 2 to transfer money
- Press 3 for transaction history
- Press 4 for mobile recharge
- Press 0 for customer service

---

## 🔌 API Endpoints

### Authentication

#### Register User
```http
POST /api/auth/register
Content-Type: application/json

{
  "phone": "9876543210",
  "name": "राजेश कुमार",
  "pin": "1234",
  "language": "hi-IN"
}
```

#### Login
```http
POST /api/auth/login
Content-Type: application/json

{
  "phone": "9876543210",
  "pin": "1234"
}
```

### Voice Banking

#### Process Voice Command
```http
POST /api/voice/process
Authorization: Bearer <token>
Content-Type: multipart/form-data

audio: <audio file>
language: hi-IN
sessionId: <session-id>
```

### Banking Operations

#### Check Balance
```http
GET /api/banking/balance
Authorization: Bearer <token>
```

#### Transfer Money
```http
POST /api/banking/transfer
Authorization: Bearer <token>
Content-Type: application/json

{
  "recipientPhone": "9123456789",
  "amount": 500,
  "pin": "1234"
}
```

#### Get Transactions
```http
GET /api/banking/transactions?limit=10
Authorization: Bearer <token>
```

### SMS Banking

#### Process SMS Command
```http
POST /api/sms/process
Content-Type: application/json

{
  "phone": "9876543210",
  "message": "BAL"
}
```

---

## 🌍 Supported Languages

| Language | Code | Script | Status |
|----------|------|--------|--------|
| Hindi | hi-IN | देवनागरी | ✅ Full Support |
| Odia | or-IN | ଓଡ଼ିଆ | ✅ Full Support |
| Bengali | bn-IN | বাংলা | ✅ Full Support |
| Tamil | ta-IN | தமிழ் | ✅ Full Support |
| Telugu | te-IN | తెలుగు | ✅ Full Support |
| Kannada | kn-IN | ಕನ್ನಡ | ✅ Full Support |
| Marathi | mr-IN | मराठी | ✅ Full Support |
| Gujarati | gu-IN | ગુજરાતી | ✅ Full Support |
| English | en-IN | English | ✅ Full Support |

---

## 🔐 Security Features

1. **Multi-Factor Authentication**
   - PIN-based authentication
   - Optional voiceprint verification
   - Session management

2. **Data Security**
   - End-to-end encryption
   - AES-256-GCM encryption for sensitive data
   - Secure password hashing with bcrypt

3. **API Security**
   - Rate limiting (prevents abuse)
   - JWT token authentication
   - CSRF protection
   - Input sanitization
   - Helmet.js security headers

4. **Transaction Security**
   - PIN confirmation for all transactions
   - Daily transaction limits
   - Suspicious activity detection
   - Transaction logging

---

## 🧪 Testing

### Demo Accounts

```
Account 1:
Phone: 9876543210
PIN: 1234
Balance: ₹4,250
Language: Hindi

Account 2:
Phone: 9123456789
PIN: 5678
Balance: ₹8,500
Language: Odia
```

### Test Voice Commands

Use the built-in test suite:
```bash
cd backend
npm test
```

---

## 🐛 Troubleshooting

### MongoDB Connection Issues
```bash
# Check if MongoDB is running
mongod --version
# Restart MongoDB service
sudo systemctl restart mongod
```

### Audio Recording Not Working
- Ensure microphone permissions are granted
- Use HTTPS for production (required for getUserMedia)
- Check browser console for errors

### OpenAI API Errors
- Verify API key is correct
- Check API usage limits
- Ensure sufficient credits

### Twilio SMS/IVR Issues
- Verify account SID and auth token
- Check phone number format (+country code)
- Ensure webhook URLs are publicly accessible

---

## 📊 Performance Optimization

1. **Caching**
   - NLP results cached for 5 minutes
   - TTS audio cached for 10 minutes
   - Voice recognition results cached

2. **Database Indexing**
   - Phone number indexed for fast lookups
   - Transaction history optimized with compound indexes

3. **API Optimization**
   - Request batching for multiple operations
   - Compression enabled
   - Connection pooling

---

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Team & Support

For questions, issues, or support:
- 📧 Email: support@voicebanking.in
- 🐛 Issues: GitHub Issues
- 💬 Discussions: GitHub Discussions

---

## 🙏 Acknowledgments

- OpenAI for Whisper, GPT, and TTS APIs
- Twilio for SMS and IVR infrastructure
- Razorpay for payment gateway
- MongoDB team for database support
- Open source community

---

## 🗺️ Roadmap

### Phase 1 (Current) ✅
- [x] Multi-lingual voice recognition
- [x] Basic banking operations
- [x] SMS fallback
- [x] IVR support
- [x] Voiceprint authentication

### Phase 2 (Upcoming) 🔄
- [ ] WhatsApp integration
- [ ] Offline mode with local storage
- [ ] Advanced fraud detection
- [ ] Loan application via voice
- [ ] Government scheme integration

### Phase 3 (Future) 📅
- [ ] AI financial advisor
- [ ] Crop insurance integration
- [ ] Marketplace integration
- [ ] Video KYC
- [ ] Multi-bank support

---

## 📞 Emergency Support

For critical issues during business hours:
- 📱 Helpline: 1800-XXX-XXXX (Toll-free)
- 💬 SMS: Send "HELP" to XXXXX
- 📧 Emergency Email: emergency@voicebanking.in

---

**Made with ❤️ for Rural India** 🇮🇳

## December 2026 documentation notes

One docs-only improvement per PR during December 2026:

- [Voice recognition service — operations handbook](docs/dec-2026-notes/001-voice-recognition-service-operations-handbook.md) (2026-11-01)
- [Text-to-speech service — operations handbook](docs/dec-2026-notes/002-text-to-speech-service-operations-handbook.md) (2026-11-01)
- [Voiceprint authentication — operations handbook](docs/dec-2026-notes/003-voiceprint-authentication-operations-handbook.md) (2026-11-02)
- [NLP service — operations handbook](docs/dec-2026-notes/004-nlp-service-operations-handbook.md) (2026-11-02)
- [IVR service — operations handbook](docs/dec-2026-notes/005-ivr-service-operations-handbook.md) (2026-11-03)
- [Payment service — operations handbook](docs/dec-2026-notes/006-payment-service-operations-handbook.md) (2026-11-03)
- [SMS service — operations handbook](docs/dec-2026-notes/007-sms-service-operations-handbook.md) (2026-11-03)
- [Voice routes — operations handbook](docs/dec-2026-notes/008-voice-routes-operations-handbook.md) (2026-11-04)
- [IVR routes — operations handbook](docs/dec-2026-notes/009-ivr-routes-operations-handbook.md) (2026-11-04)
- [Banking routes — operations handbook](docs/dec-2026-notes/010-banking-routes-operations-handbook.md) (2026-11-05)
- [Auth routes — operations handbook](docs/dec-2026-notes/011-auth-routes-operations-handbook.md) (2026-11-05)
- [SMS routes — operations handbook](docs/dec-2026-notes/012-sms-routes-operations-handbook.md) (2026-11-06)
- [User model — operations handbook](docs/dec-2026-notes/013-user-model-operations-handbook.md) (2026-11-06)
- [Transaction model — operations handbook](docs/dec-2026-notes/014-transaction-model-operations-handbook.md) (2026-11-06)
- [Voice session model — operations handbook](docs/dec-2026-notes/015-voice-session-model-operations-handbook.md) (2026-11-07)
- [Security middleware — operations handbook](docs/dec-2026-notes/016-security-middleware-operations-handbook.md) (2026-11-07)
- [Database configuration — operations handbook](docs/dec-2026-notes/017-database-configuration-operations-handbook.md) (2026-11-08)
- [Backend server — operations handbook](docs/dec-2026-notes/018-backend-server-operations-handbook.md) (2026-11-08)
- [Frontend app — operations handbook](docs/dec-2026-notes/019-frontend-app-operations-handbook.md) (2026-11-09)
- [Setup guide — operations handbook](docs/dec-2026-notes/020-setup-guide-operations-handbook.md) (2026-11-09)
- [Voice recognition service — troubleshooting guide](docs/dec-2026-notes/021-voice-recognition-service-troubleshooting-guide.md) (2026-11-09)
- [Text-to-speech service — troubleshooting guide](docs/dec-2026-notes/022-text-to-speech-service-troubleshooting-guide.md) (2026-11-10)
- [Voiceprint authentication — troubleshooting guide](docs/dec-2026-notes/023-voiceprint-authentication-troubleshooting-guide.md) (2026-11-10)
- [NLP service — troubleshooting guide](docs/dec-2026-notes/024-nlp-service-troubleshooting-guide.md) (2026-11-11)
- [IVR service — troubleshooting guide](docs/dec-2026-notes/025-ivr-service-troubleshooting-guide.md) (2026-11-11)
- [Payment service — troubleshooting guide](docs/dec-2026-notes/026-payment-service-troubleshooting-guide.md) (2026-11-11)
- [SMS service — troubleshooting guide](docs/dec-2026-notes/027-sms-service-troubleshooting-guide.md) (2026-11-12)
- [Voice routes — troubleshooting guide](docs/dec-2026-notes/028-voice-routes-troubleshooting-guide.md) (2026-11-12)
- [IVR routes — troubleshooting guide](docs/dec-2026-notes/029-ivr-routes-troubleshooting-guide.md) (2026-11-13)
- [Banking routes — troubleshooting guide](docs/dec-2026-notes/030-banking-routes-troubleshooting-guide.md) (2026-11-13)
- [Auth routes — troubleshooting guide](docs/dec-2026-notes/031-auth-routes-troubleshooting-guide.md) (2026-11-14)
- [SMS routes — troubleshooting guide](docs/dec-2026-notes/032-sms-routes-troubleshooting-guide.md) (2026-11-14)
- [User model — troubleshooting guide](docs/dec-2026-notes/033-user-model-troubleshooting-guide.md) (2026-11-14)
- [Transaction model — troubleshooting guide](docs/dec-2026-notes/034-transaction-model-troubleshooting-guide.md) (2026-11-15)
- [Voice session model — troubleshooting guide](docs/dec-2026-notes/035-voice-session-model-troubleshooting-guide.md) (2026-11-15)
- [Security middleware — troubleshooting guide](docs/dec-2026-notes/036-security-middleware-troubleshooting-guide.md) (2026-11-16)
- [Database configuration — troubleshooting guide](docs/dec-2026-notes/037-database-configuration-troubleshooting-guide.md) (2026-11-16)
- [Backend server — troubleshooting guide](docs/dec-2026-notes/038-backend-server-troubleshooting-guide.md) (2026-11-17)
- [Frontend app — troubleshooting guide](docs/dec-2026-notes/039-frontend-app-troubleshooting-guide.md) (2026-11-17)
- [Setup guide — troubleshooting guide](docs/dec-2026-notes/040-setup-guide-troubleshooting-guide.md) (2026-11-17)
- [Voice recognition service — accessibility checklist](docs/dec-2026-notes/041-voice-recognition-service-accessibility-checklist.md) (2026-11-18)
- [Text-to-speech service — accessibility checklist](docs/dec-2026-notes/042-text-to-speech-service-accessibility-checklist.md) (2026-11-18)
- [Voiceprint authentication — accessibility checklist](docs/dec-2026-notes/043-voiceprint-authentication-accessibility-checklist.md) (2026-11-19)
- [NLP service — accessibility checklist](docs/dec-2026-notes/044-nlp-service-accessibility-checklist.md) (2026-11-19)
- [IVR service — accessibility checklist](docs/dec-2026-notes/045-ivr-service-accessibility-checklist.md) (2026-11-20)
- [Payment service — accessibility checklist](docs/dec-2026-notes/046-payment-service-accessibility-checklist.md) (2026-11-20)
- [SMS service — accessibility checklist](docs/dec-2026-notes/047-sms-service-accessibility-checklist.md) (2026-11-20)
- [Voice routes — accessibility checklist](docs/dec-2026-notes/048-voice-routes-accessibility-checklist.md) (2026-11-21)
- [IVR routes — accessibility checklist](docs/dec-2026-notes/049-ivr-routes-accessibility-checklist.md) (2026-11-21)
- [Banking routes — accessibility checklist](docs/dec-2026-notes/050-banking-routes-accessibility-checklist.md) (2026-11-22)
- [Auth routes — accessibility checklist](docs/dec-2026-notes/051-auth-routes-accessibility-checklist.md) (2026-11-22)
- [SMS routes — accessibility checklist](docs/dec-2026-notes/052-sms-routes-accessibility-checklist.md) (2026-11-23)
- [User model — accessibility checklist](docs/dec-2026-notes/053-user-model-accessibility-checklist.md) (2026-11-23)
- [Transaction model — accessibility checklist](docs/dec-2026-notes/054-transaction-model-accessibility-checklist.md) (2026-11-23)
- [Voice session model — accessibility checklist](docs/dec-2026-notes/055-voice-session-model-accessibility-checklist.md) (2026-11-24)
- [Security middleware — accessibility checklist](docs/dec-2026-notes/056-security-middleware-accessibility-checklist.md) (2026-11-24)
- [Database configuration — accessibility checklist](docs/dec-2026-notes/057-database-configuration-accessibility-checklist.md) (2026-11-25)
- [Backend server — accessibility checklist](docs/dec-2026-notes/058-backend-server-accessibility-checklist.md) (2026-11-25)
- [Frontend app — accessibility checklist](docs/dec-2026-notes/059-frontend-app-accessibility-checklist.md) (2026-11-25)
- [Setup guide — accessibility checklist](docs/dec-2026-notes/060-setup-guide-accessibility-checklist.md) (2026-11-26)
- [Voice recognition service — testing notes](docs/dec-2026-notes/061-voice-recognition-service-testing-notes.md) (2026-11-26)
- [Text-to-speech service — testing notes](docs/dec-2026-notes/062-text-to-speech-service-testing-notes.md) (2026-11-27)
- [Voiceprint authentication — testing notes](docs/dec-2026-notes/063-voiceprint-authentication-testing-notes.md) (2026-11-27)
- [NLP service — testing notes](docs/dec-2026-notes/064-nlp-service-testing-notes.md) (2026-11-28)
- [IVR service — testing notes](docs/dec-2026-notes/065-ivr-service-testing-notes.md) (2026-11-28)
- [Payment service — testing notes](docs/dec-2026-notes/066-payment-service-testing-notes.md) (2026-11-28)
- [SMS service — testing notes](docs/dec-2026-notes/067-sms-service-testing-notes.md) (2026-11-29)
- [Voice routes — testing notes](docs/dec-2026-notes/068-voice-routes-testing-notes.md) (2026-11-29)
- [IVR routes — testing notes](docs/dec-2026-notes/069-ivr-routes-testing-notes.md) (2026-11-30)
- [Banking routes — testing notes](docs/dec-2026-notes/070-banking-routes-testing-notes.md) (2026-11-30)
- [Auth routes — testing notes](docs/dec-2026-notes/071-auth-routes-testing-notes.md) (2026-12-01)
- [SMS routes — testing notes](docs/dec-2026-notes/072-sms-routes-testing-notes.md) (2026-12-01)
- [User model — testing notes](docs/dec-2026-notes/073-user-model-testing-notes.md) (2026-12-01)
- [Transaction model — testing notes](docs/dec-2026-notes/074-transaction-model-testing-notes.md) (2026-12-02)
- [Voice session model — testing notes](docs/dec-2026-notes/075-voice-session-model-testing-notes.md) (2026-12-02)
- [Security middleware — testing notes](docs/dec-2026-notes/076-security-middleware-testing-notes.md) (2026-12-03)
- [Database configuration — testing notes](docs/dec-2026-notes/077-database-configuration-testing-notes.md) (2026-12-03)
- [Backend server — testing notes](docs/dec-2026-notes/078-backend-server-testing-notes.md) (2026-12-04)
- [Frontend app — testing notes](docs/dec-2026-notes/079-frontend-app-testing-notes.md) (2026-12-04)
- [Setup guide — testing notes](docs/dec-2026-notes/080-setup-guide-testing-notes.md) (2026-12-04)
- [Voice recognition service — maintenance checklist](docs/dec-2026-notes/081-voice-recognition-service-maintenance-checklist.md) (2026-12-05)
- [Text-to-speech service — maintenance checklist](docs/dec-2026-notes/082-text-to-speech-service-maintenance-checklist.md) (2026-12-05)
- [Voiceprint authentication — maintenance checklist](docs/dec-2026-notes/083-voiceprint-authentication-maintenance-checklist.md) (2026-12-06)
- [NLP service — maintenance checklist](docs/dec-2026-notes/084-nlp-service-maintenance-checklist.md) (2026-12-06)
- [IVR service — maintenance checklist](docs/dec-2026-notes/085-ivr-service-maintenance-checklist.md) (2026-12-07)
- [Payment service — maintenance checklist](docs/dec-2026-notes/086-payment-service-maintenance-checklist.md) (2026-12-07)
- [SMS service — maintenance checklist](docs/dec-2026-notes/087-sms-service-maintenance-checklist.md) (2026-12-07)
- [Voice routes — maintenance checklist](docs/dec-2026-notes/088-voice-routes-maintenance-checklist.md) (2026-12-08)
- [IVR routes — maintenance checklist](docs/dec-2026-notes/089-ivr-routes-maintenance-checklist.md) (2026-12-08)
- [Banking routes — maintenance checklist](docs/dec-2026-notes/090-banking-routes-maintenance-checklist.md) (2026-12-09)
- [Auth routes — maintenance checklist](docs/dec-2026-notes/091-auth-routes-maintenance-checklist.md) (2026-12-09)
- [SMS routes — maintenance checklist](docs/dec-2026-notes/092-sms-routes-maintenance-checklist.md) (2026-12-09)
- [User model — maintenance checklist](docs/dec-2026-notes/093-user-model-maintenance-checklist.md) (2026-12-10)
- [Transaction model — maintenance checklist](docs/dec-2026-notes/094-transaction-model-maintenance-checklist.md) (2026-12-10)
- [Voice session model — maintenance checklist](docs/dec-2026-notes/095-voice-session-model-maintenance-checklist.md) (2026-12-11)
- [Security middleware — maintenance checklist](docs/dec-2026-notes/096-security-middleware-maintenance-checklist.md) (2026-12-11)
- [Database configuration — maintenance checklist](docs/dec-2026-notes/097-database-configuration-maintenance-checklist.md) (2026-12-12)
- [Backend server — maintenance checklist](docs/dec-2026-notes/098-backend-server-maintenance-checklist.md) (2026-12-12)
- [Frontend app — maintenance checklist](docs/dec-2026-notes/099-frontend-app-maintenance-checklist.md) (2026-12-12)
- [Setup guide — maintenance checklist](docs/dec-2026-notes/100-setup-guide-maintenance-checklist.md) (2026-12-13)
