# AI Therapy Companion & Management App – Structure & Requirements

Here is a detailed, structured prompt designed for a generative UI tool (referred to here as "Google Stitch" or any high-fidelity text-to-design AI).

This prompt is engineered to ensure the AI understands the **therapeutic context**, the **specific feature set** (like the mood scale and crisis mode), and the **calming aesthetic** required for a mental health app.

---

## Prompt for UI Generation

**Project Name:** AI Therapy Companion & Management App  
**Platform:** Mobile App (iOS/Android)  
**Design Style:** Minimalist, Calming, Accessible, Modern Medical

**Prompt Text:**

> **Role:** Act as a Lead Product Designer for a mental health startup.
>
> **Task:** Design a high-fidelity, multi-screen UI mockup for a mobile therapy application called "MindPath." The design must prioritize user calmness, accessibility, and clarity.
>
> **Visual Language & Style:**
> - **Color Palette:** Use a "Serene Clarity" palette. Primary colors should be soft sage green (#E8F5E9) and calming slate blue (#455A64). Use high-contrast dark grey for text. Accent colors for the "Mood Scale" should range from Soft Green (Good) to Muted Red (Distress).
> - **Typography:** Clean, rounded sans-serif fonts (e.g., similar to Nunito or Inter) to appear friendly and non-clinical.
> - **Shapes:** Generous border radii (20px+) on cards and buttons to create a soft, safe feel. Avoid sharp edges.
> - **Iconography:** Outline style, 1.5px stroke, rounded caps.
>
> **Key Screens to Generate:**
>
> **1. The Dashboard (Home Hub):**
> - **Header:** User greeting ("Good morning, Alex") with a subtle "Crisis/Help" button in the top right (red outline, not aggressive).
> - **Hero Section:** A "Daily Mood Check-in" card featuring a horizontal slider with 5 animated emojis ranging from Happy (Green) to Sad/Angry (Red).
> - **Widgets:**
>   - **"Next Session":** A card showing the therapist's photo, date, and time, with a "Join" button.
>   - **"Today's Focus":** A progress ring showing 3/5 tasks completed.
>   - **"AI Companion":** A floating action button (FAB) or prominent card inviting the user to "Chat with [AI Name]" with a microphone icon for voice input.
>
> **2. The AI Companion Chat Interface:**
> - **Layout:** Standard chat view but with a soothing background pattern (abstract waves).
> - **Elements:**
>   - Left-aligned bubbles (AI) in soft grey; Right-aligned bubbles (User) in primary blue.
>   - **Voice Feature:** A visual waveform indicator showing the AI is analyzing voice sentiment.
>   - **Input Area:** Text field with a "Microphone" icon (for voice) and a "Paperclip" icon (for file upload).
>
> **3. The Task & Homework Manager:**
> - **Organization:** A tabbed view: "To Do," "In Progress," "Completed."
> - **List Items:** Task cards (e.g., "Read Chapter 4," "Breathing Exercise").
> - **Specific Feature:** A completed task showing a "Needs Review" tag in orange, indicating the user wants to discuss this in the next therapy session.
> - **Gamification:** A subtle header showing "Streak: 5 Days" with a small flame or star icon.
>
> **4. Mood Analytics (The "Weekly Analysis"):**
> - **Data Viz:** A smooth line graph plotting mood over the last 7 days.
> - **Insights:** A text summary card below the graph: "You felt best on Tuesday after your run."
> - **Lifestyle Tags:** Small chips below the graph for "Sleep," "Social," and "Exercise" to correlate with the mood data.
>
> **Overall Vibe:** The interface should feel like a "digital sanctuary"—organized, breathing room (whitespace), and supportive, not clinical or sterile.

---

## Implementation Tips for the User

- **If the tool allows negative prompts:** Add "cluttered, neon colors, sharp edges, dark mode (unless requested), medical jargon, sterile hospital look."
- **For "Crisis Mode":** If you need a specific screen for the emergency feature, you can run a separate prompt focusing on "High contrast, large buttons, breathing animation, one-tap emergency call."

Based on the audio transcripts provided, I have synthesized the information into a professional **Product Requirements Document (PRD)** and a set of **User Stories**.

This product appears to be an **AI-Powered Therapy Companion & Management App**. It acts as a bridge between therapy sessions, offering AI guidance, mood tracking, task management, and administrative tools for the patient.

---

# Product Requirements Document (PRD)

| Field | Value |
|-------|-------|
| **Product Name** | [App Name Placeholder, e.g., MindPath AI] |
| **Version** | 1.0 |
| **Status** | Draft |
| **Date** | February 15, 2026 |

## 1. Executive Summary

The product is an AI-driven mental health application designed to act as a smart companion rather than a replacement for a human therapist. It facilitates the therapy process by organizing tasks, tracking moods, managing appointments, and providing immediate AI support. It features a task management system where tasks can be assigned by the therapist, the user, or the AI agent.

## 2. Core Value Proposition

- **For Users:** A centralized hub for mental wellness that provides real-time AI companionship, mood tracking with insights, and an organized view of therapy homework.
- **For Therapists:** Better patient adherence to homework and data-driven insights into the patient's week between sessions.

## 3. Key Feature Specifications

### 3.1 AI Companion & Interface (The "Agent")

- **Role:** Acts as a facilitator/organizer, not a clinical doctor.
- **Interaction:** Conversational interface (Chat & Voice).
- **Capabilities:**
  - **Voice Analysis:** Analyzes user audio to detect sentiment/mood.
  - **Contextual Suggestions:** Suggests actions based on current state (e.g., "You seem down, let's do a mood check" or "Let's try a breathing exercise").
  - **File Handling:** Supports sending/receiving files within the chat.
  - **Onboarding:** Acts as the guide for initial user onboarding.

### 3.2 Mood & Lifestyle Tracker

- **Daily Check-in:** Users select their mood via an emoji scale (Green/Happy to Red/Angry).
- **Lifestyle Metrics:** Users log Sleep (quality/quantity), Social Interaction (friends/isolation), and Exercise.
- **Journaling:** A free-text input field for private venting/diary entries (personal use only).
- **Analysis:** Provides a "Weekly Analysis" showing trends.
- **Engagement:** Push notifications/reminders for mindfulness (e.g., "5-minute meditation").
- **Positive Reinforcement:** Displays encouraging messages upon completion.

### 3.3 Advanced Task Manager

- **Task Sources:** Tasks can be created by the Therapist, the User, or suggested by the AI.
- **Categories:**
  - Content (Podcasts, Videos, Books)
  - Event Logging (Gratitude, Thoughts)
  - Behavioral (Exercise, Socializing)
  - Questionnaires
- **Status Workflow:** To Do → In Progress → Completed → **Needs Review**
  - *Note:* "Needs Review" is a specific tag for users to flag items they want to discuss in their next therapy session.
- **Crisis/Emergency Mode:** A distinct "Panic/Crisis" state. If triggered, the app immediately provides grounding techniques or emergency contact protocols.

### 3.4 User Dashboard (Control Panel)

- **Layout:** Card-based design for quick access to key features.
- **Therapy Management:**
  - Book/Select a Consultant.
  - View Session History/Timeline (visualization of the therapy journey).
- **Financial:** Wallet management and payment tracking.
- **Profile:** Edit personal details.

### 3.5 Gamification

- Users earn rewards or progress indicators for completing daily tasks.
- Rewards may include unlocking content (books/articles).

---

# User Stories

Here is the breakdown of user stories categorized by feature set.

## Epic 1: AI Companion & Interaction

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| **1.1** | As a **user**, I want to **chat with an AI assistant** so that I can get immediate guidance on what to do next without feeling overwhelmed. | Chat interface loads effectively. AI responds with organizational suggestions (not medical diagnosis). |
| **1.2** | As a **user**, I want the AI to **analyze my voice** during our chat so that it can detect if I am stressed or sad even if I don't say it. | System requests microphone permission. AI adjusts its tone or suggestions based on detected voice sentiment. |
| **1.3** | As a **user**, I want to **upload files** in the chat so that I can share completed worksheets or images with the system. | File upload button available in chat interface. System confirms receipt of file. |

## Epic 2: Mood & Lifestyle Tracking

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| **2.1** | As a **user**, I want to **log my daily mood** using visual emojis so that I can quickly record how I feel. | Scale ranges from Green (Good) to Red (Bad/Angry). Data is saved to the history log. |
| **2.2** | As a **user**, I want to **track my sleep, exercise, and social interactions** so that I can see how my lifestyle affects my mental health. | Input fields for Sleep hours, Exercise (Y/N or type), and Social context (Alone/Friends). |
| **2.3** | As a **user**, I want to **write a private journal entry** so that I can vent my feelings in a safe space. | Large text area provided. Entry is stored securely. |
| **2.4** | As a **user**, I want to **view a weekly analysis** of my mood so that I can understand my emotional patterns. | Graph or summary view showing mood trends over the last 7 days. |

## Epic 3: Task Management

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| **3.1** | As a **user**, I want to **view my tasks sorted by day** so that I know exactly what I need to accomplish today. | Tasks are sorted chronologically. Interface distinguishes between Content, Behavioral, and Written tasks. |
| **3.2** | As a **user**, I want to **mark a completed task as "Needs Review"** so that I remember to discuss it with my therapist in the next session. | Checkbox or toggle for "Discuss with Therapist" available on completed tasks. |
| **3.3** | As a **user**, I want to **assign myself a task** (e.g., drink 8 glasses of water) so that I can build my own healthy habits alongside therapy. | "Add Task" button available. Task appears in the daily list. |
| **3.4** | As a **user in distress**, I want to **access a "Crisis" mode** so that I can get immediate grounding exercises or help for panic attacks. | Prominent emergency/help button. Immediate display of calming techniques or emergency numbers. |

## Epic 4: Dashboard & Admin

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| **4.1** | As a **user**, I want to **book a session with a counselor** so that I can schedule my therapy easily. | List of available counselors. Calendar view for booking. |
| **4.2** | As a **user**, I want to **view my session timeline** so that I can visualize my progress and journey since starting therapy. | Visual timeline showing past sessions and dates. |
| **4.3** | As a **user**, I want to **manage my wallet** so that I can pay for sessions seamlessly. | View balance, transaction history, and top-up options. |

## Epic 5: Gamification

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| **5.1** | As a **user**, I want to **earn rewards/progress** for completing tasks so that I feel motivated to continue my routine. | Visual feedback (confetti/points) upon task completion. Progress bar or level indicator updates. |
