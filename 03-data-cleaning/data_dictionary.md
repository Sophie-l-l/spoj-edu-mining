# SPOJ Merged Dataset — Data Dictionary

## Dataset Overview

The merged dataset combines three data sources scraped from SPOJ:
- **Problems**: 500 classical problems with metadata
- **Submissions**: 6,377 submission records
- **Users**: 1,356 unique user profiles

Merged via inner join on `Problem_Code` and `Username`, producing one row per submission.

## Fields

### Submission Fields
| Column | Type | Description |
|--------|------|-------------|
| Submission_ID | int | Unique submission identifier |
| Date | datetime | Submission timestamp |
| Result | str | Full result string (e.g., "accepted", "wrong answer") |
| Result_Short | str | Abbreviated result (AC, WA, TLE, CE, RE) |
| Result_Category | str | Grouped category (Accepted, Wrong Answer, Time Limit, etc.) |
| is_accepted | bool | Whether the submission was accepted |
| Exec_Time | float | Execution time in seconds |
| Memory | float | Memory usage in KB |
| Language | str | Programming language used |

### Problem Fields
| Column | Type | Description |
|--------|------|-------------|
| Problem_Code | str | Unique problem identifier (e.g., "TEST", "PRIME1") |
| Quality | float | Community quality rating |
| Users | int | Number of users who attempted |
| Accuracy | float | Acceptance rate (%) |
| Implementation_difficulty | float | Rated implementation difficulty (1-20) |
| Concept_difficulty | float | Rated conceptual difficulty (1-20) |
| Time_Limit | float | Time limit in seconds |
| Memory_Limit | float | Memory limit in MB |

### User Fields
| Column | Type | Description |
|--------|------|-------------|
| World_Rank | int | Global SPOJ ranking |
| Points | float | SPOJ score points |
| Problems_Solved | int | Total submissions made |
| Solutions_Submitted | int | Total solutions submitted |
| Solved_Problem_Count | int | Distinct problems with accepted solution |

### Derived Metrics
| Column | Type | Description |
|--------|------|-------------|
| time_to_solve_min | float | Minutes between first attempt and first AC |
| attempt_count | int | Number of submissions before first AC |
| submission_intervals_sec | list | Time gaps between consecutive submissions |

## Important Distinctions

- **Problems_Solved** = total submission count (misleading name from SPOJ)
- **Solved_Problem_Count** = number of distinct problems with at least one AC
- **Result** vs **Result_Short** vs **Result_Category** = different granularity levels of the same verdict
