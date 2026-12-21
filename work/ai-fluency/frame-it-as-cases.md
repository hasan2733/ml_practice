# Frame It as Cases — Abid Hasan

**Voice card:** direct, specific, plain, no buzzwords, show evidence.

Standing instruction for any AI drafting for me: use my words and numbers, keep sentences short, name the decision I made, and cut anything I could not defend in an interview.

## Case 1 — SafeTrail: a safety wearable that works without a smartphone app

**The problem.** Personal-safety tools usually assume a charged smartphone, mobile data, and a calm user. In an emergency, at least one of those fails.

**What I did and decided.** I built SafeTrail on an ESP32 with GPS tracking, GSM SMS emergency alerting, and geofencing, written in C++ (Arduino IDE). The key decision was to make alerting independent of an app: SMS over GSM works on basic coverage, and on-device KNN logic keeps the device useful without a cloud round-trip. I traded a richer interface for reliability where it matters — the alert path.

**What came of it.** A working embedded prototype that demonstrates hardware, firmware, and ML-on-device in one system, documented publicly on GitHub and my portfolio (https://abidhasan27.me) with a demo video.

## Case 2 — Panic Support Website: calm first, features second

**The problem.** Someone in a panic attack does not need a dashboard. They need one clear next step, immediately, on whatever device is in their hand.

**What I did and decided.** I built an open-source web app (TypeScript, React, Firebase, Tailwind CSS, Vite) with calming breathing guidance as the first screen, not a menu. The decision that shaped everything: no account wall before help. Firebase handles the backend so the experience stays fast and the code stays maintainable by contributors.

**What came of it.** A live, open-source site that other developers can fork and improve — proof I can ship for real users, not just for a grade.

## Case 3 — Open-source contributions: meeting other people's standards

**The problem.** Student projects prove you can start. They do not prove you can land work in a codebase you do not own, under review you do not control.

**What I did and decided.** I contributed across 20 external repositories — 54+ merged pull requests, including ant-design (Bengali localization and OTP accessibility labels) and home-assistant/core (integration migrations and device fixes). I chose unglamorous, well-scoped issues first: tests, localization, migrations. That is where maintainers learn whether you finish.

**What came of it.** Merged work in flagship projects with 90k–100k stars, and a public contribution history any reviewer can audit at https://github.com/hasan2733.

## Case 4 — FlyRank ML internship: from brief to defensible result

**The problem.** Content teams refresh pages by gut feel. The internship asks a harder question: which pages should be refreshed first, and can a model rank them better than a simple rule?

**What I did and decided.** I framed the task as a ranking decision with a time-aware validation split, wrote a data contract before modeling (grain, joins, leakage risks), and built a baseline action score to beat. The decision I am most careful about: no feature that would not exist at decision time, however predictive it looks.

**What came of it.** Public notebooks and write-ups in this repository (work/notebooks) that a reviewer can re-run end to end.

## Bio

Abid Hasan is a final-year Computer Science and Engineering student at Southeast University, Bangladesh (CGPA 4.00), focused on AI/ML and deep learning with PyTorch, TensorFlow, and scikit-learn. He builds across the stack — embedded systems, web, and Android — and contributes to open source. ICPC preliminary participant; 100% tuition-fee scholarship recipient.

## Contact / CTA

If you are an ML team lead deciding whether a junior engineer can be trusted with real data and a deadline, email me at 2023200000720@seu.edu.bd. Portfolio: https://abidhasan27.me · GitHub: https://github.com/hasan2733

## Before / after

**Generic AI line:** "Passionate, results-driven developer leveraging cutting-edge AI solutions to deliver impactful, scalable outcomes."

**My edited version:** "Final-year CSE student (CGPA 4.00) who ships ML and software in public: 54+ merged open-source PRs, an ESP32 safety wearable, and notebooks you can re-run."
