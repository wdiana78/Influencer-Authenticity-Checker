# VERIFY.AI — Influencer Authenticity Checker

This is Diana Wanjiku Mwangi’s fork of the [team repository](https://github.com/Macrinejangu/Influencer-Authenticity-Checker).

VERIFY.AI is a Moringa School Group 4 prototype for exploring how profile metrics can inform an influencer engagement assessment. Choose a platform and search the bundled dataset by handle or profile name. The result shows a 0–100 score, a trust label, and the signals behind the result.

[Open the demo](https://influencer-authenticity-checker.vercel.app/)

![VERIFY.AI search screen with a platform selector and an empty profile field](docs/screenshots/search-screen.jpg)

## How it works

React and React Router handle the interface and navigation. The app uses a local sample dataset and a JavaScript scoring function that combines signals such as engagement, follower growth and account activity. Recent scans are saved in the browser. The score is a demonstration of a heuristic using sample records, with no verification of live accounts or proof of fraud.

## Run locally

Use Node.js 24 with the checked-in dependencies.

```bash
git clone https://github.com/wdiana78/Influencer-Authenticity-Checker.git
cd Influencer-Authenticity-Checker
npm ci
npm run dev
```

Open the local URL printed by Vite to search the sample data. Run `npm run lint` to check the code and `npm run build` to produce a build. The app uses bundled data and needs no service credentials.

## Scope

This is a frontend prototype. Account and credits screens contain sample information. Saved scan history is specific to the browser. External data integrations and authenticated accounts would be separate work.

## Team

| Contributor | Role |
|---|---|
| Macrine Jangu | UI/UX and design lead, Scrum Master and repository owner |
| Enoch (Mungiria) | Search, landing and loading |
| Clive Malcolm | Results and score display |
| Joe and Diana Wanjiku Mwangi | Data layer, scoring logic and state |

Diana’s merged work includes sample-profile data, scoring refinements, profile error handling and changes to the results and history screens.

Team changes follow the [upstream pull request workflow](https://github.com/Macrinejangu/Influencer-Authenticity-Checker#workflow).
