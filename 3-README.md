<div align="center">

<img src="https://nourishai.online/icon.png" width="96" height="96" alt="NourishAI icon"/>

# NourishAI

**Your health, journaled.** An AI nutrition and fitness companion that builds your diet plan, your gym plan, and logs your food from a photo, your voice, a barcode or plain text.

[![Live](https://img.shields.io/badge/Live-nourishai.online-16A34A?style=for-the-badge&logo=googlechrome&logoColor=white)](https://nourishai.online)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![Django](https://img.shields.io/badge/Django-5.2-092E20?style=for-the-badge&logo=django&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-AI-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)

[**Open the app**](https://nourishai.online)

</div>

---

## Screenshots

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/1-dashboard.png" width="260" alt="Dashboard"/><br/><b>Dashboard</b><br/>Calories left, schedule, weekly check-in</td>
    <td align="center"><img src="docs/screenshots/2-dashboard-macros.png" width="260" alt="Macros and daily log"/><br/><b>Macros and daily log</b><br/>Protein, carbs and fat against your targets</td>
    <td align="center"><img src="docs/screenshots/3-food-scanner.png" width="260" alt="Food scanner"/><br/><b>Food scanner</b><br/>Barcode number or camera scanner</td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/4-diet-plan.png" width="260" alt="AI diet plan"/><br/><b>AI diet plan</b><br/>Daily targets, meals with times and kcal</td>
    <td align="center"><img src="docs/screenshots/5-gym-plan.png" width="260" alt="AI gym plan"/><br/><b>AI gym plan</b><br/>Split by day, exercises with sets and reps</td>
    <td align="center"><img src="docs/screenshots/6-progress.png" width="260" alt="Progress"/><br/><b>Progress</b><br/>Diet and gym adherence, today / 7 / 30 days</td>
  </tr>
</table>

## Features

**AI coaching**
- **Diet plans.** A step-by-step wizard builds a meal plan from your calorie and macro targets, meals and snacks per day, and foods you like or dislike. Swap any meal and the AI replaces it. Arabic and Egyptian dishes (koshari, foul, falafel, mahshi, molokhia) are supported.
- **Gym plans.** Choose days per week, session length, focus areas and fitness level. You get a day-by-day routine with sets and reps, and you can swap an exercise for another one.
- **Tracking.** Tick off meals and exercises each day. Adherence is shown on the coaching screen and on the Progress tab for today, 7 days and 30 days.

**Multimodal food logging**
- **Voice log.** Say what you ate, in English or Egyptian Arabic. Gemini transcribes the audio and finds the foods.
- **Photo log.** Take a picture of your meal and Gemini identifies the items and estimates portions.
- **Text log.** Describe a meal in a sentence and get the items and macros back.
- **Barcode scanner.** Scan with the camera or type a barcode number. Product data comes from Open Food Facts.
- **USDA search.** Look up foods in the USDA FoodData Central database.

**Body tracking**
- **InBody OCR.** Upload an InBody report and Gemini Vision reads weight, body fat, muscle mass and BMI.
- **Weight log.** Manual or InBody entries, plus a weekly check-in reminder.
- **Smart targets.** BMI, BMR (Mifflin-St Jeor), TDEE and a daily calorie goal for losing, maintaining or gaining weight.

**Account**
- Email and password sign-in, plus Google sign-in. Apple sign-in is wired in the backend and shown on the login screen.
- Onboarding that collects gender, age, height, weight, goal and activity level.
- Meal and gym reminder schedule on the dashboard.

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | Next.js (App Router), React 19, TypeScript, Tailwind CSS 4, Lucide icons, `html5-qrcode`, `@react-oauth/google` |
| Backend | Django 5.2, Django REST Framework, `dj-rest-auth`, `django-allauth`, SimpleJWT, `django-cors-headers` |
| Database | SQLite |
| AI | Google Gemini (`gemini-2.5-flash`, `gemini-2.5-flash-lite`) for text, vision and audio, with key and model fallback |
| Data sources | Open Food Facts, USDA FoodData Central |

## Project structure

```
NourishAI/
├── backend/            Django project
│   ├── NourishAI/      settings and root URLs
│   └── users/          models, views and API routes
└── frontend/           Next.js app
    └── src/
        ├── app/        (auth) and (app): dashboard, scan, coaching, profile, onboarding
        ├── components/
        └── context/    auth state
```

## Run it locally

**Requirements:** Node.js 18+, Python 3.10+, a Google Gemini API key and a USDA FoodData Central API key.

### 1. Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Secrets are read from environment variables, not from the code. See `backend/.env.example` for the full list of names. Set them in your shell before starting the server (Django does not load a `.env` file by itself):

```bash
export SECRET_KEY="your-django-secret-key"
export GEMINI_API_KEYS="key1,key2"      # comma separated, the app tries each key in turn
export USDA_API_KEY="your-usda-key"
export GOOGLE_OAUTH_CLIENT_ID="your-google-oauth-client-id"      # for Google sign-in
export GOOGLE_OAUTH_CLIENT_SECRET="your-google-oauth-client-secret"
```

Never commit real keys to the repository.

```bash
python manage.py migrate
python manage.py runserver      # http://localhost:8000
```

### 2. Frontend

```bash
cd frontend
npm install
npm run dev                     # http://localhost:3000
```

The frontend calls the API at `http://localhost:8000/api/`, so start the backend first.

## API overview

All routes live under `/api/` and use JWT auth.

| Area | Routes |
| --- | --- |
| Profile | `profile/`, `settings/`, `onboarding/` |
| Meals | `meals/`, `meals/<id>/` |
| AI food | `ai/detect-food/`, `ai/text-to-food/`, `ai/voice-to-food/`, `ai/calculate-nutrition/`, `ai/ocr-inbody/` |
| Food data | `barcode/<code>/`, `usda/search/` |
| Weight | `weight/`, `weight/<id>/`, `weight/check/` |
| Diet coaching | `coaching/diet/`, `generate/`, `swap/`, `track/` |
| Gym coaching | `coaching/gym/`, `generate/`, `swap/`, `track/` |

Auth routes: `/auth/`, `/auth/registration/`, `/auth/google/`.

## Live

**https://nourishai.online**

---

<div align="center">
Built by <a href="https://github.com/hossmekawy">Hussien Mekawy</a> at <a href="https://qodix.tech">Qodix</a>
</div>

