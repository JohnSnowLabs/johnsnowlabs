---
layout: docs
comment: no
header: true
seotitle: Generative AI Lab | John Snow Labs
title: Productivity
permalink: /docs/en/alab/productivity
key: docs-training
modify_date: "2026-11-12"
use_language_switcher: "Python-Scala"
show_nav: true
sidebar:
  nav: annotation-lab
---

<style>
bl {
  font-weight: 400;
}

es {
  font-weight: 400;
  font-style: italic;
}
</style>

## Analytics Charts

By default, the Analytics page is disabled for every project because computing the analytical charts is a resource-intensive task and might temporarily influence the responsiveness of the application, especially when triggered in parallel with other training/preannotation jobs. However, users can file a request to enable the Analytics page, which can be approved by any [admin user](/docs/en/alab/user_management#user-groups).

When the Analytics page of a project is opened for the first time, the message **Analytics Dashboard Not Enabled for This Project** is displayed. Click **Send Request** to ask an admin to enable it.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/productivity/analytics_not_enabled.png" alt="Analytics dashboard not enabled" style="width:100%;"/>

The request is published in **Settings > Request Center**, on the **Analytics** tab, visible to any <es>admin</es> user. Pending requests can be approved from the **Pending** tab; approved projects are listed on the **Granted** tab, where access can also be revoked. Once the <es>admin</es> user approves the request, any team member can access the Analytics page.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/productivity/request_center_analytics.png" alt="Request Center - Permission for Analytics" style="width:100%;"/>

The Analytics charts don't automatically reflect the changes made by the annotators (like creating tasks, adding new completions, etc.). Use the refresh button in the top-right corner of the Analytics page to update the charts; a message is displayed while the charts are being refreshed.

The Analytics section of a project has four pages, available in the left navigation under **Analytics**: **Overview**, **Labels & Data Quality**, **Team Productivity** and **Inter-Annotator Agreement**. Most charts have a download button to export the data used for the chart.

> **Note:** In evaluation projects with multiple rating questions, analytics aggregate results **per question** so teams can compare models or responses across individual criteria (e.g., accuracy, coherence, safety) without additional setup.

### Overview

The **Overview** page shows the key metrics of the project at the top: **Total Tasks** (and how many were added in the last 30 days), **Completion Rate**, **Reviewed Rate** and **Total Completions** (with the number of starred and draft completions; use the period selector to filter by time). Below the metrics, three tabs summarize the project. The following blog post explains how to [Improve Annotation Quality using Task Analytics in the Generative AI Lab](https://www.johnsnowlabs.com/improving-annotation-quality-using-analytics-in-the-annotation-lab/).

**Task Summary** shows the **Tasks By Status** chart (distribution of tasks across statuses) and the **Progress Summary** chart (number of assigned tasks according to status, for each annotator).

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/productivity/analytics_overview.png" alt="Analytics Overview - Task Summary" style="width:100%;"/>

**Productivity** shows the **Submitted Completions Over Time** chart (timeline of task submissions by annotator) and the **Average Task Length** chart (average number of tokens across tasks by annotator).

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/productivity/analytics_overview_productivity.png" alt="Analytics Overview - Productivity" style="width:100%;"/>

**Inter-Annotator Agreement** shows a quick comparison between two annotators for the selected entity type (see [Inter-Annotator Agreement](#inter-annotator-agreement-iaa) below).

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/productivity/analytics_overview_iaa.png" alt="Analytics Overview - Inter-Annotator Agreement" style="width:100%;"/>

### Labels & Data Quality

The **Labels & Data Quality** page has two tabs. Use the **Choose Entity Type** selector to pick the type of annotations to analyze (for example NER).

**Label Frequency** includes the following charts:
- **Total Label Frequency Across Ground Truth Completions**: total number of occurrences of each label.
- **Average Label Frequency Per Completion**: average number of occurrences of each label in a completion.
- **Label Frequency Across Teams**: total number of times a label was annotated by each team member.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/productivity/analytics_label_frequency.png" alt="Label Frequency charts" style="width:100%;"/>

**Label Variability** includes the following charts:
- **Total Vs Distinct Values By Label Across Completions**: total vs distinct count of the values annotated with each label.
- **Average Number Of Tokens By Label**.
- **Numeric Values**: number of label occurrences that include numeric values.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/productivity/analytics_label_variability.png" alt="Label Variability charts" style="width:100%;"/>

### Team Productivity

The **Team Productivity** page has three tabs. The following blog post explains how to [Keep Track of Your Team Productivity in the Generative AI Lab](https://www.johnsnowlabs.com/keep-track-of-your-team-productivity-in-the-annotation-lab/).

**Completions** includes the **Total Vs Ground Truth Completions** chart (total completions vs ground truth completions for each annotator), the **Submitted Completions Over Time** chart and the **Completion Trend Over Time** chart (total and new completions over time).

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/productivity/analytics_team_completions.png" alt="Team Productivity - Completions" style="width:100%;"/>

**Review** includes the **Average Tokens For Submitted/Reviewed Tasks**, **Average Reviews Per Annotator**, **Submitted Vs. Reviewed Tasks Ratio** and **Total Tokens Across Submitted/Reviewed Tasks** charts.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/productivity/analytics_team_review.png" alt="Team Productivity - Review" style="width:100%;"/>

**Time Metrics** includes the **Average Time Spent On A Task**, **Average Edit Time Spent On One Task** and **Average Number Of Edits Per Tasks** charts. Use the **Unit** selector to change the time unit.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/productivity/analytics_team_time.png" alt="Team Productivity - Time Metrics" style="width:100%;"/>

### Inter-Annotator Agreement (IAA)

Inter-Annotator Agreement (IAA) charts allow teams to compare annotations produced by <es>Annotators</es>, <es>Reviewers</es>, or <es>Managers</es>.  
IAA is available for **NER projects — including those that use HTML content** — so rich-text/HTML labeling workflows benefit from the same agreement metrics as plain-text projects.

Inter Annotator Agreement charts can be used by <es>Annotators</es>, <es>Reviewers</es>, and <es>Managers</es> for identifying contradictions or disagreements within the starred completions (Ground Truth). When multiple annotators work on same tasks, IAA charts are handy to measure how well the annotations created by different annotators align. IAA charts can also be used to identify outliers in the labeled data or to compare manual annotations with model predictions.

> **Note:** Only the <es>Submitted</es> and <es>starred (Ground Truth)</es> completions are used to render these charts.

The following blog post explains how your team can [Reach Consensus Faster by Using IAA Charts in the Generative AI Lab](https://www.johnsnowlabs.com/reach-consensus-faster-by-using-iaa-charts-in-the-annotation-lab/).

The **Inter-Annotator Agreement** page has two tabs.

**IAA Overview**: choose two annotators and an entity type to compare using the selectors at the top. The tab includes:
- **Overall IAA Between Annotators On All Common Tasks**: high-level agreement and disagreement percentages.
- **Annotators Comparison (By Chunks)**: agreement across label categories.
- **IAA Between Annotators On All Common Tasks**: detailed breakdown of agreement and disagreement instances (task ID, chunk, label assigned by each annotator, agreement and context).
- **Prediction Vs Ground Truth**: entity-level comparison between an annotator and the pre-annotation model.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/productivity/analytics_iaa_overview.png" alt="IAA Overview" style="width:100%;"/>

**Chunk Level Analysis** includes:
- **All Chunks Extracted By** an annotator: complete list of extracted chunks with their label and context.
- **Chunks Extracted By** an annotator: frequency of each chunk and label.
- **Extracted Text Chunks Grouped By** label: how many times each annotator annotated a chunk with the selected label.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/productivity/analytics_iaa_chunks.png" alt="Chunk Level Analysis" style="width:100%;"/>

## Download data used for charts

The data used for a chart can be downloaded as a CSV file using the download button in the top-right corner of the chart. The download calls the API endpoint `/api/projects/{project_name}/charts/{chart_type}/download_csv`.

## Annotation Instructions for Labels
Admin users can add annotation instructions to labels directly from the `Customize Labels` page during project setup.

To add annotation instructions to a label, follow these steps:
 - Navigate to the `Customize Labels` section, where all your project’s labels are listed.
 - Click on the `Edit` icon next to the label for which you want to add instructions. This action will take you to the `Edit Label` page.
 - Enter the guidelines under the `Label Instructions` field.
 - Click on `Save Label` to store the instructions.
 - Click on `Save Config` to save the configuration.

![670image](/assets/images/annotation_lab/6.7.0/10.gif)

Once annotation instructions are added, they can be viewed from the labeling page in the widget area on the right side. Users can enable or disable the annotation guidelines through the `Annotation Guidelines` toggle. To view the guidelines, the label must first be activated by clicking on it, which will display the label under the `Annotation Guideline` section. Clicking on the label text will then reveal the annotation instructions for that label. 

![670image](/assets/images/annotation_lab/6.7.0/11.gif)

Users with the Project Manager role can edit and delete annotation guidelines directly from the labeling page. However, users with the Annotator and Reviewer roles can only view the guidelines and do not have permission to edit or delete them. 

Remove the annotation instructions from the labeling page: 

![670image](/assets/images/annotation_lab/6.7.0/12.gif)

Edit the annotation instructions from the Labeling page: 

![670image](/assets/images/annotation_lab/6.7.0/13.gif)

When multiple labels are selected, the guidelines for each label can be viewed one at a time by clicking on the corresponding label text.

![670image](/assets/images/annotation_lab/6.7.0/14.gif)

Annotation guidelines can also be downloaded in JSON format by clicking on the Download icon from the Customize Labels page.

![670image](/assets/images/annotation_lab/6.7.0/15.png)

Additionally, annotation guidelines are available for Assertion Labels as well. 

![670image](/assets/images/annotation_lab/6.7.0/16.gif)

