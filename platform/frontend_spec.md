# MASTER v0.dev PROMPT FOR EDUCODE ADAPTIVE CODING PLATFORM
## Complete Frontend with All Key Functionalities

---

## 🎯 PROJECT OVERVIEW

Create a **comprehensive, modern educational coding platform** called "EduCode" - an adaptive learning system that combines code submission, real-time execution, Bayesian Knowledge Tracing, and intelligent student performance analytics.

**Platform Purpose:** Help students learn programming through adaptive problem-solving while providing instructors with deep insights into student progress, skill mastery, and learning patterns.

---

## 🎨 DESIGN SYSTEM

### Visual Style
- **Modern & Professional:** Clean, minimalist interface with purposeful whitespace
- **Color Palette:**
  - Primary: Deep blue (#2563eb) to vibrant purple (#7c3aed) gradients
  - Secondary: Teal (#06b6d4) for accents
  - Success: Emerald green (#10b981)
  - Warning: Amber (#f59e0b)
  - Error: Rose red (#f43f5e)
  - Neutral: Slate grays (#64748b, #1e293b, #0f172a)

- **Typography:**
  - Headings: Inter or Geist Sans (bold, crisp)
  - Body: Inter or System UI (readable)
  - Code: JetBrains Mono or Fira Code (monospace with ligatures)

- **Interactive Elements:**
  - Smooth transitions (200-300ms ease-out)
  - Hover effects: Subtle scale (1.02), shadow elevation, color shifts
  - Loading states: Skeleton screens and animated spinners
  - Micro-animations: Success checkmarks, error shakes, progress fills

- **Glassmorphism & Depth:**
  - Backdrop blur on modals and cards
  - Layered shadows for depth perception
  - Border radius: 8-12px for cards, 6px for buttons

- **Dark Mode Support:**
  - Toggle in navigation
  - Smooth theme transitions
  - Optimized contrast ratios (WCAG AA)

### Responsive Design
- Desktop-first but fully responsive
- Breakpoints: Mobile (<640px), Tablet (640-1024px), Desktop (>1024px)
- Mobile: Stack panels vertically, collapsible sidebars, bottom navigation
- Touch-friendly tap targets (min 44px)

---

## 🧩 CORE PAGES & COMPONENTS

---

### 1. AUTHENTICATION PAGE (`/auth`)

**Layout:**
- Full-screen centered card with animated gradient background
- Tabs: "Login" and "Register"
- Logo and tagline at top: "EduCode - Adaptive Learning for Tomorrow's Developers"

**Login Tab:**
```
- Username/Email input (icon: User, autofocus)
- Password input (icon: Lock, show/hide toggle)
- "Remember me" checkbox
- "Forgot password?" link (right-aligned)
- Primary button: "Sign In" (full width, gradient, loading spinner on submit)
- Divider with "or"
- Social login options: GitHub, Google (icon buttons)
- Bottom link: "Don't have an account? Register"
```

**Register Tab:**
```
- Email input (icon: Mail, real-time validation)
- Username input (icon: User, check availability indicator)
- Password input (icon: Lock, strength meter below)
- Confirm password input (icon: Lock, match indicator)
- Role selector: Radio buttons (Student, Instructor) with descriptions
- Terms & conditions checkbox
- Primary button: "Create Account" (gradient, loading spinner)
- Bottom link: "Already have an account? Login"
```

**Features:**
- Real-time validation with helpful error messages
- Password strength indicator (weak/medium/strong)
- Email format validation
- Username availability check (debounced)
- Success/error toast notifications
- Auto-redirect to dashboard on success
- Loading overlay during submission
- Accessibility: ARIA labels, keyboard navigation

**Tech Stack:**
- React with TypeScript
- shadcn/ui: Tabs, Card, Input, Button, Label, Checkbox, RadioGroup, Alert
- Form validation with Zod
- Axios for API calls
- React Router for navigation

---

### 2. STUDENT DASHBOARD (`/dashboard`)

**Top Navigation Bar:**
```
Left:
  - Logo: "EduCode" with code bracket icon
  - Navigation: Dashboard | Problems | Submissions | Leaderboard

Center:
  - Global search bar (icon: Search, placeholder: "Search problems, topics...")
  - Quick filters dropdown: Difficulty, Topics, Status

Right:
  - Notifications bell (badge with count, dropdown with recent alerts)
  - Theme toggle (Sun/Moon icon, smooth transition)
  - User avatar + username (dropdown menu):
    * View Profile
    * Settings
    * Help & Feedback
    * Logout (red text, confirm modal)
```

**Main Layout: 3-Column Grid**

**Left Sidebar (25%):**

*User Card:*
```
- Avatar (large, with online status indicator)
- Username (editable on click)
- Role badge (Student/Instructor)
- Join date
- Edit profile button

Stats Grid (2x2):
  - Problems Solved: 47/150 (progress ring)
  - Success Rate: 78% (trend arrow ↑)
  - Current Streak: 12 days (fire emoji 🔥)
  - Rank: #23 (medal icon)
```

*Knowledge Components Mastery:*
```
Title: "Skill Radar"
- Collapsible list of 8-10 programming skills:
  * For Loops: Progress bar 85% (green)
  * Arrays: 62% (yellow)
  * Recursion: 45% (red)
  * Functions: 78% (green)
  * Conditionals: 92% (green)
  * Strings: 58% (yellow)
  * Sorting: 40% (red)
  * OOP Basics: 33% (red)

Color coding:
  - Green (>70%): Mastered
  - Yellow (40-70%): Learning
  - Red (<40%): Needs practice

- Each skill clickable → shows related problems
- Tooltip on hover: "Based on Bayesian Knowledge Tracing"
```

**Center Column (50%):**

*Welcome Banner:*
```
- Personalized greeting: "Welcome back, Sarah! 👋"
- Motivational message: "You're on a 12-day streak! Keep it going!"
- Daily goal progress bar: "3/5 problems solved today"
```

*Recent Submissions Table:*
```
Title: "Recent Activity" (tab selector: All | Today | This Week)

Columns:
  - Problem (name + difficulty badge)
  - Language (icon: Python/Java/C++)
  - Status (badge: Accepted=green, Wrong Answer=red, Runtime Error=orange)
  - Score (X/10 test cases)
  - Time (relative: "2 hours ago")
  - Actions (View code, Re-submit icons)

Features:
  - 10 rows, pagination at bottom
  - Row hover: Highlight and show quick actions
  - Click row: Expand inline to show code preview
  - Filter by status (dropdown)
  - Sort by: Time, Status, Score
  - "View All Submissions" button at bottom
```

*Learning Insights Card:*
```
Title: "Your Learning Journey"
- Line chart showing submission frequency over last 30 days
- Color-coded: Green (accepted), Red (failed)
- Interactive tooltips on hover
- Trend indicator: "You're submitting 20% more than last week! 📈"
```

**Right Sidebar (25%):**

*Recommended Problems:*
```
Title: "Suggested for You" (lightbulb icon)
Subtitle: "Based on your weak areas"

3-4 problem cards:
  Card structure:
    - Problem title (clickable)
    - Difficulty badge (Easy/Medium/Hard with colors)
    - Tags: Array, Loops (max 3 tags)
    - Recommendation reason: "Strengthen recursion skills"
    - Estimated time: "~15 minutes"
    - "Solve Now" button (gradient)

Carousel navigation: Left/Right arrows
Auto-rotate every 10 seconds (pausable on hover)
```

*Daily Challenge:*
```
Title: "Challenge of the Day" (trophy icon)
- Featured problem card:
  * Title + difficulty
  * Points reward: "+50 XP"
  * Time remaining: Countdown "23:45:12"
  * Completion: "1,234 solved today"
  * "Accept Challenge" button (pulsing animation)

- Completion status:
  * If solved: Checkmark, "Completed! +50 XP"
  * If in progress: "Continue" button
```

*Quick Stats:*
```
Title: "This Week"
- Problems attempted: 12
- Success rate: 75%
- Total time coding: 8h 23m
- Languages used: Python (60%), Java (30%), C++ (10%)
- Mini bar chart visualization
```

**Floating Action Button (Bottom Right):**
```
- "+" icon (primary gradient)
- On click: Quick actions menu
  * Start new problem
  * Upload code file
  * Ask for help
  * Report bug
```

**Tech Stack:**
- React with TypeScript
- shadcn/ui: Card, Table, Progress, Badge, Avatar, DropdownMenu, Tabs, Dialog
- Recharts for charts (line, bar, progress rings)
- Framer Motion for animations
- React Query for data fetching

---

### 3. CODE EDITOR / PROBLEM SOLVING PAGE (`/problem/:id`)

**Layout: Resizable Split Panel (40% | 60%)**

**LEFT PANEL - Problem Description:**

*Header:*
```
- Problem title (h2, bold)
- Difficulty badge (Easy=green, Medium=orange, Hard=red)
- Topic tags (clickable, max 5): Array, Loops, etc.
- Bookmark icon (toggle saved, with animation)
- Share icon (copy link)
- Actions: Report issue, Submit solution to discussion
```

*Tabs Navigation:*

**Tab 1: Description**
```
Sections:
  1. Problem Statement (markdown rendered, syntax highlighted)
  2. Input Format (code block style)
  3. Output Format (code block style)
  4. Constraints (list with icons)
  5. Example Test Cases (2-3 expandable cards):
     Each card:
       - "Example 1" header
       - Input: Code block (copyable)
       - Output: Code block (copyable)
       - Explanation: Text (optional, collapsible)
       - "Run this test" button (quick test)

  6. Notes / Hints (collapsible, gradient background)
```

**Tab 2: Editorial/Solution** (locked until solved or 24 hours)
```
- Approach explanation
- Optimal solution (syntax highlighted)
- Time/Space complexity analysis
- Alternative approaches (tabs)
```

**Tab 3: Submissions**
```
- User's submission history for this problem
- Table: Time, Status, Language, Runtime, Memory
- Click to view code
- Diff view between attempts
- Filter: Accepted only, Failed only
```

**Tab 4: Discussion** (placeholder)
```
- Community comments
- Ask questions
- Share solutions (after solving)
```

*Stats Footer:*
```
- Acceptance rate: 45.6%
- Total submissions: 12,345
- Your attempts: 3
- Average solve time: 23 minutes
```

**RIGHT PANEL - Code Editor:**

*Top Toolbar:*
```
Left:
  - Language selector (dropdown with icons):
    * Python 3.10
    * Java 17
    * C++ 17
    * JavaScript ES6
  - Auto-complete toggle
  - Theme toggle (Light/Dark)
  - Font size selector (12-20px, slider)

Right:
  - Reset code button (icon: RotateCcw, confirm modal)
  - Keyboard shortcuts button (shows modal with shortcuts)
  - Fullscreen toggle
```

*Code Editor Area:*
```
- Monaco Editor integration (VS Code editor)
- Features:
  * Syntax highlighting
  * Auto-completion (IntelliSense)
  * Error squiggles
  * Line numbers
  * Minimap (toggle)
  * Bracket matching
  * Multiple cursors
  * Find & replace (Cmd/Ctrl+F)
  * Code folding

- Default starter code based on language:
  * Function signature
  * Sample input/output commented
  * TODO comment

- Height: Flexible (resizable)
```

*Bottom Toolbar:*
```
Left:
  - Custom input tab (textarea for test input)
  - Sample test cases tabs (clickable to load)
  - Test case visibility toggle (show/hide expected output)

Right:
  - Run Code button (secondary, Play icon, Cmd+Enter)
  - Submit Solution button (primary gradient, Send icon, Cmd+S)
  - Auto-save indicator: "Saved 2 min ago"
```

*Output Panel (below editor, collapsible):*
```
Initially: Hidden or minimized

After Run:
  - Execution status banner (color-coded)
  - Tabs: Output, Expected Output, Diff
  - Execution stats:
    * Runtime: 0.123s
    * Memory: 2048 KB
    * Test cases: 5/10 passed
  - Test case results (expandable list):
    Each test:
      * Input (collapsible)
      * Your output
      * Expected output
      * Status (✓ or ✗)
  - Error messages (if any, syntax highlighted)
  - Suggestions: "Hint: Check array bounds"

After Submit:
  - Confetti animation if all passed ✨
  - Success modal:
    * "Congratulations! Problem Solved 🎉"
    * Stats: Runtime percentile, Memory percentile
    * XP gained: +25 XP
    * Skill updates: "Recursion +5%"
    * "Next Problem" button
    * "View Editorial" button
    * "Share on Discussion" button
```

**Keyboard Shortcuts:**
```
- Run Code: Cmd/Ctrl + Enter
- Submit: Cmd/Ctrl + S
- Save: Auto-save every 30 sec
- Find: Cmd/Ctrl + F
- Fullscreen: F11
- Toggle output: Cmd/Ctrl + `
```

**Tech Stack:**
- React with TypeScript
- Monaco Editor (@monaco-editor/react)
- shadcn/ui: ResizablePanel, Tabs, Button, Select, Dialog, Separator
- Markdown renderer (react-markdown)
- Syntax highlighter (Prism.js)
- Framer Motion for success animations

---

### 4. PROBLEMS LISTING PAGE (`/problems`)

**Top Section:**
```
- Page title: "Problems" (h1)
- Stats banner:
  * Total problems: 150
  * Solved by you: 47
  * Progress bar: 31% (47/150)
  * Difficulty breakdown: Easy (50), Medium (70), Hard (30)
```

**Filters & Search (Sticky Toolbar):**
```
Left:
  - Search bar (icon: Search, placeholder: "Search by title, tags, ID...")
  - Live search results dropdown

Right:
  - Filter dropdowns:
    * Difficulty: All | Easy | Medium | Hard
    * Status: All | Unsolved | Solved | Attempted
    * Topics: Multi-select (Arrays, Strings, DP, etc.)
    * Companies: Multi-select (Google, Microsoft, etc.)
  - Sort by: Dropdown (Title, Difficulty, Acceptance Rate, Frequency)
  - View toggle: Table view | Card view (icon toggle)
  - Reset filters button
```

**Problems Table/Grid:**

**Table View:**
```
Columns:
  - [ ] Checkbox (bulk select for custom lists)
  - Status icon (✓ solved, ⚠ attempted, ○ unsolved)
  - # ID
  - Title (bold, clickable)
  - Difficulty (badge)
  - Acceptance (percentage with mini bar)
  - Topics (tags, max 3, "+2 more" if overflow)
  - Frequency (star rating)
  - Actions (Bookmark, Share icons)

Features:
  - Hover: Highlight row, show quick preview tooltip
  - Click title: Navigate to problem page
  - Sort by clicking column headers (ascending/descending arrows)
  - Pagination: 20 per page, page selector at bottom
  - Total: "Showing 1-20 of 150"
```

**Card View (Grid 3 columns):**
```
Each card:
  - Status corner badge
  - Problem title
  - Difficulty badge + acceptance rate
  - Topic tags (wrapped)
  - Quick stats: Submissions, Success rate
  - "Solve" button
  - Bookmark icon (top right)
  - Hover: Card lift effect, show "View Details"
```

**Sidebar (Sticky):**
```
- Random problem button: "Surprise Me! 🎲"
- Study plans (pre-made problem sets):
  * 30-Day Beginner Challenge
  * Arrays Mastery (20 problems)
  * Interview Prep (50 problems)
- Create custom list button
- Your lists (if any)
```

**Tech Stack:**
- React with TypeScript
- shadcn/ui: Table, Card, Badge, Select, Checkbox, Input
- Virtualized lists for performance (react-window)
- Debounced search

---

### 5. INSTRUCTOR DASHBOARD (`/instructor`)

**Top Bar:**
```
- Course selector: Dropdown (if multiple courses)
- Date range selector: Presets (Last 7 days, 30 days, Semester, Custom)
- Refresh data button (with auto-refresh toggle)
- Export report button (PDF, CSV)
```

**Overview Cards (4-card grid):**
```
Card 1: Total Students
  - Number: 156
  - Trend: +8 this week ↑
  - Icon: Users

Card 2: Active Students (7 days)
  - Number: 142 (91%)
  - Trend: +5% ↑
  - Icon: UserCheck

Card 3: Average Success Rate
  - Number: 67%
  - Trend: +3% ↑
  - Icon: TrendingUp

Card 4: Total Submissions
  - Number: 2,341
  - Trend: +234 this week ↑
  - Icon: Code
```

**Main Layout: 2-Column**

**Left Column (60%):**

*Class Performance Heatmap:*
```
Title: "Problem Success Matrix"
- Grid table:
  * Rows: Problems (names)
  * Columns: Metrics (Attempts, Success %, Avg Time)
  * Cell colors: Green (>70%), Yellow (40-70%), Red (<40%)
- Hover: Tooltip with exact stats
- Click: Drill down to problem details
- Sortable columns
- Filter by difficulty
```

*Recent Activity Feed:*
```
Title: "Live Submissions" (auto-refresh indicator)
- Scrollable list (last 50 submissions):
  Each item:
    - Avatar + student name
    - Problem name
    - Status badge (Accepted, Failed, etc.)
    - Time (relative, e.g., "2 min ago")
    - View submission button

- Real-time updates (WebSocket or polling)
- Filter: All | Accepted | Failed
- Click: View student's code
```

**Right Column (40%):**

*Knowledge Components Breakdown:*
```
Title: "Class Skill Mastery"
- Horizontal bar chart:
  * Each bar = one KC (For Loops, Arrays, etc.)
  * Bar color = average mastery (green/yellow/red)
  * Percentage label at end
  * Bars sorted by mastery (lowest first)

- Click bar: Drill down to students struggling with that KC
- Highlight: KCs with mastery < 50% (needs attention)
```

*At-Risk Students Alert:*
```
Title: "Students Needing Attention" (alert icon)
- List of 5-10 students:
  Each card:
    - Avatar + name
    - Issue badges:
      * "Low success rate (32%)" (red badge)
      * "No activity 7 days" (orange badge)
      * "Stuck on same problem 3 days" (yellow badge)
    - Action buttons:
      * View profile
      * Send message
      * Schedule meeting

- Sort by: Urgency (most critical first)
- "View All" link to full list
```

*Top Performers Leaderboard:*
```
Title: "Star Students ⭐"
- Podium-style display:
  * 1st place (gold medal)
  * 2nd place (silver medal)
  * 3rd place (bronze medal)

- Metrics: Problems solved, Success rate, Participation
- Click: View student profile
```

**Bottom Section:**

*Problem Difficulty Analysis:*
```
Title: "Problem Statistics"
- 3 mini charts:
  1. Problems by difficulty (donut chart)
  2. Most attempted problems (bar chart, top 10)
  3. Problems with highest failure rate (table, top 5)

- Actionable insights:
  * "Problem #42 has 85% failure rate - consider adding hints"
  * "Students need more medium-level recursion problems"
```

**Tech Stack:**
- React with TypeScript
- shadcn/ui: Card, Table, Badge, Avatar, Select
- Recharts for visualizations
- WebSocket for real-time updates

---

### 6. PROBLEM CREATION PAGE (`/instructor/create-problem`)

**Layout: Multi-Step Wizard with Progress Indicator**

**Progress Bar (Top):**
```
Steps: 1. Basic Info → 2. Statement → 3. Test Cases → 4. Preview → 5. Publish
- Current step highlighted
- Completed steps: Checkmark
- Click to navigate (if validated)
```

**Step 1: Basic Information**
```
Form fields:
  - Problem title (input, required)
  - Problem ID (auto-generated, editable)
  - Difficulty (select: Easy, Medium, Hard)
  - Topic tags (multi-select checkboxes):
    * Pre-defined: Arrays, Strings, DP, etc.
    * Add custom tag (input + add button)
  - Knowledge Components (multi-select):
    * For Loops, Arrays, Recursion, etc.
    * Shows tooltip: "Used for BKT skill tracking"
  - Time limit (number input, seconds, default: 5)
  - Memory limit (number input, MB, default: 256)
  - Source (input, optional): "LeetCode #42" or "Original"

Validation:
  - Real-time errors displayed below fields
  - "Next" button disabled until valid
  - Auto-save draft (indicator)

Footer: [Cancel] [Save Draft] [Next Step →]
```

**Step 2: Problem Statement**
```
Rich text editor:
  - Markdown support
  - Toolbar: Bold, Italic, Code, Link, List, Heading
  - LaTeX support for math formulas (insert button)
  - Code block insertion (with language selector)
  - Image upload (drag & drop or browse)
  - Preview toggle (side-by-side or tab)

Sections (templates):
  1. Problem Description
     - Textarea with markdown
     - Character count
     - Readability score indicator

  2. Input Format
     - Textarea
     - Example: "First line: integer n..."

  3. Output Format
     - Textarea

  4. Constraints
     - List builder (add/remove constraints)
     - Example: "1 ≤ n ≤ 10^5"

  5. Example Test Cases (visible to students):
     - Add example button (max 3)
     - For each:
       * Input (textarea, code block style)
       * Output (textarea)
       * Explanation (textarea, optional)
       * Remove button

Live Preview Panel (Right Side):
  - Shows how problem looks to students
  - Updates in real-time as you type
  - Theme toggle (light/dark preview)

Footer: [← Back] [Save Draft] [Next Step →]
```

**Step 3: Test Cases**
```
Title: "Test Case Configuration"
Subtitle: "Create hidden test cases for auto-grading"

Test Case List (Dynamic):
  - "Add Test Case" button at top
  - Each test case card:
    * Test case number (e.g., "Test Case 5")
    * Input (textarea, monospace font, resizable)
    * Expected output (textarea, monospace)
    * Points (number input, default: 10)
    * Visibility toggle: "Hidden from students" (checkbox)
    * Validation toggle: "Use for grading" (checkbox)
    * Duplicate button (copy this test case)
    * Delete button (confirm modal)
    * Drag handle (reorder test cases)

Bulk Actions:
  - Import from file (CSV, JSON)
  - Generate random test cases (for numeric problems)
  - Validate all (run against sample solution)

Sample Test Cases Section:
  - First 2-3 test cases marked as "Sample"
  - These are shown to students
  - Different background color

Hidden Test Cases Section:
  - Used for final grading
  - Not visible to students

Test Coverage Analyzer:
  - Edge cases checklist:
    * Empty input
    * Single element
    * Maximum size
    * Negative numbers
    * Special characters
  - Coverage score: "8/10 edge cases covered ✓"

Footer: [← Back] [Save Draft] [Next Step →]
```

**Step 4: Preview**
```
Full preview of problem as students will see it:
  - Problem title, difficulty, tags
  - Problem statement (fully rendered)
  - Example test cases
  - Constraints

Test Submission:
  - "Test with sample solution" button
  - Upload your solution code
  - System runs it against test cases
  - Shows results (all should pass)

Checklist:
  - [ ] Problem statement is clear
  - [ ] At least 2 example test cases
  - [ ] At least 5 hidden test cases
  - [ ] Edge cases covered
  - [ ] Solution tested and passes

Footer: [← Back] [Save Draft] [Publish Problem →]
```

**Step 5: Publish Confirmation**
```
Success modal after publish:
  - "Problem Created Successfully! 🎉"
  - Problem ID and URL (copyable)
  - Quick actions:
    * View problem (as student)
    * Share with class
    * Create another problem
    * Back to dashboard

Email notification to students (optional):
  - "New problem available: [Title]"
```

**Tech Stack:**
- React with TypeScript
- shadcn/ui: Form, Input, Textarea, Select, Checkbox, Button, Stepper, Dialog
- React Hook Form for validation
- Markdown editor (react-md-editor)
- Drag and drop (dnd-kit)
- Code syntax highlighting (Prism.js)

---

### 7. USER PROFILE PAGE (`/profile/:username`)

**Header Section:**
```
- Cover photo (gradient or uploaded image)
- Avatar (large, centered, with edit button if own profile)
- Username (h1)
- Role badge (Student/Instructor)
- Join date: "Member since Oct 2023"
- Location (optional)
- Bio (editable textarea, max 200 chars)
- Social links: GitHub, LinkedIn (icons, if provided)
- Edit Profile button (top right, if own profile)
```

**Stats Cards (4-card grid):**
```
Card 1: Problems Solved
  - Large number: 47
  - Breakdown: Easy (25), Medium (18), Hard (4)
  - Mini donut chart

Card 2: Success Rate
  - Percentage: 78%
  - Trend arrow: ↑ 5% from last month
  - Comparison: "Above class average (65%)"

Card 3: Current Streak
  - Days: 12 🔥
  - Longest streak: 23 days
  - Motivation: "Keep it going!"

Card 4: Rank
  - Position: #23 / 156
  - Percentile: Top 15%
  - Medal icon if top 10
```

**Tabs Navigation:**

**Tab 1: Activity**
```
Section 1: Contribution Heatmap
  - Title: "Coding Activity"
  - GitHub-style heatmap (last 12 months)
  - Color intensity = submission count
  - Hover tooltip: "5 submissions on Oct 15, 2024"
  - Total submissions in period

Section 2: Recent Submissions
  - Timeline view (last 20):
    * Date dividers ("Today", "Yesterday", "Oct 15")
    * Each submission:
      - Problem name
      - Status badge
      - Language
      - Time (relative)
      - View code button

Section 3: Languages Used
  - Donut chart: Python (60%), Java (30%), C++ (10%)
  - Total lines of code: ~5,230
```

**Tab 2: Skills**
```
Section 1: Knowledge Components Radar Chart
  - Radar/spider chart with 8 axes (KCs)
  - Each axis shows mastery 0-100%
  - User's scores (filled area)
  - Class average (dotted outline, toggle)
  - Click axis: Shows related problems

Section 2: Skill Breakdown Table
  - Table: Skill | Mastery | Problems Solved | Last Practiced
  - Sort by any column
  - Color-coded mastery bars
  - "Practice" button for each skill
```

**Tab 3: Achievements**
```
Badge Gallery (grid layout):
  - Unlocked badges (colored):
    * "First Steps" (Solved first problem)
    * "Week Warrior" (7-day streak)
    * "Array Master" (Solved 20 array problems)
    * "Speed Demon" (Solved problem in <5 min)
    * "Helper" (Helped 10 students)
  
  - Locked badges (grayscale):
    * Progress bar: "15/50 problems for 'Problem Solver' badge"
    * Unlock requirements

- Click badge: Modal with details (earned date, rarity)
```

**Tab 4: Statistics**
```
Section 1: Problem Difficulty Distribution
  - Stacked bar chart: Solved vs Total by difficulty
  - Percentage completion per difficulty

Section 2: Topics Mastery
  - Horizontal bar chart: Each topic (Arrays, Strings, etc.)
  - Problems solved / Total available
  - Click to filter problems by topic

Section 3: Submission Timeline
  - Line chart: Submissions over time (last 6 months)
  - Color-coded: Accepted (green), Failed (red)
  - Toggle: Show cumulative or per-week

Section 4: Performance Metrics
  - Average time per problem
  - Average attempts before success
  - Most active day/time
  - Preferred language
```

**Right Sidebar (if viewing others' profile):**
```
- "Send Message" button
- "Follow" button (toggle)
- Followers count
- Following count
- Mutual friends (if any)
```

**Tech Stack:**
- React with TypeScript
- shadcn/ui: Tabs, Card, Avatar, Badge, Button
- Recharts (radar, donut, line charts)
- React Calendar Heatmap
- Framer Motion for badge unlocks

---

## 🎯 INTERACTIVE ELEMENTS & UX ENHANCEMENTS

### Micro-interactions
- **Button clicks:** Ripple effect, slight scale
- **Success actions:** Confetti animation, checkmark pop
- **Errors:** Shake animation, red glow
- **Loading:** Skeleton screens, pulsing placeholders
- **Drag & drop:** Ghost preview, drop zone highlights

### Notifications & Toasts
- **Position:** Top-right corner
- **Types:**
  - Success: Green with checkmark icon
  - Error: Red with X icon
  - Warning: Amber with alert icon
  - Info: Blue with info icon
- **Auto-dismiss:** 5 seconds (pausable on hover)
- **Actions:** Undo button, Close button
- **Sound:** Subtle beep on important notifications (toggle)

### Empty States
- Illustrative icons or SVGs
- Helpful messages: "No submissions yet. Start solving!"
- Primary action button
- Examples: "No bookmarks yet. Bookmark problems to save them here."

### Error States
- Friendly error messages (avoid technical jargon)
- Suggestions: "It looks like you're not connected. Check your internet."
- Retry button
- Contact support link

### Loading States
- Skeleton screens for content loading
- Progress bars for uploads/submissions
- Spinners with percentages for long operations
- Optimistic UI updates where possible

### Tooltips & Help
- Contextual tooltips on hover (delay: 500ms)
- Info icons next to complex features
- Onboarding tour for first-time users (optional)
- Keyboard shortcut hints in tooltips

### Accessibility
- **ARIA labels** on all interactive elements
- **Keyboard navigation:** Tab order, focus indicators
- **Screen reader support:** Semantic HTML, live regions
- **Contrast ratios:** WCAG AA compliance
- **Focus management:** Trap focus in modals, restore on close
- **Skip to content** link

### Performance Optimizations
- Code splitting by route
- Lazy loading images (intersection observer)
- Virtualized lists for long tables
- Debounced search inputs
- Memoized expensive components
- Service worker for offline support (optional)

---

## 🔌 API INTEGRATION POINTS

All API calls should include:
- Authorization header: `Bearer <token>`
- Error handling with user-friendly messages
- Loading states
- Retry logic for failed requests
- Caching where appropriate (React Query)

### Authentication
```
POST /api/auth/register
POST /api/auth/login
POST /api/auth/logout
POST /api/auth/refresh-token
POST /api/auth/forgot-password
POST /api/auth/reset-password
```

### User
```
GET /api/user/profile
PUT /api/user/profile
GET /api/user/stats
GET /api/user/knowledge-components
GET /api/user/submissions?limit=20&offset=0
GET /api/user/achievements
```

### Problems
```
GET /api/problems?difficulty=&topics=&status=
GET /api/problems/:id
GET /api/problems/random
GET /api/problems/recommended
POST /api/problems (instructor only)
PUT /api/problems/:id (instructor only)
DELETE /api/problems/:id (instructor only)
```

### Submissions
```
POST /api/submissions
GET /api/submissions/:id
GET /api/submissions?userId=&problemId=
POST /api/execute (run code without submitting)
```

### Instructor
```
GET /api/instructor/dashboard
GET /api/instructor/students
GET /api/instructor/performance
GET /api/instructor/knowledge-components
GET /api/instructor/at-risk-students
```

---

## 📱 RESPONSIVE DESIGN SPECIFICS

### Mobile (<640px)
- Navigation: Bottom tab bar (Home, Problems, Profile, More)
- Hamburger menu for secondary navigation
- Single column layouts
- Swipeable tabs
- Larger tap targets (min 44px)
- Code editor: Full screen mode recommended
- Tables: Card view by default

### Tablet (640-1024px)
- 2-column layouts where applicable
- Collapsible sidebars
- Responsive tables (horizontal scroll if needed)
- Touch-friendly interactions

### Desktop (>1024px)
- Full 3-column layouts
- Hover interactions enabled
- Keyboard shortcuts active
- Multi-panel code editor

---

## 🎨 COMPONENT LIBRARY

Use shadcn/ui components:
- **Layout:** Card, Separator, ResizablePanel
- **Forms:** Input, Textarea, Select, Checkbox, RadioGroup, Label, Form
- **Buttons:** Button, IconButton, Toggle
- **Navigation:** Tabs, DropdownMenu, NavigationMenu, Breadcrumb
- **Feedback:** Alert, Toast, Dialog, AlertDialog, Progress, Skeleton
- **Data Display:** Table, Badge, Avatar, Tooltip, Popover
- **Advanced:** Sheet, Command, Calendar, DatePicker

---

## 🚀 TECH STACK SUMMARY

- **Framework:** React 18+ with TypeScript
- **Routing:** React Router v6
- **UI Library:** shadcn/ui (Radix UI + Tailwind CSS)
- **Styling:** Tailwind CSS with custom theme
- **Icons:** lucide-react
- **Charts:** Recharts
- **Code Editor:** Monaco Editor (@monaco-editor/react)
- **Forms:** React Hook Form + Zod validation
- **State Management:** React Context + React Query
- **HTTP Client:** Axios
- **Animations:** Framer Motion
- **Markdown:** react-markdown
- **Syntax Highlighting:** Prism.js or highlight.js
- **Date/Time:** date-fns
- **Drag & Drop:** dnd-kit (for problem creation)

---

## 🎯 KEY FEATURES CHECKLIST

### Authentication
- [x] Login/Register with validation
- [x] JWT token management
- [x] Remember me functionality
- [x] Password strength indicator
- [x] Social login (GitHub, Google)
- [x] Forgot password flow

### Student Features
- [x] Personalized dashboard
- [x] BKT skill tracking with progress bars
- [x] Problem solving with Monaco Editor
- [x] Real-time code execution
- [x] Submission history
- [x] Recommended problems based on weak areas
- [x] Daily challenges
- [x] Achievement badges
- [x] Leaderboard
- [x] Activity heatmap
- [x] Multi-language support (Python, Java, C++)

### Instructor Features
- [x] Class analytics dashboard
- [x] Student performance heatmap
- [x] Knowledge component breakdown
- [x] At-risk student identification
- [x] Problem creation wizard
- [x] Test case management
- [x] Real-time activity feed
- [x] Export reports (PDF, CSV)

### Code Editor
- [x] Syntax highlighting
- [x] Auto-completion
- [x] Multiple languages
- [x] Theme toggle
- [x] Font size adjustment
- [x] Custom test cases
- [x] Run & submit functionality
- [x] Execution results display
- [x] Keyboard shortcuts

### UX/UI
- [x] Dark mode support
- [x] Responsive design (mobile, tablet, desktop)
- [x] Loading states (skeletons, spinners)
- [x] Error handling with friendly messages
- [x] Toast notifications
- [x] Smooth animations
- [x] Accessibility (ARIA, keyboard nav)
- [x] Empty states
- [x] Tooltips
- [x] Search & filters

---

## 🎨 DESIGN INSPIRATION

Reference these for modern, clean UI:
- **LeetCode:** Problem listing, editor layout
- **GitHub:** Contribution heatmap, profile structure
- **Vercel:** Dashboard cards, deployment UX
- **Linear:** Keyboard shortcuts, command palette
- **Stripe:** Data visualizations, gradients
- **Dribbble:** Modern card designs, glassmorphism

---

## 🏁 FINAL NOTES

This prompt is designed to be used with v0.dev or similar AI code generators. You can:
1. **Use the entire prompt** for a complete frontend
2. **Use sections individually** (e.g., just the dashboard, just the code editor)
3. **Iterate on generated code** by asking for specific tweaks
4. **Mix and match** components as needed

Remember to:
- Test on multiple screen sizes
- Add proper error boundaries
- Implement loading states everywhere
- Use TypeScript strictly for type safety
- Follow React best practices (hooks, memoization)
- Optimize bundle size (code splitting)
- Add analytics tracking (optional)

Good luck building your adaptive coding platform! 🚀