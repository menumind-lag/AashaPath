# AashaPath Development TODO

## Phase 1: Core Architecture & Setup

- [x] Set up i18n (internationalization) with 22 Indian languages
- [x] Create theme configuration with accessible color palette
- [x] Set up AsyncStorage for local data persistence
- [x] Create context providers for language, user profile, and app state
- [x] Set up navigation structure (tab-based + modal flows)
- [x] Create reusable UI components (buttons, cards, inputs, modals)

## Phase 2: Screen 1 - Language Selection

- [x] Build language selection screen with 22 language options
- [x] Implement language persistence to AsyncStorage
- [x] Add voice-over support for language names
- [x] Implement double-click accessibility (read then action)
- [ ] Test with screen reader (TalkBack on Android)

## Phase 3: Screen 2 - Permissions & Privacy

- [x] Build permissions and privacy explanation screen
- [x] Add icons for data safety messaging
- [x] Implement "I Understand" button with navigation
- [x] Mark as "seen" in AsyncStorage to skip on future opens
- [ ] Add voice-over for all sections

## Phase 4: Screen 3 - Phone Number & OTP Verification

- [x] Build phone number input screen with +91 country code
- [ ] Implement phone number validation (10 digits, starts with 6-9)
- [ ] Integrate SMS gateway (e.g., Twilio or AWS SNS) for OTP
- [x] Build OTP verification screen with 6-digit input
- [ ] Implement OTP timer (30-second countdown, resend option)
- [x] Store phone number and verification status in AsyncStorage
- [ ] Add error handling and retry logic

## Phase 5: Screen 4 - Profile & Filter (State & Occupation)

- [x] Build state selection dropdown with 28 states + 8 union territories
- [x] Create occupation selection with 6 icon buttons + "Other" option
- [ ] Implement searchable state picker
- [x] Store state and occupation in AsyncStorage
- [ ] Add voice-over for all options
- [x] Implement double-click accessibility for occupation buttons

## Phase 6: Screen 5 - Personalized Entitlements (Scheme List)

- [x] Create scheme data model (name, benefit, eligibility, documents, etc.)
- [x] Build scheme list screen with filtering by state + occupation
- [x] Implement scheme card component (name, benefit, status badge)
- [x] Add pull-to-refresh for scheme data sync
- [ ] Implement "See All Schemes" link
- [ ] Add voice-over for scheme cards
- [x] Create navigation to Screen 5b (Scheme Details)

## Phase 7: Screen 5b - Scheme Details (Modal/Detail Screen)

- [x] Build scheme detail screen with tabs/sections:
  - [x] What is it? (description)
  - [x] Financial Benefit (amount, frequency, payment method)
  - [x] Who is Eligible? (occupation, income limits, state-specific rules)
  - [x] Documents Needed (checklist with icons)
  - [x] How to Apply? (step-by-step instructions)
  - [x] FAQ (expandable questions)
- [x] Add "Apply Now" button (opens government portal or Screen 7)
- [x] Add "Ask AI Helper" button (navigates to Screen 6 with pre-filled question)
- [ ] Add "Save for Later" button (adds to favorites)
- [ ] Implement voice-over for all content
- [x] Add large, readable fonts and high contrast

## Phase 8: Screen 6 - AI Helper (Offline Chatbot)

- [ ] Integrate offline LLM (TensorFlow Lite or MediaPipe):
  - [ ] Download and bundle Gemma-2B or Llama-3.2-1B quantized model
  - [ ] Implement model inference on device
  - [ ] Create prompt template for scheme-related queries
- [x] Build chat interface with message history
- [x] Implement text input with send button
- [ ] Integrate Speech-to-Text (STT) for voice input:
  - [ ] Use native device STT engine
  - [ ] Support 22 Indian languages
  - [ ] Add microphone button with visual feedback
- [x] Integrate Text-to-Speech (TTS) for voice output:
  - [x] Use native device TTS engine
  - [x] Support 22 Indian languages
  - [x] Add speaker button to play AI responses aloud
- [x] Implement message caching for common queries
- [x] Add fallback responses for low-confidence queries
- [ ] Implement double-click accessibility (read then action)
- [ ] Test with Hindi voice queries (offline)

## Phase 9: Screen 7 - Application Tracker

- [x] Build application tracker screen with timeline view
- [x] Create application entry component (scheme name, date, status, follow-up date)
- [x] Implement "Add New Application" modal:
  - [x] Scheme dropdown
  - [ ] Application date picker
  - [x] Follow-up reminder (30 days default)
  - [x] Notes text field
  - [x] Save button
- [x] Store applications in AsyncStorage
- [ ] Implement local notifications for 30-day follow-up reminders
- [ ] Add swipe-to-delete with confirmation
- [x] Implement color-coded status badges (Pending, Approved, Rejected, Completed)
- [ ] Add voice-over for application details

## Phase 10: Offline Data Sync & SQLite

- [ ] Set up SQLite database for scheme data
- [ ] Create backend API to fetch state-wise scheme availability
- [ ] Implement daily sync of scheme data from backend to local SQLite
- [ ] Handle sync errors and offline fallback
- [ ] Add sync status indicator in UI
- [ ] Implement data versioning for incremental updates

## Phase 11: Accessibility & Internationalization Polish

- [ ] Audit all screens for WCAG AAA compliance:
  - [ ] Minimum contrast ratio 7:1 for body text
  - [ ] Minimum touch target size 48dp × 48dp
  - [ ] Line height at least 1.5× font size
- [ ] Test with screen readers (TalkBack on Android, VoiceOver on iOS)
- [ ] Implement double-click accessibility across all interactive elements
- [ ] Test all 22 languages with native speakers
- [ ] Add RTL support for Urdu and other RTL languages
- [ ] Verify TTS/STT works for all 22 languages

## Phase 12: SDG Impact Tracking & Metadata

- [ ] Tag each scheme with SDG IDs (1, 2, 3, 4, 8, 10, 11, 16, 17)
- [ ] Create analytics metadata for application tracking
- [ ] Implement anonymous usage statistics (no PII)
- [ ] Add SDG impact badge to Application Tracker (optional UI)
- [ ] Prepare backend analytics dashboard (future)

## Phase 13: Testing & QA

- [ ] Test end-to-end flow: Language → Onboarding → Profile → Schemes → AI → Tracker
- [ ] Test with Hindi-speaking construction worker scenario (milestone)
- [ ] Test offline functionality (disable internet, verify all screens work)
- [ ] Test with low-end Android devices (2GB RAM, Android 10+)
- [ ] Test with slow network (3G, 2G fallback)
- [ ] Test all 22 languages for UI text and voice
- [ ] Test accessibility features (screen readers, high contrast, large text)
- [ ] Test SMS OTP delivery and retry logic
- [ ] Test local notifications for reminders
- [ ] Test SQLite sync and data persistence

## Phase 14: UI Polish & Branding

- [ ] Generate custom app logo and icons
- [ ] Update app.config.ts with branding (app name, logo URL)
- [ ] Create splash screen with app branding
- [ ] Add haptic feedback for button presses
- [ ] Implement smooth transitions between screens
- [ ] Add loading indicators for async operations
- [ ] Polish error messages and validation feedback

## Phase 15: Documentation & Delivery

- [ ] Create README.md with setup instructions
- [ ] Document API integration (SMS gateway, backend sync)
- [ ] Create user guide for daily wage workers
- [ ] Prepare deployment checklist
- [ ] Create checkpoint for production release

## Known Issues & Blockers

(None yet - to be updated as development progresses)

## Notes

- **Offline-First Priority:** All critical features must work without internet after initial sync
- **Accessibility First:** Every feature must be accessible to low-literacy users with screen readers
- **Language Persistence:** Selected language must persist across all screens and app restarts
- **Voice-First Design:** TTS/STT must work for all 22 languages
- **Local AI:** Offline LLM must run on device without cloud calls
- **Zero-Cost Services:** Use OSM (MapLibre) instead of Google Maps, native TTS/STT instead of cloud APIs
