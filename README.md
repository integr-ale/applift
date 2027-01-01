# Swowl

A swole owl that keeps your training and food diary, offline, on iPhone: gym, cardio, stretching, mobility, body measurements, foods, macros and micronutrients. Plain HTML, CSS and JavaScript, no server. All data stays in the browser of the phone.

Data sources
- Exercises: [free-exercise-db](https://github.com/yuhonas/free-exercise-db) (public domain), cleaned and extended.
- Foods: USDA SR Legacy (public domain), from the [TempoLife](https://tempolife.app) dataset (CC BY 4.0). Changes: Italian names and portions for common foods, net carbs without fibre, duplicates and some entries removed.
- Fibre, vitamins and minerals (`micro.json`): USDA National Nutrient Database SR28 (public domain), matched by name and values. Changes for European foods: common cereals and milk use the unenriched entries; where none exists, American flour enrichment is subtracted using folic acid as the marker; selenium of cereals is left out; vitamin A in µg RE and niacin with tryptophan, as EFSA counts them.
- Targets and upper limits: EFSA dietary reference values (2017, sodium 2019) and upper intake levels (version 11, 2025). Saturated fat and salt ceilings: WHO. Supplements in the list are generic doses.
- Packaged products: [Open Food Facts](https://world.openfoodfacts.org) (ODbL), queried only when you ask.
- 3D figure (`man.bin` and `m/*.bin`): muscles and bones adapted from [Z-Anatomy](https://www.z-anatomy.com), based on BodyParts3D © The Database Center for Life Science, through the Svitylo 3D anatomy atlas, all [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Changes: simplified, fuller muscles, faceless head, marble and fibre look, deformed by simulation. These files are shared under the same CC BY-SA 4.0 licence.
- Movements: made for this app. Joint forces and timing computed with [MuJoCo](https://mujoco.org) and the MyoFullBody model from [MuscleMimic](https://github.com/amathislab/musclemimic_models) / [MyoSuite](https://github.com/MyoHub/myosuite) (Apache 2.0). Muscle shape comes from a finite element simulation of soft tissue. The green levels are indicative: ordered from published muscle activity (EMG) studies where available, estimated for the rest.
- Programs: written for this app. Weekly sets and frequency are guided by the ACSM 2026 position stand on resistance training for healthy adults. They have not been tested in a trial.
- Rendering: [three.js](https://threejs.org) (MIT).
