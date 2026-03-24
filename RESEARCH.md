# AashaPath Research Findings

## 1. Government Schemes Data

### Key Schemes for Daily Wage Workers

**PM-KISAN (Pradhan Mantri Kisan Samman Nidhi)**
- **Benefit:** ₹6,000 per year (₹2,000 every 4 months)
- **Eligibility:** Agricultural laborers, farmers
- **Documents:** Bank account, land records (if applicable)
- **Application:** Through government portals or common service centers

**Ayushman Bharat (PM-JAY)**
- **Benefit:** ₹5 lakhs health coverage per family per year
- **Eligibility:** Construction workers, agricultural laborers, domestic workers
- **Documents:** Aadhaar, family details, occupation proof
- **Application:** Through UMANG app or government hospitals

**Building and Other Construction Workers (BOCW) Welfare Schemes**
- **Benefit:** Housing, health insurance, maternity benefits, disability coverage
- **Eligibility:** Registered construction workers
- **Documents:** BOCW registration, Aadhaar, bank account
- **Application:** State-specific BOCW boards

**Pradhan Mantri Jeevan Jyoti Bima Yojana (PMJJBY)**
- **Benefit:** ₹2 lakhs life insurance for ₹330/year
- **Eligibility:** All workers aged 18-50
- **Documents:** Bank account, Aadhaar
- **Application:** Through banks

**Pradhan Mantri Suraksha Bima Yojana (PMSBY)**
- **Benefit:** ₹2 lakhs accidental death/disability for ₹12/year
- **Eligibility:** All workers aged 18-70
- **Documents:** Bank account, Aadhaar
- **Application:** Through banks

**PM SVANidhi (Street Vendors Scheme)**
- **Benefit:** ₹10,000 working capital loan at 0% interest
- **Eligibility:** Street vendors, small traders
- **Documents:** ID proof, address proof, occupation proof
- **Application:** Through government portals

### Data Source

**MyScheme Portal:** https://www.myscheme.gov.in/
- National platform for scheme discovery
- Provides scheme eligibility checker
- Guides on application process
- **API Availability:** Limited public API; requires scraping or backend integration with government APIs

**Government APIs:**
- **API Setu:** Government of India's unified API gateway (api.setu.gov.in)
- Provides access to various government services
- Requires registration and approval for API access
- Can be used for real-time scheme data and eligibility verification

**Backend Strategy:**
- Scrape MyScheme portal for initial scheme data
- Store in SQLite database with state-wise filtering
- Implement daily sync to update scheme availability
- Use API Setu for real-time eligibility checks (optional, for future)

---

## 2. Offline AI Models for Mobile

### Recommended Model: Gemma-2 2B (Quantized)

**Why Gemma-2 2B?**
- **Size:** ~2GB (fits on most Android devices with 4GB+ RAM)
- **Performance:** State-of-the-art reasoning for 2B class
- **Quantization:** Available in int4 format (further reduces size to ~500MB)
- **Support:** Full support via MediaPipe LLM Inference API
- **Languages:** Can be fine-tuned for Hindi and other Indian languages

**Alternative: Gemma-3n E2B**
- **Size:** ~1.5GB (even smaller, selective parameter activation)
- **Performance:** Comparable to Gemma-2 2B
- **Multimodal:** Supports text, image, and audio input
- **Availability:** Available in `.litertlm` format (ready to use)

### Integration Approach

**MediaPipe LLM Inference API**
- **Platform Support:** Android, iOS, Web
- **Format:** `.task` or `.litertlm` bundles (pre-converted models)
- **Setup:** No additional conversion needed for pre-converted models
- **Offline:** 100% on-device inference, no cloud calls
- **React Native:** Use Expo's native modules or create a bridge to MediaPipe Android SDK

**Model Preparation:**
1. Download Gemma-2 2B quantized model from HuggingFace (LiteRT Community)
2. Bundle with tokenizer using MediaPipe Python package
3. Store in app assets (downloaded on first app open)
4. Load via MediaPipe LLM Inference API

**Fine-Tuning for Indian Languages:**
- Use LoRA (Low-Rank Adaptation) for efficient fine-tuning
- Train on scheme-related FAQs in Hindi and other languages
- Prepare LoRA weights separately, load at inference time
- Reduces storage and computation overhead

### Implementation in React Native

**Option 1: Expo Native Module (Recommended)**
- Create a native module wrapping MediaPipe LLM Inference API
- Expose methods: `initModel()`, `generateResponse(query)`
- Handle model loading, tokenization, and inference on native side
- Call from React Native using `NativeModules`

**Option 2: TensorFlow Lite (Alternative)**
- Use `react-native-tensorflow-lite` or similar
- More manual setup but broader compatibility
- Requires custom tokenizer implementation

**Option 3: ONNX Runtime (Future)**
- Convert Gemma-2 to ONNX format
- Use ONNX Runtime for React Native
- Good for cross-platform consistency

### Prompt Template for Scheme Queries

```
You are a helpful AI assistant for Indian government welfare schemes.
User's profile: {state}, {occupation}
Available schemes: {scheme_list}

User query: {query}

Provide a helpful response in {language} about government schemes.
Keep response concise (max 100 words) and actionable.
If unsure, suggest checking the official government website.
```

### Pre-trained Knowledge Base

- Scheme eligibility criteria
- Document requirements
- Application process steps
- Common FAQs (e.g., "I don't have a Ration Card, what schemes can I apply for?")
- State-specific variations
- Contact information for government offices

---

## 3. Offline Maps: MapLibre Native

### Why MapLibre?

- **Cost:** Completely free, no API keys or billing
- **Data:** Uses OpenStreetMap (open-source, community-maintained)
- **Offline:** Full offline support with MBTiles format
- **React Native:** Mature library with Expo support
- **Performance:** Native rendering, smooth interactions

### Integration Approach

**MapLibre React Native Library**
- **Package:** `@maplibre/maplibre-react-native`
- **Platforms:** Android, iOS, Web
- **Offline Manager:** Built-in `OfflineManager` for downloading and managing offline packs

**Offline Tiles Storage**
- **Format:** MBTiles (SQLite-based tile format)
- **Size:** ~100MB for state-level coverage (reasonable for mobile)
- **Update:** Can be updated via backend sync

**Use Cases in AashaPath**
- Show government office locations (no API calls needed)
- Display state boundaries for visual context
- Future: Show scheme availability by region

**Implementation Steps:**
1. Download MBTiles for India (or specific states) from OpenMapTiles
2. Bundle with app or download on first use
3. Use MapLibre OfflineManager to load tiles
4. Display markers for government offices (hardcoded or from local database)

### Estimated Storage

- **India full map:** ~500MB (high detail)
- **State-level map:** ~50-100MB per state
- **City-level map:** ~10-20MB per city
- **Recommendation:** Download state-level maps on demand, cache locally

---

## 4. Text-to-Speech (TTS) & Speech-to-Text (STT)

### Native Device Engines

**Android TTS/STT:**
- **TTS:** `TextToSpeech` API (built-in, supports 22+ languages)
- **STT:** `SpeechRecognizer` API (built-in, supports 22+ languages)
- **Languages:** Hindi, Marathi, Tamil, Telugu, Kannada, Malayalam, Bengali, Gujarati, Punjabi, Odia, Urdu, and others
- **Cost:** Free, no API calls

**iOS TTS/STT:**
- **TTS:** `AVSpeechSynthesizer` (built-in, supports 22+ languages)
- **STT:** `SFSpeechRecognizer` (requires iOS 10+, supports 22+ languages)
- **Cost:** Free, no API calls

### React Native Integration

**Expo Modules:**
- `expo-speech` for TTS (cross-platform)
- `expo-av` for audio recording (can be used for STT)
- Alternative: Use native modules for direct access to platform APIs

**Implementation:**
- Use `expo-speech` for TTS (simple, cross-platform)
- Implement native module for STT (more control, better offline support)
- Cache audio files for common responses (e.g., scheme descriptions)

### 22 Indian Languages Support

| Language | Code | Script | TTS Support | STT Support |
|----------|------|--------|-------------|-------------|
| Hindi | hi | Devanagari | ✓ | ✓ |
| Marathi | mr | Devanagari | ✓ | ✓ |
| Tamil | ta | Tamil | ✓ | ✓ |
| Telugu | te | Telugu | ✓ | ✓ |
| Kannada | kn | Kannada | ✓ | ✓ |
| Malayalam | ml | Malayalam | ✓ | ✓ |
| Bengali | bn | Bengali | ✓ | ✓ |
| Gujarati | gu | Gujarati | ✓ | ✓ |
| Punjabi | pa | Gurmukhi | ✓ | ✓ |
| Odia | or | Odia | ✓ | ✓ |
| Urdu | ur | Perso-Arabic | ✓ | ✓ |
| Assamese | as | Bengali | ✓ | ✓ |
| Maithili | mai | Devanagari | ✓ | ✓ |
| Konkani | kok | Devanagari | ✓ | ✓ |
| Manipuri | mni | Meitei | ✓ | ✓ |
| Nepali | ne | Devanagari | ✓ | ✓ |
| Santali | sat | Ol Chiki | ✓ | ✓ |
| Sindhi | sd | Perso-Arabic | ✓ | ✓ |
| English | en | Latin | ✓ | ✓ |
| Dogri | doi | Devanagari | ✓ | ✓ |
| Bodo | brx | Devanagari | ✓ | ✓ |
| Kashmiri | ks | Perso-Arabic | ✓ | ✓ |

---

## 5. SQLite for Local Scheme Database

### Schema Design

**schemes table:**
```sql
CREATE TABLE schemes (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  description TEXT,
  financial_benefit TEXT,
  eligibility TEXT,
  documents TEXT (JSON),
  state TEXT,
  occupations TEXT (JSON),
  how_to_apply TEXT,
  faq TEXT (JSON),
  sdg_tags TEXT (JSON),
  last_updated TIMESTAMP
);
```

**applications table:**
```sql
CREATE TABLE applications (
  id TEXT PRIMARY KEY,
  phone TEXT,
  scheme_id TEXT,
  scheme_name TEXT,
  applied_date DATE,
  follow_up_date DATE,
  status TEXT,
  notes TEXT,
  created_at TIMESTAMP
);
```

**chat_history table:**
```sql
CREATE TABLE chat_history (
  id TEXT PRIMARY KEY,
  phone TEXT,
  role TEXT,
  message TEXT,
  timestamp TIMESTAMP
);
```

### Sync Strategy

- **Initial Sync:** Download all schemes on first app open (or when user selects state)
- **Daily Sync:** Check for updates every 24 hours (if online)
- **Incremental Updates:** Only sync changed schemes (version-based)
- **Fallback:** If sync fails, use cached data

### React Native SQLite Library

- **Package:** `expo-sqlite` (built-in, no additional setup)
- **Alternative:** `react-native-sqlite-storage` (more features)
- **Usage:** Simple queries for filtering schemes by state/occupation

---

## 6. SMS Gateway for OTP Verification

### Recommended Services

**Twilio**
- **Cost:** ₹0.50-1.00 per SMS (India)
- **Setup:** Simple REST API
- **Reliability:** 99.9% uptime
- **Verification:** Built-in OTP service

**AWS SNS (Simple Notification Service)**
- **Cost:** ₹0.50-1.50 per SMS (India)
- **Setup:** AWS SDK integration
- **Reliability:** High
- **Scalability:** Excellent for large deployments

**Exotel (India-based)**
- **Cost:** ₹0.30-0.50 per SMS
- **Setup:** REST API
- **Local Support:** India-specific service
- **Recommendation:** Best for India-focused apps

### Implementation

- Store phone number + OTP in AsyncStorage (temporary)
- Send OTP via SMS gateway
- Verify OTP on backend (if available) or locally
- Store verification status for future logins

---

## 7. API Setu Integration (Future)

### What is API Setu?

- **Purpose:** Government of India's unified API gateway
- **URL:** https://api.setu.gov.in/
- **Services:** Access to various government APIs
- **Eligibility:** Requires registration and approval

### Potential Use Cases

- Real-time scheme eligibility verification
- Direct application submission to government portals
- Aadhaar-based verification (with user consent)
- Income verification for means-tested schemes

### Implementation (Future Phase)

- Register with API Setu
- Integrate eligibility check API
- Add backend endpoint for verification
- Implement secure data handling (PII protection)

---

## 8. Development Roadmap

### Phase 1: Core Architecture (Week 1)
- Set up i18n with 22 languages
- Create AsyncStorage layer
- Build navigation structure

### Phase 2: UI Screens (Week 2)
- Implement all 7 screens
- Add accessibility features
- Test with screen readers

### Phase 3: Offline AI (Week 3)
- Download and bundle Gemma-2 2B model
- Create native module for MediaPipe LLM Inference
- Implement prompt template and response generation

### Phase 4: Data & Sync (Week 4)
- Set up SQLite database
- Implement scheme scraping/sync
- Add pull-to-refresh functionality

### Phase 5: TTS/STT & Accessibility (Week 5)
- Integrate native TTS/STT
- Implement double-click accessibility
- Test with all 22 languages

### Phase 6: Testing & Polish (Week 6)
- End-to-end testing
- Performance optimization
- Accessibility audit (WCAG AAA)

### Phase 7: Deployment (Week 7)
- Generate APK for Android
- Test on low-end devices
- Prepare for production release

---

## 9. Key Decisions Made

1. **Offline-First:** All critical features work without internet after initial sync
2. **Zero-Cost Services:** Use native APIs (TTS/STT), open-source maps (MapLibre), and free models (Gemma-2 2B)
3. **Local AI:** Run Gemma-2 2B on device, no cloud API calls
4. **Accessibility:** WCAG AAA compliance, screen reader support, double-click for action
5. **Language Support:** 22 Indian languages via native device engines
6. **Data Privacy:** All data stored locally, no cloud sync by default
7. **Government Integration:** Use MyScheme portal for scheme data, API Setu for future enhancements

---

## 10. References

- **MediaPipe LLM Inference:** https://ai.google.dev/edge/mediapipe/solutions/genai/llm_inference
- **MapLibre React Native:** https://maplibre.org/maplibre-react-native/
- **MyScheme Portal:** https://www.myscheme.gov.in/
- **Gemma Models:** https://huggingface.co/google/gemma-2b
- **IndicTrans2:** https://github.com/ai4bharat/IndicTrans2
- **Expo SQLite:** https://docs.expo.dev/versions/latest/sdk/sqlite/
- **Expo Speech:** https://docs.expo.dev/versions/latest/sdk/speech/
