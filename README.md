# LeetCode Daily Challenge Discord Bot (n8n Workflow)

[![n8n](https://img.shields.io/badge/built%20with-n8n-2086D7?logo=n8n&logoColor=white)](https://n8n.io/)
[![Discord](https://img.shields.io/badge/discord-bot-5865F2?logo=discord&logoColor=white)](https://discord.com/)

---

## 🚀 Overview

This project automates sending a daily set of LeetCode challenges to a Discord channel and logs sent challenges in Google Sheets. It:
- Randomly selects 3 Easy, 1 Medium, and 1 Hard unsolved problem each day.
- Never repeats sent problems until all are solved.
- Prevents repeats even if you work from an ever-growing vertical problem set.
- Is fully built in n8n (cloud or self-hosted) using Google Sheets and Discord integrations.

---

## 📋 Table of Contents

- Features
- Setup Instructions
- Wiring Diagram
- Node Code and Settings
- Customization
- Screenshots
- License

---

## ✨ Features

- **Repeat-safe selection:** Gets unsent problems first.
- **Google Sheets as source and log:** Easy to modify/expand your database.
- **Rich Discord notifications:** Formatted, readable messages.
- **Configurable schedule:** Send daily or only on weekends.

---

## ⚡ Setup Instructions

### 1. Prerequisites

- n8n (cloud or local)
- A Google account (for Google Sheets)
- Discord channel & webhook
- Node.js (if running scripts locally)

### 2. Google Sheets

- Sheet 1: `LeetCode Problems Database`
    | Problem ID | Title | Slug | Difficulty |
    |------------|-------|------|------------|
    | ...        | ...   | ...  | Easy/Medium/Hard |

- Sheet 2: `Daily Challenges Sent`
    | `Date` | `Problem ID` | `Problem Title` | `Difficulty` | `Status (Unsolved / Solved)` | `Date Solved` |

- **Tip:** ALWAYS add more problems as new rows; never lay out horizontally.

### 3. Discord Webhook

- [How to create a Discord webhook](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks)
- Use this in n8n's HTTP POST node.

### 4. n8n Workflow

- Recreate each node as described below, or import when export becomes available.

---

## 🪢 Wiring Diagram

<img width="1911" height="970" alt="wiring-diagram" src="https://github.com/user-attachments/assets/68c6ce0d-f683-4715-8135-e87ad7ddbe5d" />

---

## n8n Node Blocks & Settings

Below are all major nodes—copy these snippets for each node’s code section.

---

### 1. Schedule Trigger

- **Trigger:** Set to daily (or only on weekends as you prefer)

---

### 2. HTTP Request Node

- **Purpose:** (Optional—if used) To fetch or update something before the sheet nodes. If this gets data, include method and endpoint here.
- **Method:** GET
- **URL:** `https://leetcode.com/api/problems/all/`

---

### 3. Get Row(s) in Sheet — LeetCode Problems Database

- **Resource:** Sheet
- **Sheet Name:** LeetCode Problems Database

---

### 4. Get Row(s) in Sheet — Daily Challenges Sent

- **Resource:** Sheet
- **Sheet Name:** Daily Challenges Sent

---

### 5. Merge Node

- **Mode:** Append
- **Number of Inputs:** 2

---

### 6. JavaScript: Filter and Select Problems

```
// Gather all rows from BOTH sheets (problems & log)
const allRows = $input.all();

if (!allRows || allRows.length === 0) {
  return [{
    json: {
      error: "No data received"
    }
  }];
}

// Separate input arrays
const problemsSheetRows = allRows.filter(
  row => row.json["Difficulty"] !== undefined
);

const logSheetRows = allRows.filter(
  row => row.json["Status (Unsolved / Solved)"] !== undefined
);

// Extract ID of solved problems from log sheet
const solvedIds = logSheetRows
  .filter(row => {
    const status = row.json["Status (Unsolved / Solved)"];
    return status && status.toLowerCase().trim() === "solved";
  })
  .map(row => parseInt(row.json["Problem ID"]));

// Filter available problems
const problems = problemsSheetRows.map(row => ({
  id: parseInt(row.json["Problem ID"]),
  title: row.json["Title"],
  slug: row.json["Slug"],
  difficulty: row.json["Difficulty"]
})).filter(p => !solvedIds.includes(p.id));

// Group and shuffle
function shuffle(array) {
  const arr = [...array];
  for (let i = arr.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [arr[i], arr[j]] = [arr[j], arr[i]];
  }
  return arr;
}
function getRandomItems(arr, count) {
  return shuffle(arr).slice(0, Math.min(count, arr.length));
}

const selectedEasy = getRandomItems(problems.filter(p => p.difficulty === "Easy"), 3);
const selectedMedium = getRandomItems(problems.filter(p => p.difficulty === "Medium"), 1);
const selectedHard = getRandomItems(problems.filter(p => p.difficulty === "Hard"), 1);

const selectedProblems = [
  ...selectedEasy.map(p => ({...p, difficulty: "Easy"})),
  ...selectedMedium.map(p => ({...p, difficulty: "Medium"})),
  ...selectedHard.map(p => ({...p, difficulty: "Hard"}))
];

return [{
  json: {
    problems: selectedProblems,
    date: new Date().toDateString(),
    count: selectedProblems.length
  }
}];
```

---

### 7. JavaScript: Format Discord Message

```
const data = $input.first().json;
const problems = data.problems;

let message = `🔥 Today's LeetCode Challenge Pack! (${data.date})\n\n`;
message += `📊 5 Problems: 3 Easy • 1 Medium • 1 Hard\n`;
message += `━━━━━━━━━━━━━━━━━━━━\n\n`;

problems.forEach((problem, index) => {
  const emoji = problem.difficulty === "Easy" ? "🟢" :
                problem.difficulty === "Medium" ? "🟡" : "🔴";
  message += `${index + 1}. ${emoji} #${problem.id} - ${problem.title}\n`;
  message += `   ⚡ ${problem.difficulty}\n`;
  message += `   🔗 https://leetcode.com/problems/${problem.slug}/\n\n`;
});

message += `💪 Challenge yourself! Happy Coding! 💻`;

return [{
  json: {
    message: message,
    problems: problems,
    date: data.date
  }
}];
```

---

### 8. Set Node

- **Mode:** Manual Mapping
- **Name:** `content`
- **value:** `{{$json["message"]}}` as expression

- **Mode:** JSON
- **JSON:** as expression
```
{
"content": "={{$json["message"]}}"
}
```

---

### 9. HTTP Request (Discord Webhook)

- **Method:** POST 
- **URL:** your Discord webhook URL
- **Body:**
```
{
"content": "={{$json["content"]}}"
}
```

*(in n8n, just `{{$json["content"]}}` in the field for "content")*

---

### 10. JavaScript: Split for Sheets

```
const problems = $json["problems"];
const date = $json["date"];
return problems.map(p => ({
  json: {
    date: date,
    id: p.id,
    title: p.title,
    difficulty: p.difficulty,
    status: "Unsolved"
  }
}));
```

---

### 11. Append Row in Sheet

- **Mapping:**
  - Date: `{{$json["date"]}}`
  - Problem ID: `{{$json["id"]}}`
  - Problem Title: `{{$json["title"]}}`
  - Difficulty: `{{$json["difficulty"]}}`
  - Status (Unsolved / Solved): `{{$json["status"]}}`

---

## 📝 Customization

- **Change frequencies:** Update the trigger node for daily/weekly runs.
- **Change problem counts:** Edit the JavaScript node as needed.
- **Add new problems:** Always append new rows to your Google Sheet (vertical).

---

## 📷 Screenshots

Discord Sample SS

<img width="1500" height="952" alt="discord-sample" src="https://github.com/user-attachments/assets/48ceca37-0357-4703-ab3e-f58bcfde8302" />

Sheet Sample-1 SS (LeetCode Problems Database)

<img width="1907" height="967" alt="LeetCode Problems Database-sample" src="https://github.com/user-attachments/assets/e11f7a92-e855-471f-9dc7-5fe98e121ca5" />

Sheet Sample-2 SS (Daily Challenges Sent)

<img width="1907" height="967" alt="sheet-sample" src="https://github.com/user-attachments/assets/ef12fa98-381d-4426-ad04-ee272ddd1804" />



---

## 📄 License

MIT

---

## 🙏 Credits

Built by PSAbhinav.  
Thanks to LeetCode, Discord, n8n, and the open-source community!

