# Robot Bi — Project Brief & Product Requirements Document (PRD)

## 1. Product Vision
**Robot Bi** is an intelligent, spherical companion robot designed for children aged 5–12. It serves as an AI tutor, a playmate, and a home security device. A key differentiator is its commitment to privacy: the robot operates **100% offline** within a local area network (LAN), ensuring no child data is ever sent to the cloud.

## 2. Target Audience
- **Primary Users:** Parents (25–45 years old) managing the robot's settings and monitoring their child's safety and progress.
- **Secondary Audience:** Children (5–12 years old) who interact with the physical robot and may occasionally view the app alongside their parents.

## 3. Core Product Pillars
- **Development & Education:** AI-driven tutoring in English, Math, and Creative Arts.
- **Safety & Security:** Real-time monitoring with crying detection, stranger recognition, and motion alerts.
- **Emotional Intelligence:** Tracking child's mood and providing daily check-ins to support emotional well-being.
- **Engagement:** Interactive storytelling, music, and educational games.

## 4. Key Features (Phase 1 — MVP)
### A. Authentication & Onboarding
- **Family Account Creation:** Secure local setup linked to the robot's IP.
- **Multi-step Onboarding:** Guided tour of features and initial robot calibration.

### B. Command Center (Dashboard)
- **Bento Grid Layout:** Real-time status (Battery, Connectivity, Stars).
- **Quick Actions:** Instant access to camera, microphone, and "Puppet Master" mode.
- **Daily Summary:** Overview of tasks completed, words learned, and active alerts.

### C. Monitoring & Control
- **Live Video Feed:** Real-time WebRTC/MJPEG stream over LAN.
- **Remote Navigation:** Precision joystick control with variable speed settings.
- **Audio Interaction:** Two-way talk, environmental listening, and pre-set reminders.
- **Event Timeline:** History of detected events (crying, motion, face recognition).

### D. Learning & Development
- **Progress Tracking:** Weekly goals and visual analytics for subjects like English and Math.
- **Task Management:** Daily chores and educational missions with a star-based reward system.
- **Vocabulary Bank:** A digital library of all words learned during interactions.

### E. Journal & Memories
- **Conversation Threads:** Transcripts of child-robot interactions (marked for privacy).
- **Bi's Memory:** A database of facts Bi has learned about the child to improve personalization.
- **Weekly Reports:** Synthesis of activity, learning progress, and emotional trends.

## 5. Design System (Robot Bi v7)
### Visual Direction
- **Aesthetic:** Friendly, trustworthy, and modern ("High-tech but family-close").
- **Typography:** **Nunito Sans** for its friendly, rounded terminals and high legibility.
- **Color Palette:** Section-specific coding for cognitive clarity (e.g., Blue for Home, Emerald for Learn, Violet for Journal).
- **Mascot:** "Bi" — an animated robot appearing in various states (happy, sleepy, focused) to guide the user.

### Accessibility & UX Rules
- **Dark Mode Support:** Essential for parents monitoring children at night.
- **No-Scroll Architecture:** Main dashboards fit within the viewport height on desktop to minimize cognitive load.
- **Fidelity:** Exact technical terminology (WiFi, IP, Mbps) preserved while localizing functional labels into Vietnamese.

## 6. Technical Constraints
- **LAN-Only Communication:** App must communicate directly with the robot via IP address.
- **React/Tailwind Stack:** Built for performance and rapid iteration.
- **Lucide Iconography:** Standardized functional icons across all screens.

---
*Document Version: 1.0 — May 2026*
*Project: Robot Bi Parent App*