# SomaliLingua

**An open-source Somali language learning platform and human-verified speech & text dataset for low-resource AI and NLP development.**

---

## Overview

Digital learning tools and high-quality training datasets for low-resource languages like Somali are scarce, fragmented, or locked behind closed platforms. **SomaliLingua** solves two problems in one open-source repository:

1. **Interactive Language Education:** A fast, mobile-friendly web application built with PHP and MySQL that helps beginners, students, and diaspora learners master Somali reading, listening, and vocabulary.
2. **AI-Ready Somali Data Corpus:** A clean, normalized relational database and verified native audio collection structured to support future Automatic Speech Recognition (ASR), Text-to-Speech (TTS), and Natural Language Processing (NLP) model fine-tuning.

---

## Key Features

### Web Learning Platform
- **26-Letter Somali Alphabet Explorer:** Interactive character cards paired with native audio pronunciations and phonetic guidance.
- **13 Progressive Lessons:** Structured curriculum covering greetings, everyday vocabulary, grammar fundamentals, and conversational phrases.
- **Bilingual Somali–English Dictionary:** Searchable lexicon with verified translations, grammatical context, and categorized word lists.
- **Automated Assessment Quizzes:** Instant-feedback quizzes at the end of modules to reinforce retention and test comprehension.

### AI & NLP Data Infrastructure
- **Clean Native Audio Corpus:** Human-verified native speaker recordings aligned directly with the 26-letter alphabet, phonetic rules, and core vocabulary for speech-to-text and text-to-speech research.
- **Normalized Bilingual Lexicon:** Structured relational tables designed for clean export into ML-ready formats (`JSON` / `JSONL`) for vocabulary extraction, translation, and low-resource language modeling.
- **Lightweight Architecture:** Built with vanilla HTML, CSS, JavaScript, PHP, and MySQL so developers and researchers can self-host or extend the dataset with minimal overhead.

---

## Tech Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Backend:** PHP 8.x
- **Database:** MySQL / MariaDB
- **Media:** Native pronunciation audio files (`.mp3` / `.wav`)

---

## Project Structure

```text
somalilingua/
├── assets/
│   ├── audio/          # Native pronunciation recordings (alphabet & vocabulary)
│   ├── css/            # Responsive stylesheets
│   └── js/             # Interactive audio player, search, and quiz logic
├── config/
│   └── db.php          # Database connection configuration
├── database/
│   └── schema.sql      # Normalized MySQL schema and seed data
├── includes/           # Reusable header, footer, and navigation components
├── lessons/            # Progressive lesson modules (1–13)
├── dictionary.php      # Bilingual Somali–English dictionary interface
├── quiz.php            # Automated quiz engine and scoring
└── index.php           # Landing page and 26-letter alphabet explorer
