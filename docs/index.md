# Machine learning workshops

Hands-on machine learning workshops, general and applied to agriculture.
Each workshop starts with slides and a detailed course, then continues with a notebook to run in Google Colab.

## Workshops

| # | Workshop | Topic |
|---|---|---|
| 1 | [Online learning vs Batch learning](1_online_batch/index.md) | Predict the temperature of a greenhouse |

## How to follow a workshop

1. Course: browse the slides at the top of the page, then read the detailed course below.
2. Practice: on the Notebook page, click "Open in Colab" and follow the instructions.

You only need a Google account to use Colab.

## Program: machine learning block


| Day | Date | Topic |
|---|---|---|
| 1 | Thu 25 Feb | [Understanding data](#day-1-understanding-data) |
| 2 | Fri 26 Feb | [Better models, changing data](#day-2-better-models-changing-data) |
| 3 | Mon 1 Mar | [Data challenge](#day-3-data-challenge) |
| 4 | Tue 2 Mar | [Computer vision on edge devices](#day-4-computer-vision-on-edge-devices) |
| 5 | Wed 3 Mar | [Responsible AI and project kick-off](#day-5-responsible-ai-and-project-kick-off) |
| 6 | Thu 4 Mar | [Project build](#day-6-project-build) |
| 7 | Fri 5 Mar | [Testing and final pitch](#day-7-testing-and-final-pitch) |

### Daily rhythm

Days 1, 2 and 4 follow this rhythm. The data challenge and the project days have their own.

| Duration | Activity | AI assistant |
|---|---|---|
| 30 min | Recap quiz and demo | no |
| 1 h | Course | no |
| 1 h 15 | Code from scratch | no |
| 45 min | Find the bug, in code or in a prompt | first without, then to check |
| 2 h 30 | Lab in pairs, with prompt writing | yes |
| 45 min | Wrap-up: explain your code | no |

One rule for all AI-generated code: if you cannot explain it, do not keep it.

🚧 todo : each day add public dataset for practice

### Day 1: Understanding data

- Course, From sensor to dataset: features, target, train/test split, baseline and data leakage.
- From scratch, The simplest model: code a baseline (mean or last value) and its MAE in plain Python.
- Good practices, clean notebook, clear prompt: naming, short functions and fixed seeds; context, data, constraints and expected output in a prompt.
- Lab, Meet the Turin data: plot the measurements, look for missing values, stuck sensors, wrong units and timestamp problems, then train a first linear regression and compare it with the baseline.
- Find the bug (code), The score is too good: a notebook runs without errors, but its result is hard to believe. Find out why.

### Day 2: Better models, changing data

- Course, From one tree to a forest: decision trees, overfitting, random forests, gradient boosting and cross-validation.
- From scratch, Build a decision stump: find the best split on one variable by hand.
- Find the bug (prompt), What did we forget to say?: a prompt gives working code but a misleading model. Find the missing information and rewrite it.
- Lab 1, Beat the baseline: create features (time of day, previous values), then compare a tree, a forest and LightGBM with the same validation. Write a vague prompt and a precise one for the same task, and compare the generated code.
- Lab 2, From Turin to Lisbon: does a model trained in Turin still work in Lisbon? (details below)

#### Lab 2: From Turin to Lisbon

A new city means new weather and a new room. The data changes, and the model may no longer fit: this is drift. <br>
This lab applies [Online vs Batch learning](1_online_batch/index.md) to your own sensors.

1. Predict: before running anything, write down the error you expect in Lisbon.
2. Compare: test three strategies on the Lisbon data, a model frozen after Turin, a model retrained regularly, and an online model that learns from each measurement.
3. Check: add a simple baseline that repeats the last measured value. Does each model beat it?
4. Decide: choose a strategy for your device, considering accuracy, memory, computing power and the risk of a faulty sensor.

### Day 3: Data challenge

- Briefing, Rules of the game: metric, submission format, public and private leaderboards.
- Challenge, Turin sensor challenge: all teams get the same sensor dataset and the same goal, such as forecasting the next values or detecting anomalies. Build the best model you can explain. First submission before noon.
- Prompt log, Keep, fix, reject: record three AI answers, one kept, one corrected and one rejected, with your reasons.
- Code review, Swap your notebook: look for a mistake in another team's work.
- Debrief, Why did the ranking change?: compare the two leaderboards, then present your approach in 5 minutes.

The score counts, and so do the validation method and the explanation.

### Day 4: Computer vision on edge devices

The goal of the day: check the quality of the parts you made in the fablab, with a camera.

- Course, How a machine sees: pixels, convolution, object detection, and the trade-off between speed and accuracy.
- From scratch, Code the IoU: measure the overlap between two boxes in about ten lines.
- Lab 1, Label and fine-tune: photograph good and defective parts, annotate the images and adapt a small pretrained YOLO model in Colab.
- Lab 2, Run it on the Raspberry Pi: export the model, measure frames per second and test it with the camera in different light.
- Find the bug (code), Boxes in the wrong place: the model detects the object, but the drawing is wrong. Find out why.

ref : detectron facebook

### Day 5: Responsible AI and project kick-off

- Course, Rules and risks: bias, data protection (GDPR) and the EU AI Act.
- Case study, Who is accountable?: apply these questions to your own project: images of people, model errors, and generated code that nobody understands.
- Project kick-off, Define the prototype: choose the AI part of your device, a predictive model or a vision function, and write a one-page plan with a fallback.

### Day 6: Project build

- Build, One working prototype: combine the Turin data system, the fabricated enclosure and your AI model.
- Project clinic: 20 minutes with each team, for one problem, one decision and one next step.

### Day 7: Testing and final pitch

- Testing, Try to break it: another team tests your prototype. Fix what matters and complete the documentation.
- Rehearsal, Explain one line: another team picks a piece of your code and you explain it.
- Final pitch: present your prototype to the panel. Projects are assessed on usefulness, technical quality, use of AI and teamwork.
