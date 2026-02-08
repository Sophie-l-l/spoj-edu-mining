# SPOJ Educational Data Mining

An educational data mining project analyzing programming learner behavior on the SPOJ online judge platform. The project scrapes, cleans, and analyzes submission data to study how programming language choice affects problem-solving efficiency, error patterns, and learning trajectories.

## Project Timeline

### Phase 1: Scope & Design (Week 1)
- Defined research questions and methodology
- Designed system architecture for data pipeline
- Selected SPOJ classical problems as data source (500 problems, ~6,000+ submissions)

### Phase 2: Data Acquisition (Weeks 2-3)
**Notebooks**: `01-data-acquisition/`
- Built web scrapers for SPOJ using BeautifulSoup + Requests
- Scraped 500 classical problems with metadata (difficulty, tags, time/memory limits)
- Collected 6,377 submissions with results, execution time, memory, language
- Scraped user profile statistics (rank, problems solved, etc.)
- Used `ThreadPoolExecutor` for concurrent fetching

### Phase 3: Data Integration & Cleaning (Weeks 3-4)
**Notebooks**: `02-data-integration/`, `03-data-cleaning/`
- Merged three datasets (problems, submissions, users) into unified schema
- Validated column relationships (one-to-one vs many-to-one)
- Standardized result categories (AC, WA, TLE, CE, RE, etc.)
- Parsed execution time/memory into numeric values
- Removed redundant columns (51 -> 29 essential columns)
- Created data dictionary documenting all fields

### Phase 4: Analysis (Weeks 4-8)
**Notebooks**: `04-analysis/`

#### Error Pattern Analysis
- Analyzed submission failure modes (wrong answer, TLE, compilation error, runtime error)
- Tracked per-user-problem attempt sequences
- Computed effort-reward metrics (attempts before first AC)
- Identified problem-level difficulty patterns

#### Language Efficiency Analysis
- Compared execution time and memory usage across languages (C++, Java, Python, C)
- Kruskal-Wallis test for cross-language comparison
- Mann-Whitney U test with Cliff's delta effect sizes
- Bootstrap confidence intervals (2,000 resamples, 95% CI)
- Category-based analysis (Graphs, Strings, DP, Math, Greedy, Data Structures)
- TLE rate and near-time-limit analysis per language

#### Time-to-Solve Analysis
- Measured duration between first attempt and first accepted submission
- Mixed-effects linear regression modeling
- IQR-based outlier removal per language-problem group
- Per-problem-language normalized solve time summaries

## Results

Aggregated results (anonymized, no user-level data) are in `05-results/`:

| File | Description |
|------|-------------|
| `lang_stats.csv` | Language-level solve time statistics |
| `language_solve_time_stats.csv` | Per-language normalized solve times |
| `problem_language_solve_times.csv` | Per-problem-language solve time breakdown |
| `summary_threads_with_intervals.csv` | Submission interval statistics by language |
| `summary_cleaned_threads_with_intervals.csv` | Cleaned submission interval summary |
| `error_mapping_full.csv` | Error taxonomy: surface errors, cognitive causes, Bloom's levels |

## Platform Design

`platform/` contains the specification for **EduCode**, an adaptive coding education platform that uses the mined data to:
- Track learner mastery via Bayesian Knowledge Tracing (40+ programming concepts)
- Classify errors into cognitive causes (knowledge gap, misconception, mental typo)
- Detect learner frustration/confusion from behavioral signals
- Recommend problems based on current skill level

## Tech Stack

- **Scraping**: Python, BeautifulSoup, Requests, ThreadPoolExecutor
- **Data Processing**: pandas, NumPy
- **Statistical Analysis**: SciPy (Kruskal-Wallis, Mann-Whitney U), statsmodels (mixed-effects regression)
- **Visualization**: matplotlib, seaborn

## Data Privacy

Raw data containing usernames has been excluded from this repository. All published results are aggregated statistics with no individually identifiable information. Notebook output cells containing user-level data have been cleared.

## Repository Structure

```
01-data-acquisition/        Web scraping code for SPOJ
02-data-integration/        Dataset merging (problems + submissions + users)
03-data-cleaning/           Data validation and column standardization
04-analysis/                Statistical analysis notebooks
05-results/                 Aggregated results (anonymized)
platform/                   EduCode adaptive learning platform spec
```
