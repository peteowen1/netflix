# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

`netflix` is an R package for Netflix Top 10 viewership data. The official Excel file often lacks the current week, so `import_netflix_smart()` scrapes the missing weeks from the Tudum site. Check with `devtools::test()` and `devtools::check()`; `test-scraper.R` at the repo root is a manual smoke test that scrapes one week.

## Core Architecture

### Data Sources & Column Normalization
The package handles two data acquisition methods with different column naming conventions:
- **Excel files**: Use `cumulative_weeks_in_top_10`, `weekly_hours_viewed`
- **Scraped data**: Use `weeks_in_top_10`, `hours_viewed`

Both methods normalize to a common schema during data cleaning using `rename_with()` BEFORE type conversion in `mutate()`. This order is critical - always rename columns before attempting to convert their types.

## Key Constraints

### Data Handling Specifics
- Netflix weeks end on Sunday - use `floor_date(week_start = 7)` for alignment
- Excel downloads require `mode = "wb"` on Windows
- Column names vary between data sources - always normalize
- Numeric fields may contain commas in scraped data - use `gsub(",", "", x)`

### Web Scraping Etiquette
- Always include polite delays (`Sys.sleep(0.5)`)
- Wrap scraping in `tryCatch()` for robustness
- Use `message()` for progress updates, `warning()` for skipped items

