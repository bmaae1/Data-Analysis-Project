## `README.md`  *(repo guide for students)*

# Overview of Data Science Practice – Group Project

Welcome to your group’s repository for the **MA7441 Overview of Data Science Practice** module.

This repository will capture your **weekly progress**, **data**, **documentation**, and **outputs**.  
It is based on a template maintained at [leicester-ods-2025/ods-2025-template](https://github.com/leicester-ods-2025/ods-2025-template).



## Folder Structure

| Folder / File | Purpose |
|----------------|----------|
| `_metadata.yml` | Common YAML settings used by all QMD files |
| `index.qmd` | Main project hub (links to weekly outputs) |
| `week2_analysis.qmd` | Week 2 scaffold – start working here |
| `data/raw/` | Original datasets (read-only) |
| `data/processed/` | Cleaned datasets saved after wrangling |
| `docs/` | Additional documentation, notes, screenshots |
| `outputs/` | Rendered HTML reports |
| `.gitignore` | Excludes irrelevant files from version control |



## Weekly Workflow

1. Work inside your week’s `.qmd` file.  
2. Save any supporting datasets or figures in the appropriate subfolders.  
3. Render your report to `outputs/weekN_report.html`.  
4. Push commits with clear messages (e.g., `week2: completed EDA`).



## Updating from Template (Upstream)

If your instructor releases updates to the template (e.g., new week files):

```bash
git fetch upstream
git merge upstream/main
