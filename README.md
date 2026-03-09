# 🎓 Harvard Insider Quiz

![Harvard Campus](https://drive.google.com/uc?export=view&id=1nUJX0b6AGudvj7M-s8JpZ3WHXRpK19Dx)

## About This Quiz

Think you know Harvard? This insider quiz tests your knowledge of campus traditions, history, famous alumni, hidden gems, and little-known facts that only true insiders would know.

**10 questions • 5 choices each • How well do you really know Harvard?**

## How to Use

### Questions
Check out [`questions.js`](./questions.js) for the full quiz with all 10 questions and their multiple-choice options.

### Answers
The answer key with explanations is in [`answers.js`](./answers.js) — no peeking until you're done! 👀

## Quick Start

```javascript
const { questions } = require('./questions');
const { answers } = require('./answers');

// Display a question
console.log(questions[0].question);
Object.entries(questions[0].choices).forEach(([key, val]) => {
  console.log(`  ${key}: ${val}`);
});

// Check answer
console.log(`Correct: ${answers[0].correct} - ${answers[0].explanation}`);
```

## Sample Question

> **In which Harvard building can you stand at one corner of an arch and hear a whisper perfectly at the opposite corner—a favorite finals-week demo?**
> - **A.** Emerson Hall
> - **B.** Widener Library
> - **C.** Memorial Church
> - **D.** Sever Hall
> - **E.** Matthews Hall

<details>
<summary>🔍 Click to reveal answer</summary>

**D** — Sever Hall’s entry arch is a classic whispering gallery; sound skims the curved brick.

</details>

## Quiz Topics Covered

- 🏛️ Campus traditions & rituals
- 📜 University history & founding stories
- 🌟 Famous alumni & their connections
- 🗺️ Hidden spots & insider knowledge
- 🎯 Little-known facts & surprising trivia

---

<div align="center">

*Generated with 💜 by [Papersaurus](https://github.com/farmrecipes67) 🦕*

*Quiz content created using AI • Campus image generated with AI*

</div>

<!-- Open Graph Tags for Social Sharing -->
<!-- og:title: Harvard Insider Quiz -->
<!-- og:description: Think you know Harvard? Take this 10-question insider quiz covering campus traditions, history, famous alumni, and little-known facts! -->
<!-- og:image: https://drive.google.com/uc?export=view&id=1nUJX0b6AGudvj7M-s8JpZ3WHXRpK19Dx -->
<!-- og:type: website -->
