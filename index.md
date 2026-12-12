---
title: "Communicating Findings"
---

# {{ site.title }}

<!--
*A one-page research report. See [Paradata](paradata.md) for methodological choices, issues, and implications, and [Practice Exercises](exercises.md) for skill-building logs.*
-->

<section id="question" class="section-block" markdown="1">

## 1. Research Question

I have noticed that the architecture of the various buildings that make up the Carleton University campus is not uniform; some buildings look to have similar external architecture while others do not, and in some places, the internal architecture of one part of a building differs significantly from that of another part of the same building. This is largely due to different buildings being constructed at different points in time, and some buildings undergoing renovations, but I am particularly interested in what time periods the buildings were built/renovated and how they relate to their architecture. In concept, this is not too dissimilar to how Classical Greek structures are dated using their architectural style (Doric, Ionic, Corinthian).

As such, my question of interest was this: "In in a similar vein to classical Greek architecture, is it possible to categorize the architecture of Carleton University's buildings into distinct architectural periods?"

I originally had the idea of evaluating both the external *and* internal architecture of buildings around Carleton campus, as well as practicing some material archaeology by identifying the specific materials used in the construction of said buildings. As time went on, however, I decided to reel back this scope creep and focus on external architecture (and also ditch the material archaeology idea, since for that I would likely need documents that would not be accessible to an undergrad such as myself). I had also considered using aerial photos of the Carleton campus area to help me determine the exact years that certain buildings were constructed, but much to my dismay, there are no relevant aerial photos taken later than November 4th, 1968.

</section>

<section id="strategy" class="section-block" markdown="1">

## 2. Data Collection Strategy & Tool

<!--
Explain how you designed and built your collection strategy/tool (stored in [`tools/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/tools)).
-->

* **Source / target:** [Carleton Calendar of Milestones](https://www3.carleton.ca/calendars/archives/grad/9798/general/Calendar_of_Milestones.htm), [Construction U](https://web.archive.org/web/20150429142326/https://arc.library.carleton.ca/exhibits/construction-u) (accessed by means of archive.org), various third-party websites ([Capital Modern](https://www.capitalmodern.ca/modern-places/complex/carleton-university/), architect firms that were hired by Carleton for construction projects, etc.)
* **Tool built:** An Excel spreadsheet spanning multiple sheets; I used Excel in particular due to my familiarity with the software.
* **Collection rules / scope:** Obtain years when campus buildings finished construction or were first opened. Additionally, obtain years when additional work was done on said buildings (expansions, renovations, etc.), and do my best to determine each building's architectural style.

</section>

<section id="data" class="section-block" markdown="1">

## 3. Data Collection & Transformation

<!--
Describe the raw data collected ([`data/raw/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/data/raw)) and how your transformation workflow ([`scripts/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/scripts)) produced [`_data/findings_summary.csv`]({{ site.github.repository_url }}/blob/{{ site.github.source.branch | default: 'main' }}/_data/findings_summary.csv).
-->

This is the raw data that I've collected:
[Figure A: My raw data, encompassing 37 different campus buildings.]({{ '/assets/images/RawDataScreenshot.PNG' | relative_url }})

The campus buildings have four measurements each:
- the year they first finished construction,
- the most recent year they had work done (i.e. expansion, renovation),
- their purpose, i.e. academics, residence, other (maintainence, administration),
- and their current architectural style.

Speaking of architectural styles, I identified four distinct architectural styles among the 37 buildings:
- Modernism
- Brutalism
- International Style
- Postmodernism

</section>

<section id="findings" class="section-block" markdown="1">

## 4. Findings

<!--
Communicate your findings in this section.
-->

Below are some screenshots of my analysis of the raw data; analysis was performed with Jamovi, an open-source software used for statistical analysis.

[Figure B: Descriptives of 37 campus buildings with regards to architectural style.]({{ '/assets/images/DescriptivesStyle.PNG' | relative_url }})

[Figure C: Histogram plot of campus buildings; *x*-axis indicates year of finished construction, *y*-axis indicates number of buildings of a particular style.]({{ '/assets/images/Hist_Constructed_and_Style.png' | relative_url }})

[Figure D: Histogram plot of campus buildings; *x*-axis indicates year of last work done (i.e. construction or renovation), *y*-axis indicates number of buildings of a particular style.]({{ '/assets/images/Hist_Worked_and_Style.png' | relative_url }})

[File: Full PDF of analysis in regards to architectural styles.]({{ '/assets/images/ArchitectureStyleAnalysis.pdf' | relative_url }})

<!-- To add a chart uploaded to assets/images/, uncomment and update the filename:
![Chart description]({{ '/assets/images/my-chart.png' | relative_url }})
-->

### What I Found to be Significant

In Figure B, you can see that most of the modernist and brutalist buildings were constructed around similar times; recalling data from Figure A, the majority of modernist buildings on campus were constructed between 1960–1966 (mean = 1963), while the majority of brutalist buildings were constructed between 1963–1971 (mean = 1967). However, the histograms of International Style and postmodernism in Figure B are spread much more thin in comparison, but some details can still be made out; most postmodern campus buildings were first constructed after 1990, and campus buildings of the International Style seem to dominate the period between the dominant periods of brutalism and postmodernism, with most buildings of the style being built prior to 2010.

Another small detail in Figure B is a pair of older campus buildings being of the postmodern style; this is because those buildings had been renovated significantly since their initial construction, and I had recorded each building's *current* architectural style.

In Figure C, there appears to be a different pattern: the density plots of modernism and brutalism are now spread thin, suggesting that the ages of these buildings means that they've been subject to recent renovations and/or extensions. Furthermore, the histogram for postmodernism looks to be more consolidated compared to in Figure B, which makes sense; recent constructions and renovations would naturally follow a more contemporary architectural philosophy, such as postmodernism. Also, the International Style is just as spread out across the years as it was in Figure B.

With that analysis, I present...

### The Architectural Periods of Carleton University

1. **Modernist-Brutalist Period** (1958–1972): Carleton campus rapidly expanded with new buildings during this time; most buildings built during this period are evocative of modernism (peaking around 1963) and later brutalism (peaking around 1967). Examples: Mackenzie Building, Pigiarvik.
2. **International Style Period** (1972–1995): Construction projects on campus have since slowed down; most buildings built and renovated during this period were done so in the International Style. Examples: Dunton Tower, Minto CASE.
3. **Postmodern Period** (1995–Present): Construction, expansion and renovation projects on campus during this period are defined by postmodernism; a couple of older buildings, like Teraanga Commons, were renovated in this style. Examples: Nicol Building, Rideau House.

</section>

<!-- To add a 3d model on any of the .md pages, copy and paste this line (uncommented of course) where you want it:
{% include model-viewer.html
   file="your_model_file.glb"
   alt="3D scan of a human thoracic vertebra (T5 or T6)"
   caption="Figure 1: Interactive 3D mesh of human thoracic vertebra T5/T6 (drag to rotate, scroll to zoom)." %}
-->

