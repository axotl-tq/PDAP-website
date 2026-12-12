---
title: "Paradata & Methodological Reflection"
permalink: /paradata/
---

# Paradata: Choices, Issues, and Implications

This document records the decisions, obstacles, and consequences across every stage of the project.

---

## 1. Defining the Question
* **Choices made:** How and why you narrowed or reframed your initial idea.
  - I already had experience with how architectural styles are used in archaeology, thanks to courses on Roman and Greek civilization that I had taken in previous semesters.
  -  Initially wanted to include both external and internal architectures, but ended up deciding to analyze external architectures only.
* **Issues encountered:** Ambiguities, scope creep, or conceptual challenges.
  - Not every year was so exact; some construction dates were given as ranges between two years, for example, which further complicated data collection.
  - Architectural styles can be broad with their definitions at times, which made it difficult determining what style certain buildings were most evocative of.
* **Implications:** What your framing leaves *out*, and how it shapes what can be claimed.
  - The framing I ended up with leaves out much information about the *internal* architecture, as well as the exact materials the buildings are made from (due to my narrowing of my initial idea and reeling in my initial scope creep).
## 2. Designing & Building the Collection Strategy / Tool
* **Choices made:** Why this tool/instrument/platform instead of alternatives.
  - Although not completely used in the data collection and analysis, photos I took myself served as building reference photos.
  - Years of buildings finishing construction and/or renovation can be used to date buildings and are generally easier to come by than exact dates.
  - Used photos found online as references for architectural styles when a building's style wasn't explicitly mentioned anywhere I could look.
  - Microsoft Excel was used to record the data into several sheets.
  - Jamovi (which I had originally used for statistics in psychology courses) was used to perform analysis on the data.
* **Issues encountered:** Rate limits, UI changes, schema mismatches, ethical/privacy constraints.
  - Uploading photos I took myself to my PDAP repository was a very tedious process.
  - Considered using aerial photos sourced from the National Air Photo Library (courtesy of [EODMS](https://www.eodms-sgdot.nrcan-rncan.gc.ca/index-en.html)), but the newest date I could find photos for was November 4th, 1968.
  - Tried creating several binomial networks involving buildings and associated data (i.e. year constructed, architectural style), but none in particular demonstrated clear trends in the data.
* **Implications:** What biases or blind spots the tool introduces into the dataset.
  - Jamovi is a statistical analysis software, and thus deals primarily with numerical data; I am unsure how one would make Jamovi able to draw comparisons and/or correlations between two sets of nominal data.

## 3. Collecting & Transforming the Data
* **Choices made:** Cleaning rules (missing values, deduplication, categorization, encodings).
  - Cleaned up the data a few times by removing certain buildings from my scope (i.e. the old Parking Garage near Pigiarvik, which I decided to remove due to it being demolished).
* **Issues encountered:** Malformed records, edge cases, lost precision during transformation.
  - The density overlays of the Jamovi-generated histograms don't look particularly good for some measures due to the spread-out nature of their relevant datapoints.
  - There were no sources for the exact year of Nideyinan's most recent renovation, so I had to rely on an estimate based on my professor's memory.
  - Some buildings have characteristics of two different architectural styles (i.e. Teraanga Commons, with the old parts being brutalist and the newer parts being postmodern), but due to Jamovi's limitations, I had to pick one or the other for such edge cases.
* **Implications:** How transformation decisions alter counts, distributions, or interpretation.
  - Having all the buildings, their years of finished construction and last work done, and their architectural styles all in one spreadsheet does not make certain relationships immediately obvious to one who's looking at the raw data.

## 4. Communicating Findings on a One-Page Website
* **Choices made:** Visual hierarchy, what was included vs. omitted for clarity, accessibility choices.
  - I decided to exclude the descriptives in regards to the purposes of each building (academic, residence, etc.), as I felt it wasn't the most interesting part of the analysis or particularly relevant to it.
  - I couldn't help myself to not include a PDF of the descriptives analysis for buildings and architectural style, in case any readers wanted a more thorough look into my analysis.
* **Issues encountered:** Layout, Jekyll/Markdown rendering, or GitHub Pages deployment challenges.
  - Jekyll formatting was a little tricky to replicate at first, but I eventually got it down.
  - Having to wait for the Github Pages deployment to complete after a commit was kind of tedious (and kind of still is).
  - I was extremely anxious on whether or not I was uploading everything relevant to both this website's repository and my dedicated PDAP repository.
* **Implications:** How presentation choices steer reader takeaways (and potential oversimplifications).
  - My inclusion of the two histograms was very intentional, as to me at least, they are very clearly show patterns in the architectural history of Carleton campus, i.e. the early dominance of modernism and brutalism transitioning to the International Style, then finally to postmodernism, and most recent construction/renovation works being done in the style of postmodernism.

