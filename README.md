# 🎌 Anime Suggestion Generator

A sleek, dark-themed Java Swing desktop companion designed to curate personal anime feeds directly from the **MyAnimeList API (Jikan v4)**. 

What makes this project unique is its entirely vanilla implementation. Instead of leaning on bulky third-party JSON parsers or heavyweight windowing toolkits, it handles UI transitions, text parsing, multi-page web streaming, and caching completely natively. It stays fast, self-contained, and highly portable.

---

## ✨ Features Crafted Inside

* **Intelligent Query & Fallback Engine:** Type generic descriptors like `Isekai`, `Action`, or `Fantasy`, and the engine maps them directly onto official MAL category indices. Type anything else, and it instantly rewrites the query architecture to run a comprehensive keyword text search across the database.
* **Granular Multi-Dimensional Filters:** Refine your discoveries via a custom layout overlay that filters across multiple points:
  * **Temporal Tracking:** Look up seasonal anime releases dating up to **2026**.
  * **Media Formatting:** Separate your feed by TV Series, Movies, OVAs, ONAs, Specials, or Music Videos.
  * **Geographical Heuristics:** The engine scans studio and metadata strings to flag if a title originates from Japan, China (*Donghua*), or South Korea (*Manhwa* adaptations).
* **Smooth Asynchronous GUI Lifecycle:** No UI freezing. Utilizing multi-threaded `SwingWorker` routines, connection strings fetch image URLs, stream visual data, and dynamically rescale cover art in the background—ensuring scroll layouts and button events remain perfectly fluid.
* **Humanized Social Metrics:** Ditches flat, technical rankings for a more readable experience, translating numeric popularity scores into conversational benchmarks like *"Legendary — everyone knows this one"* or *"Somewhat known"*.
* **Local Identity Storage:** A secure onboarding system featuring local text-based file persistence (`user_data.txt`). Includes input sanitization to validate structural formatting, matching password credentials, and account duplication protections.

---

## 🛠️ The Architecture & Blueprint

The architecture divides visual presentation cleanly from data ingestion across a unified standard Java package (`animesuggestiongenerator`):
├── MainApp.java        # Safely boots up UI states on the Event Dispatch Thread (EDT)
├── AppGui.java         # Dictates the modern theme layout, views, and asynchronous image scalers
├── AnimeEngine.java    # The logic core; processes custom string-slices to isolate API payloads
├── WebConnector.java   # Manages HTTP configurations, User-Agent proxies, and API polite timeouts
├── FilterMaker.java    # Evaluates active filter matrices against parsed text chunks
└── UserManager.java    # Handles local file I/O operations for profile validation
### 🎨 The Palette Blueprint
The application features a dark-mode theme to prioritize visual cover art:
* **Deep Space Background:** RGB `15, 15, 25`
* **Card & Dialog Panels:** RGB `25, 25, 40`
* **Cyber Blue Accent:** RGB `99, 179, 237`
* **Sakura Pink Accent:** RGB `236, 100, 135`

---

## 🚀 Getting Started

### Prerequisites
Make sure your workstation has **JDK 8** (or a higher release) installed and mapped into your environment terminal variables.

### Build & Compilation Sequence

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/AnimeSuggestionGenerator.git](https://github.com/YOUR_USERNAME/AnimeSuggestionGenerator.git)
   cd AnimeSuggestionGenerator
Compile the source package:
Compile the classes out into an isolated target distribution directory (bin):

Bash
javac -d bin animesuggestiongenerator/*.java
Launch the app:

Bash
java -cp bin animesuggestiongenerator.MainApp
🛑 API Politeness & Rate Management
To remain respectful of public API rate parameters and completely eliminate 429 Too Many Requests code blocks, WebConnector implements an internal 700ms thread sleep interval when shifting across multi-page web data streams.
