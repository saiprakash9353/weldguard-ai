# WeldGuard AI — Welder Eye & Fume Safety Companion

**Problem Statement:** *"Welders have no effective eye and fume protection — Daily eye damage goes untreated."*

WeldGuard AI is a full-stack Next.js + Tailwind CSS + Google Gemini AI application built to prevent cumulative occupational eye injury (UV-C photokeratitis / "welder's flash", corneal spark trauma) and toxic fume exposure (Hexavalent Chromium, Zinc Oxide Metal Fume Fever, Manganese).

## Key Features

- **Safety Overview Dashboard (`/`)**: Live KPIs for untreated symptomatic eye cases, high/critical shifts, PPE compliance rate, and cumulative arc-on minutes, plus urgent follow-up alerts.
- **Shift Exposure Logs & Full CRUD (`/logs` & `/logs/[id]`)**: Controlled, validated form to record welding process, base metal, amperage, arc duration, lens shade, respirator, ventilation, and post-shift symptoms. Filter, update treatment status (`Untreated` → `First Aid Applied` → `Clinic Scheduled` → `Treated / Cleared`), and delete logs via REST API routes (`/api/logs`, `/api/logs/[id]`).
- **Gemini AI Eye & Fume Symptom Triage (`/triage`)**: Analyzes post-shift symptoms, shade deficit, and metal fume profile via `/api/ai/triage` to classify urgency (`Low / Monitor`, `Urgent (Clinic <24h)`, `Emergency (Immediate ER)`), immediate safe first-aid steps, critical do-not-do warnings (e.g., never rub eyes or use unprescribed anesthetic drops), and fume alerts.
- **AI PPE & Lens Shade Advisor (`/ppe-guide`)**: Calculates exact ANSI Z87.1 / AWS F2.2 lens shades, respirator class (P100 / PAPR), and local exhaust ventilation requirements via `/api/ai/ppe-recommend`, with one-click **Pre-fill New Shift Log** powered by React Context API (`WeldSafetyContext`).

## Tech Stack

- **Framework:** Next.js 15 (App Router), React 19, TypeScript
- **State Management:** React Hooks (`useState`, `useEffect`, `useMemo`, `useCallback`) + React Context API (`createContext`, `useContext`)
- **Styling:** Tailwind CSS (responsive Flexbox & Grid)
- **AI Provider:** Google Gemini (`@google/genai`, `gemini-2.5-flash`) with OSHA/ANSI rule-based fallback when `GEMINI_API_KEY` is not yet configured
- **Persistence:** Next.js REST API routes backed by `data/weld-logs.json`

## Local Setup

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create `.env.local` from `.env.example` and set your Gemini API key:
   ```env
   GEMINI_API_KEY=your_actual_gemini_api_key
   GEMINI_MODEL=gemini-2.5-flash
   ```
3. Run the development server:
   ```bash
   npm run dev
   ```
4. Open [http://localhost:3000](http://localhost:3000).
