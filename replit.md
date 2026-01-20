# replit.md

## Overview

This is an Arabic-first educational learning platform called **Fahmny** built with React and Express. The application provides a course management system with a Pomodoro timer feature for focused study sessions. The UI follows a Right-to-Left (RTL) layout with a dark theme by default, featuring colorful gradient course cards and a modern design using shadcn/ui components.

**Authentication**: Uses Replit Auth with Google login support via OpenID Connect.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for client-side routing (lightweight alternative to React Router)
- **State Management**: TanStack Query (React Query) for server state management
- **Styling**: Tailwind CSS with shadcn/ui component library
- **Animations**: Framer Motion for smooth transitions and card animations
- **Build Tool**: Vite for development and production builds

### Backend Architecture
- **Runtime**: Node.js with Express 5
- **Language**: TypeScript compiled with tsx
- **API Design**: RESTful API with typed routes defined in `shared/routes.ts`
- **Validation**: Zod schemas for request/response validation

### Data Storage
- **Database**: PostgreSQL
- **ORM**: Drizzle ORM with drizzle-zod for schema validation
- **Schema Location**: `shared/schema.ts` contains all table definitions
- **Migrations**: Drizzle Kit for database migrations (`db:push` command)

### Project Structure
```
├── client/          # React frontend
│   └── src/
│       ├── components/  # UI components (shadcn/ui + custom)
│       ├── hooks/       # Custom React hooks
│       ├── lib/         # Utilities and query client
│       └── pages/       # Route components
├── server/          # Express backend
│   ├── db.ts        # Database connection
│   ├── routes.ts    # API route handlers
│   └── storage.ts   # Data access layer
└── shared/          # Shared types and schemas
    ├── schema.ts    # Drizzle table definitions
    └── routes.ts    # API route definitions with Zod schemas
```

### Key Design Patterns
- **Shared Types**: TypeScript types are shared between frontend and backend via the `shared/` directory
- **Type-Safe API**: Routes are defined with Zod schemas in `shared/routes.ts`, ensuring type safety across the stack
- **Storage Layer**: Database operations are abstracted through a storage interface (`IStorage`) in `server/storage.ts`
- **Component Library**: Uses shadcn/ui components with customized Tailwind theme for consistent dark-mode styling

## External Dependencies

### Database
- **PostgreSQL**: Primary database, connection via `DATABASE_URL` environment variable
- **connect-pg-simple**: Session storage in PostgreSQL (available but sessions not currently implemented)

### UI/Component Libraries
- **shadcn/ui**: Comprehensive component library built on Radix UI primitives
- **Radix UI**: Accessible, unstyled UI primitives (accordion, dialog, dropdown, etc.)
- **Framer Motion**: Animation library for page transitions and micro-interactions
- **Lucide React**: Icon library

### Build & Development
- **Vite**: Frontend build tool with HMR
- **esbuild**: Server-side bundling for production
- **Drizzle Kit**: Database migration tool

### Fonts
- **Cairo**: Arabic font family (loaded via Google Fonts)
- **Outfit**: English font family (loaded via Google Fonts)

## Features

### Pomodoro Timer (/pomodoro)
- **Display Modes**: Digital countdown and analog clock face
- **Presets**: 25/5, 30/10, 45/20, 60/25, 90/30, 120/45 (work/break minutes)
- **Timer States**: idle, work, break, rating
- **Performance Rating**: 5-star rating system after completing a session
- **Session History**: Previous sessions displayed with ratings
- **Database**: Sessions stored in `pomodoro_sessions` table

### Online Lessons Tracker (/online)
- **Course Organization**: Lessons are grouped by course name (فيزياء، كيمياء، عربي، etc.)
- **CRUD Operations**: Create, edit, delete, and toggle completion of lessons
- **Table UI**: Displays lesson name, duration, speed, status, and level per course
- **Collapsible Sections**: Each course section can be expanded/collapsed with progress bar
- **Speed Options**: X1, X1.25, X1.5, X1.75, X2
- **Level Options**: جامد, كويس, يعني, اي كلام (with color-coded badges) - editable inline only
- **Inline Editing**: Edit lessons directly in the table row
- **Status Toggle**: Green checkmark for completed, red X for incomplete
- **Database**: Lessons stored in `online_lessons` table with `course_name` field

### Center Lessons Tracker (/center)
- **Course Organization**: Lessons are grouped by course name (فيزياء، كيمياء، عربي، etc.)
- **CRUD Operations**: Create, edit, delete, and toggle completion of lessons
- **Table UI**: Displays lesson name, day, time, status, level, and images per course
- **Collapsible Sections**: Each course section can be expanded/collapsed with progress bar
- **Day Options**: السبت, الأحد, الاثنين, الثلاثاء, الأربعاء, الخميس, الجمعة
- **Level Options**: جامد, كويس, يعني, اي كلام (with color-coded badges) - editable inline only
- **Image Upload**: Upload and view images per lesson using object storage
- **Status Toggle**: Green checkmark for completed, red X for incomplete
- **Database**: Lessons stored in `center_lessons` table with `course_name`, `day`, `time`, `images` fields

### Curriculum/Syllabus Tracker (/curriculum)
- **AI-Powered Lesson Extraction**: Upload index/table of contents images and AI extracts lesson names automatically
- **Course Organization**: Courses with their associated lessons from the curriculum
- **CRUD Operations**: Create, delete courses; toggle lesson completion status; delete individual lessons
- **Collapsible Sections**: Each course section can be expanded/collapsed with progress bar
- **Drag-and-Drop Reordering**: Reorder lessons and sections using drag handles
- **Image Upload**: Upload index images using object storage for AI analysis
- **Status Toggle**: Green checkmark for completed, red X for incomplete
- **Database**: Courses stored in `curriculum_courses` table, lessons in `curriculum_lessons` table
- **AI Integration**: Uses OpenAI gpt-4o vision model via Replit AI Integrations to analyze uploaded images

### Fahim Question Extractor (/fahim)
- **AI-Powered Question Extraction**: Upload images containing questions and AI extracts questions with answers automatically
- **Gemini AI Integration**: Uses Gemini 2.5 Flash model to analyze images and extract Q&A pairs
- **RTL Table Display**: Questions displayed in table with answers on the left (RTL layout)
- **Delete Questions**: Remove completed questions from the table
- **Image Upload**: Supports direct file upload with base64 encoding
- **Database**: Questions stored in `fahim_questions` table with question, answer, and imageUrl fields

### Translator (/translator)
- **AI-Powered Translation**: Uses Gemini 2.5 Flash for accurate translations
- **Multi-Language Support**: Arabic, English, French, German, Italian (ar, en, fr, de, it)
- **Text-to-Speech**: Speaker icons on all words/translations for pronunciation using Web Speech API
- **Word Saving**: Save translations for later review with edit/delete capabilities
- **Translation Quiz**: 
  - Two modes: word-to-translation and translation-to-word
  - AI-powered answer checking accepts similar meanings and synonyms
  - Shows AI-generated feedback in Arabic
- **AI Image Word Extraction**: 
  - Upload images to extract and translate words automatically
  - Progress bar shows extraction status
  - Ignores text in parentheses, brackets, and braces
- **Database**: Saved words stored in `saved_words` table with word, translation, sourceLang, targetLang fields

### Feedback - Suggestions and Complaints
- **Floating Form**: Fixed button in bottom-left corner that opens a feedback form
- **Form Types**: اقتراح, شكوى, استفسار, ملاحظة (suggestion, complaint, inquiry, note)
- **Optional Name**: User can optionally provide their name
- **Database Storage**: Feedback saved to `feedback` table