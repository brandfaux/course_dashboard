# Deutsch Lern-Dashboard

## Overview

This document describes the structure, data model, and JavaScript functions used in `updated sylli.html`.
The page is a self-contained HTML dashboard with gamification, course navigation, YouTube lesson playback, and progress persistence via `localStorage`.

## Main Sections

- `nav`: top navigation for switching between pages
- `page-wrap`: contains page views for `dashboard`, `courses`, `player`, `flashcards`, `vocab`, and `resources`
- `playerModal`: modal overlay for video playback and progress controls
- `toastWrap`: temporary notification container

## Data Model

### Constants

- `STORAGE_KEY`: `de_learning_dashboard`
- `ACHIEVEMENTS`: list of achievement definitions
- `XP_PER_LEVEL`: XP required per level (200)
- `COURSES`: course metadata for German I, II, III
- `A1_VIDEOS`, `A2_RAW`, `B1_RAW`: lesson lists for each course
- `SYLLABI`: derived grouped syllabus object per course, built via `groupWeeks()`

### Runtime state

The `STATE` object contains persisted app state:

- `streak`: current learning streak count
- `lastActive`: ISO day string of most recent activity
- `lastStreakDate`: ISO day string used to track streak continuity
- `xp`: accumulated experience points
- `todayVideos`: lessons completed today
- `achievements`: unlocked achievement IDs
- `activityDays`: last 30 active day IDs for the heat map
- `lastVideo`: last opened lesson video ID
- `watched`: map of lesson progress objects keyed by `videoId`

Each lesson progress object contains:
- `pct`: percent watched
- `completed`: boolean
- `resumeAt`: last watch time in seconds
- `lastSeen`: timestamp when progress was last updated

## Function Reference

### Data helpers

- `groupWeeks(data)`
  - Groups raw lesson arrays by `week`
  - Returns an array of week objects with `week`, `title`, `topics`, `videos`

- `loadState()`
  - Loads `STATE` from localStorage
  - Falls back gracefully on parse failure
  - Calls `rolloverDay()` to refresh daily data

- `saveState()`
  - Writes `STATE` back to localStorage

- `rolloverDay()`
  - Resets `todayVideos` when the calendar day changes
  - Updates `lastActive`

- `getVideoState(id)`
  - Returns progress state for a video, with defaults

- `setVideoState(id, values)`
  - Merges updates into video progress state
  - Records `lastSeen`
  - Persists state

- `computeCourseProgress(courseId)`
  - Computes total lessons, completed count, and percent complete for a course

- `getAllVideos()`
  - Returns a flat list of all lessons across all courses

- `getNextVideo(courseId)`
  - Returns the first incomplete lesson for a course

- `getMostRecentContinue()`
  - Finds the most recently started-but-not-completed lesson
  - Falls back to the first incomplete lesson if none are in progress

- `showToast(message, type)`
  - Creates a temporary toast notification
  - `type` can be `'default'`, `'success'`, or `'xp'`

- `getLevel(xp)`
  - Converts total XP into a user level

- `getLevelProgress(xp)`
  - Computes progress percentage toward the next level

- `addXP(amount)`
  - Adds XP to `STATE.xp` and persists it

- `updateStreak()`
  - Updates the daily streak based on `lastStreakDate`

- `markActivity()`
  - Adds today's date to the activity heat map history

- `unlockAchievement(id)`
  - Adds an achievement to `STATE.achievements`
  - Displays a toast when unlocked

- `checkAchievements()`
  - Evaluates achievement unlock conditions
  - Supports first lesson, 7-day streak, 10 lessons, and A1 completion

- `getWeeklyHeat()`
  - Builds the last 7-day heat map display state

### UI rendering

- `renderNav()`
  - Attaches click listeners to nav buttons
  - Switches active page

- `renderStreakPill()`
  - Updates the top badge with streak or XP

- `renderDashboard()`
  - Renders the dashboard page content
  - Shows XP, streak, video count, daily goal, activity, level meter, quick continue, courses overview, and achievements

- `renderCourses()`
  - Renders the course page including course selector and week accordions

- `switchCourse(id)`
  - Updates selected course and re-renders the courses page

- `renderCourseWeeks()`
  - Renders week cards for the selected course
  - Includes nested lesson rows and progress state

- `toggleWeek(index)`
  - Expands/collapses a week accordion

- `renderPlayerPage()`
  - Renders the player page, showing the last opened lesson or placeholder text

- `renderFlashcards()`
  - Renders the flashcards placeholder page

- `renderVocab()`
  - Renders the vocabulary placeholder page

- `renderResources()`
  - Renders the resources placeholder page

### YouTube / player workflow

- `window.onYouTubeIframeAPIReady`
  - Called by the YouTube API when it loads
  - Marks the API ready state and initializes the player if needed

- `loadLessonPlayer(videoId)`
  - Inserts the YouTube player container
  - Destroys any existing player instance
  - Creates a new `YT.Player` with autoplay and resume position
  - Starts progress tracking once ready

- `startProgressUpdate(videoId)`
  - Polls the player every 3 seconds
  - Writes current watch progress to state
  - Marks lessons complete at 90% watched

- `saveProgress(videoId)`
  - Writes the current playback time and percent to state

- `markLessonComplete(videoId)`
  - Marks the lesson as completed
  - Adds XP, streak activity, and daily progress
  - Updates the last watched video and renders all relevant pages

- `updateProgressUI(videoId)`
  - Updates visible lesson progress bars and text in the UI
  - Updates modal progress text when open

### Modal controls

- `showPage(name)`
  - Activates the requested page section
  - Calls the corresponding render function

- `openLesson(videoId, title)`
  - Opens the lesson modal
  - Sets modal title and YouTube link
  - Starts the lesson player
  - Stores the last opened lesson in state

- `closeLessonModal()`
  - Closes the player modal
  - Destroys the current YouTube player instance
  - Clears the progress interval

- `setLessonProgress(percentage)`
  - Adjusts lesson progress manually using the modal buttons
  - Updates resume position if the player is active

- `initModalButtons()`
  - Binds modal close, complete, and progress control buttons

- `init()`
  - Bootstraps the app
  - Loads state, renders navigation, dashboard, and modal button behavior
  - Initializes click-outside and escape-key modal dismissal

## Notes for future developers

- The app uses inline render templates directly in JS; a component framework is not used.
- `COURSES` and lesson lists are hard-coded in the HTML file; move them into a separate JSON/config file if you want to make content dynamic.
- The YouTube player relies on the IFrame API and will only load after the script callback fires.
- `STATE` is persisted in browser localStorage, so the experience is preserved across reloads.
- `modal-step` buttons allow manual progress setting, but the player progress also updates automatically while playing.
- `week-content` accordion panels are toggled by `toggleWeek()` using element IDs.

## File-specific hints

- The course page uses `onclick="switchCourse('...')"` in generated markup; keep these values escaped if titles contain quotes.
- The lesson rows use `data-video-id` for DOM syncing and progress updates.
- Toast messages are removed automatically after 3.2 seconds.

## Suggested improvements

- Move all data arrays into external JSON and fetch them at runtime
- Introduce a lightweight templating helper or small UI component layer for cleaner rendering
- Add fallback handling when YouTube API fails to load
- Improve `todayVideos` and streak logic to properly handle offline timezone boundaries
- Add real flashcards and vocabulary features in the placeholder pages
