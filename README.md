# AppLift

Offline training and food diary for iPhone: gym, cardio, stretching, mobility, body measurements, foods and macros. Plain HTML, CSS and JavaScript, no server. All data stays in the browser of the phone.

Data sources
- Exercises: [free-exercise-db](https://github.com/yuhonas/free-exercise-db) (public domain), cleaned and extended.
- Foods: USDA SR Legacy (public domain), from the [TempoLife](https://tempolife.app) dataset (CC BY 4.0). Changes: Italian names and portions for common foods, net carbs without fibre, duplicates and some entries removed.
- Packaged products: [Open Food Facts](https://world.openfoodfacts.org) (ODbL), queried only when you ask.
- 3D figure (`man.bin`): body and skeleton from MakeHuman (CC0), muscle map derived from Z-Anatomy / BodyParts3D through [ecorche-body](https://github.com/AygunAlpKagan/ecorche-body). `man.bin` is an adaptation (simplified, smoothed, muscle groups merged) and is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Movements and equipment are made for this app. Rendering: [three.js](https://threejs.org) (MIT).
