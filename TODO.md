# TODO: Local Used Car Prediction Frontend Enhancements

## Local Prediction Implementation (No API)
- [x] Install new dependencies: framer-motion, react-icons, recharts (cd frontend && npm install)
- [x] Create frontend/src/components/History.js for storing and displaying past predictions
- [x] Update frontend/src/App.js: Remove axios/API call, add car_model and condition fields, implement local predictPrice() heuristic, integrate history (localStorage), add Recharts bar chart for prediction vs average, add framer-motion animations, react-icons for UI
- [x] Update frontend/src/App.css: Styles for new fields, history list, chart, dark mode toggle (add .dark-mode class)
- [x] Add Dashboard component with stats, line chart (price trend), pie chart (brand distribution), and tab navigation (Predict, Dashboard, History)
- [x] Update App.js and App.css for tabs and dashboard integration
- [x] Run frontend dev server (cd frontend && npm start) - Running at http://localhost:3000
- [x] Test: Form submission, prediction display, history persistence, chart rendering, animations, responsiveness, dark mode, dashboard updates, tab switching

## Optional Backend (Skipped for Local Mode)
- [ ] Backend setup and API (not needed for local predictions)

## Notes
- Prediction heuristic based on dataset: price ≈ 100000 * ((2023 - year + 10) * (1 - mileage/100000) * brand_mult * fuel_mult * condition_mult)
  - Brand multipliers: Toyota:1.1, Honda:1.05, Hyundai:1.0, Ford:1.15, Maruti:0.95, others:1.0
  - Fuel: Petrol:1.0, Diesel:1.1
  - Condition: Excellent:1.2, Good:1.0, Fair:0.8, Poor:0.6
- Dataset small; predictions approximate.
- Enhancements: Attractive UI with gradients/shadows, icons, smooth animations, dark mode, history, chart for better UX.
