---
title: "Communicating Findings"
---

# {{ site.title }}

*A one-page research report. See [Paradata](paradata.md) for methodological choices, issues, and implications, and [Practice Exercises](exercises.md) for skill-building logs.*

<section id="question" class="section-block" markdown="1">

## 1. Research Question

I have noticed that the architecture of the various buildings that make up the Carleton University campus is not uniform; some buildings look to have similar external architecture while others do not, and in some places, the internal architecture of one part of a building differs significantly from that of another part of the same building. This is largely due to different buildings being constructed at different points in time, and some buildings undergoing renovations, but I am particularly interested in what time periods the buildings were built/renovated and how they relate to their architecture. In concept, this is not too dissimilar to how Classical Greek structures are dated using their architectural style (Doric, Ionic, Corinthian).

As such, my question of interest was this: "In in a similar vein to classical Greek architecture, is it possible to categorize the architecture of Carleton University's buildings into distinct architectural periods?"

I originally had the idea of evaluating both the external *and* internal architecture of buildings around Carleton campus, as well as practicing some material archaeology by identifying the specific materials used in the construction of said buildings. As time went on, however, I decided to reel back this scope creep and focus on external architecture (and also ditch the material archaeology idea, since for that I would likely need documents that would not be accessible to an undergrad such as myself).

</section>

<section id="strategy" class="section-block" markdown="1">

## 2. Data Collection Strategy & Tool

Explain how you designed and built your collection strategy/tool (stored in [`tools/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/tools)).

* **Source / target:** ...
* **Tool built:** ...
* **Collection rules / scope:** ...

</section>

<section id="data" class="section-block" markdown="1">

## 3. Data Collection & Transformation

Describe the raw data collected ([`data/raw/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/data/raw)) and how your transformation workflow ([`scripts/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/scripts)) produced [`_data/findings_summary.csv`]({{ site.github.repository_url }}/blob/{{ site.github.source.branch | default: 'main' }}/_data/findings_summary.csv).

This is the raw data that I've collected:


</section>

<section id="findings" class="section-block" markdown="1">

## 4. Findings

Communicate your findings in this section. 

You might also wish to create a table summarizing your findings; the table below is generated automatically from `_data/findings_summary.csv` which you can modify as appropriate. If you don't want the table, delete its html from `index.md`:

<table>
  <thead>
    <tr>
      <th>Current Style</th>
      <th>Count</th>
      <th>Key Observation</th>
    </tr>
  </thead>
  <tbody>
    {% for row in site.data.findings_summary %}
    <tr>
      <td>{{ row.style }}</td>
      <td>{{ row.count }}</td>
      <td>{{ row.observation }}</td>
    </tr>
    {% endfor %}
  </tbody>
</table>

[Figure A: Descriptives of 37 campus buildings with regards to purpose.]({{ '/assets/images/DescriptivesPurpose.PNG' | relative_url }})

[Figure B: Descriptives of 37 campus buildings with regards to architectural style.]({{ '/assets/images/DescriptivesStyle.PNG' | relative_url }})

[Figure C: Histogram plot of campus buildings; *x*-axis indicates year of finished construction, *y*-axis indicates number of buildings of a particular style.]({{ '/assets/images/Hist_Constructed_and_Style.png' | relative_url }})

[Figure D: Histogram plot of campus buildings; *x*-axis indicates year of last work done (i.e. construction or renovation), *y*-axis indicates number of buildings of a particular style.]({{ '/assets/images/Hist_Worked_and_Style.png' | relative_url }})

[File: Full PDF of analysis in regards to architectural styles.]({{ '/assets/images/ArchitectureStyleAnalysis.pdf' | relative_url }})

<!-- To add a chart uploaded to assets/images/, uncomment and update the filename:
![Chart description]({{ '/assets/images/my-chart.png' | relative_url }})
-->

</section>

<!-- To add a 3d model on any of the .md pages, copy and paste this line (uncommented of course) where you want it:

{% include model-viewer.html
   file="your_model_file.glb"
   alt="3D scan of a human thoracic vertebra (T5 or T6)"
   caption="Figure 1: Interactive 3D mesh of human thoracic vertebra T5/T6 (drag to rotate, scroll to zoom)." %}

-->
