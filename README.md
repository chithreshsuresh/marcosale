# 🏋️‍♂️ Fitness Macro & Calorie Calculator

A sleek, privacy-focused, single-page web application designed to instantly calculate daily calorie and macronutrient targets for sustainable weight loss. 

🚀 **[CLICK HERE TO USE THE LIVE APP](https://chithreshsuresh.github.io/marcosale/)**

---

## 🤖 AI Studio Engineering Prompts

This application was generated entirely using generative AI. Below are the precise prompts used in Google AI Studio (Gemini 1.5 Pro) to design, style, and code the application.

### 1. System Instructions
```text
You are an expert Frontend Developer and UI/UX Designer. Your task is to generate a fully functional, clean, and modern single-page web application for an advanced "Weight Loss Macronutrient Calculator".

The application must be self-contained in a single file (HTML with embedded CSS and vanilla JavaScript) so it can be easily previewed and deployed.

### App Logic & Formulas
The calculator must take two inputs from the user:
1. Height (in cm)
2. Biological Sex (Male / Female)

Step 1: Calculate Ideal Body Weight (IBW) using the Devine Formula:
- Convert height to inches: Height_inches = Height_cm / 2.54
- Inches over 5 feet: Inches_over_5ft = Height_inches - 60
- For Males: IBW (kg) = 50.0 + (2.3 * Inches_over_5ft)
- For Females: IBW (kg) = 45.5 + (2.3 * Inches_over_5ft)

Step 2: Run the Fitness Script Formulas sequentially using the calculated $IBW:
1. Total Daily Calories = $IBW * 28
2. Daily Fat Intake (grams) = Total Daily Calories / 36
3. Daily Protein Intake (grams) = $IBW * 2
4. Daily Carbohydrate Intake (grams):
   - Protein Calories = Daily Protein Intake * 4
   - Fat Calories = Daily Fat Intake * 9
   - Remaining Calories = Total Daily Calories - Protein Calories - Fat Calories
   - Carbs (grams) = Remaining Calories / 4
5. Daily Fiber Intake (grams) = (Total Daily Calories / 1000) * 14

### UI/UX Requirements
- Clean, modern, minimalist aesthetic (dark mode with professional fitness-tech accents like electric blue or teal).
- Fully responsive layout optimized for mobile screens.
- Input Section: Form fields for Height (cm), Gender selection, and a prominent "Calculate My Targets" button.
- Results Section: Display results in a clean, scannable dashboard format (Total Calories, Protein, Fats, Carbs, and Fiber in a grid).
- Include brief contextual notes for each macro based on the script.
