Inspect my entire SomaliLingua codebase and database schema, then help me prepare this repository for open-source release and future AI/NLP/speech model training.

Please complete the following tasks step-by-step:

1. **Audit & Clean Up:**
   - Scan all PHP, SQL, JS, and HTML files for any hardcoded passwords, private API keys, or sensitive local paths. Replace any exposed database credentials in `config/db.php` with safe placeholder values and add a `config/db.example.php` file plus a `.gitignore` so real credentials are never committed.

2. **Add an OSI-Approved License:**
   - Create a standard `LICENSE` file in the root directory using the MIT License (Copyright 2026 Mohamednoor Dhuh).

3. **Build an AI-Ready Dataset Export Script (`scripts/export_ai_dataset.py` or `scripts/export_ai_dataset.php`):**
   - Inspect my existing database tables (alphabet, lessons, dictionary, quizzes) and `assets/audio/` files.
   - Write a clean script that exports the verified data into an `exports/` folder in ML-ready formats:
     - `exports/somali_english_lexicon.jsonl`: Structured Somali–English word pairs, definitions, categories, and grammatical context for NLP/LLM fine-tuning.
     - `exports/somali_speech_manifest.jsonl`: Audio file paths mapped to exact Somali text transcripts and phonetic orthography for ASR (speech-to-text) and TTS (text-to-speech) training.
     - `exports/curriculum_qa.jsonl`: Structured instruction/question-answer pairs generated from the 13 lessons and quiz modules.
   - Run the export script (or generate sample output if the local DB isn't running) and verify the JSONL formatting is valid.

4. **Generate a Comprehensive `README.md`:**
   - Write a clear, professional GitHub `README.md` tailored to my actual folder structure that highlights:
     - SomaliLingua as both an interactive Somali language learning platform (26-letter alphabet explorer with native audio, 13 progressive lessons, bilingual dictionary, automated quizzes) and an open-source, human-verified Somali text & native audio dataset for low-resource AI/NLP/speech research.
     - Exact local setup instructions (PHP, MySQL, database import).
     - How researchers and developers can run the dataset export script and use the JSONL manifests.
     - Contribution guidelines and MIT License details.

Show me a summary of every file you created or modified when finished.
