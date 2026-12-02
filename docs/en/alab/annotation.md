---
layout: docs
comment: no
header: true
seotitle: Generative AI Lab | John Snow Labs
title: Manual Annotation
permalink: /docs/en/alab/annotation
key: docs-training
modify_date: "2026-11-12"
use_language_switcher: "Python-Scala"
show_nav: true
sidebar:
  nav: annotation-lab
---

<div class="h3-box" markdown="1">

Generative AI Lab is optimized to keep human experts productive, minimizing manual effort by streamlining the annotation interface. Features such as keyboard shortcuts, task auto-navigation, and visual clarity are all designed to support efficient annotation.

Generative AI Lab supports keyboard shortcuts for all types of annotations. It enables having one hand on the keyboard, one hand on the mouse, and both eyes on the screen at all times. One-click completion and automatic switching to the next task keep experts in the loop.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/annotation/labeling_page.png" style="width:100%;"/>

## Interface Overview
- **Toolbar**: Search box, undo/redo, reset, labeling settings, full screen, task comments, tags, **Instructions** and **Relations & Connected Words**.
- **Labels bar**: Displays all project-defined labels with their hotkeys.
- **Center Panel**: Shows the content of the current task. The bottom bar lets you set the number of characters per page and holds the **Prev**, **Next**, **Save**/**Update** and **Submit** buttons, with their keyboard shortcuts.
- **Right Panel**:
  - The **Annotator**, **Reviewer** and **Manager** switch for users with more than one role in the project.
  - **Annotations** tab: the annotated regions, grouped by label.
  - **Versions** tab: completions and predictions of the task.

</div><div class="h3-box" markdown="1">

## Labeling Widgets

### Completions

A completion is a list of annotations manually defined by a user for a given task. After completing annotation on a task (e.g., all entities highlighted in the text, or one or more classes is assigned to the task in the case of classification projects) user clicks on the `Save` button to save their progress or `Submit` button to submit the completion.

A submitted completion is no longer editable, and the user cannot delete it. Creating a new copy of the submitted completion is the only option to edit it. An annotator can modify or delete their completions only if completions are not submitted yet.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/annotation/save_submit_completion.gif" style="width:100%;"/>

Completions are listed in the **Versions** tab, grouped by user. Dedicated action icons on each completion let users quickly set it as ground truth (star), clone it (copy) or delete it (only for completions that are not submitted). The **Completions** header also has buttons to create a new empty completion and to open the **Comparison View**.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/annotation/completion_actions.png" style="width:100%;"/>

It is important to ensure a complete audit trail of all user actions. Generative AI Lab tracks the history and details of any deleted completions: a deleted completion stays in the **Versions** tab with its ID struck through. Hover over it to see the name of the completion creator, the date of creation, and the date of deletion.

<img class="image image__shadow image__align--center" src="/assets/images/annotation_lab/new_ui/annotation/completion_history.png" style="width:40%;"/>

#### Reviewer Completions & Cloning
Annotators can open completions submitted by a **Reviewer** and **clone** them as a starting point for further edits.  
From the **Annotations / Versions** panel, open the reviewer’s completion and click **Clone** to create an editable copy under your account.

When comparing the original and the cloned completion, the **Diff View** automatically highlights differences between the two, streamlining handoffs and collaborative review.

</div><div class="h3-box" markdown="1">

### Predictions

A prediction is a list of annotations created automatically by <bl>Spark NLP</bl> pre-trained [models](https://nlp.johnsnowlabs.com/docs/en/alab/models) or from the [rules](https://nlp.johnsnowlabs.com/docs/en/alab/rules). A project owner/manager can create predictions using the `Pre-Annotate` button from the <es>Tasks</es> page. Predictions are read-only, which means users can see the predictions but cannot modify those.

To reuse a prediction to bootstrap the annotation process, users can copy it to a new completion. This new completion bootstrapped from the prediction is editable.

<img class="image image__shadow image__align--center" src="/assets/images/annotation_lab/4.1.0/prediction.png" style="width:40%;"/>

</div><div class="h3-box" markdown="1">

### Confidence

Each predicted annotation includes a confidence score, helping users assess reliability. This score shows the confidence the model has for each of the labeled chunks it predicts. It is calculated based on the benchmarking information of the model used to pre-annotate and the score of each prediction. The confidence score is available when working on <es>Named Entity Recognition</es>, <es>Relation Extraction</es>, <es>Assertion</es>, and <es>Classification</es> projects and is also generated when using [Rules](https://nlp.johnsnowlabs.com/docs/en/alab/rules).

<img class="image image__shadow" src="/assets/images/annotation_lab/4.1.0/confidence.png" style="width:100%;"/>

On the Labeling page, when selecting the **Prediction** widget, all pre-annotations appear in the **Annotations** section with their scores.  
Using the **confidence slider**, users can filter out low-confidence **labels and relations** before editing or correcting results.  
Both **Accept Prediction** and **Add a new completion based on this prediction** apply to the set currently visible after confidence filtering.

</div><div class="h3-box" markdown="1">

### Enable Bulk Hiding of Labels
Users can hide multiple labels at once, significantly improving efficiency when working with large datasets.

The eye icon next to each label group in the **Annotations** tab hides all annotations of that label with a single click; click it again to show them. To use this feature, switch the view selector at the top of the **Annotations** tab from **Regions** to **Labels**. The eye icon next to **Sort** hides or shows all annotations at once.

![Hiding labels in bulk](/assets/images/annotation_lab/new_ui/annotation/bulk_hide_labels.gif)

### Annotations

The **Annotations** tab lists the annotations of the selected completion. Use the selector at the top of the tab to switch between two views:

<bl>Regions</bl> - Gives a list overview of all annotated chunks, with their label, text and confidence score. When you click on any annotation, it gets automatically highlighted in the labeling editor and expands to show its details (annotated text, meta, comment and **Add Relation**). We can hide, edit or remove annotations from here.

<bl>Labels</bl> - Groups the annotated chunks by label and shows the number of annotations for each label.

Annotations can be sorted using the **Sort** menu, and the trash icon deletes all regions of the completion.

<bl>Relations</bl> - Click **Relations & Connected Words** in the toolbar to list all the relations that have been created (click **Labels / Regions** to go back). When the user moves the mouse over any one relation, it is highlighted in the labeling editor.

</div><div class="h3-box" markdown="1">

### Progress Tracking

Annotator/Reviewer can see their overall work progress from within the labeling page. The status is calculated for their assigned work.

<bl>For Annotator View:</bl>

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/annotation/progress_annotator.png" style="width:40%;"/>

<bl>For Reviewer View:</bl>

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/annotation/progress_reviewer.png" style="width:40%;"/>

</div><div class="h3-box" markdown="1">

### Enhanced Comparison View for Completion Differences
Annotators and managers can easily compare two completions side-by-side. This significantly simplifies the process of identifying differences between versions as they are automatically highlighted.

**How to Use**:
- **Step 1**: Click on the **Comparison View** button.
- **Step 2**: Select the two completions you want to compare.
- **Step 3**: Click on **Show Diff**.

![GenaiImage](/assets/images/annotation_lab/6.4.0/8.gif)

The **Diff View** will then open, displaying the differences between the two completions. Annotations that differ are highlighted, with **green** indicating the annotation in base completion and **red** indicating the annotations in compared completion.

**Benefits**:
- **Efficiency and Clarity**: Automatically highlighting differences saves time and reduces the potential for human error in identifying discrepancies. Also, the visual differentiation between annotations makes it easy to understand what changes have been made.
- **Collaboration**: Facilitates better communication between annotators and project managers by clearly showing where differences occur.

This feature enhances the accuracy and efficiency of the annotation process, ensuring that all team members can easily identify and address any inconsistencies between completions.

</div><div class="h3-box" markdown="1">

## Text Annotation

### Named Entity Recognition

To extract information using NER labels, we first click on the label in the labels bar to select it or press the shortcut key assigned to it, and then, with the mouse, select the relevant part of the text. The annotated chunk is highlighted in the label color and appears in the **Annotations** tab under its label. We can easily edit the incorrect labeling by clicking on the labeled text and then selecting the new label you want to assign to this text.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/annotation/ner_annotation.gif" style="width:100%;"/>

To delete the label from the text, we first click on the text on the labeling editor and then press backspace.

#### Trim leading and ending special characters in annotated chunks

When annotating text, it is possible and probable that the annotation is not very precise and the chunks contain leading/trailing spaces and punctuation marks. By default all the leading/trailing spaces and punctuation marks are excluded from the annotated chunk. The labeling editor settings has a new configuration option that can be used to enable/disable this feature if necessary.

![trim_spaces_punctuations](/assets/images/annotation_lab/4.1.0/trimming_characters-min.gif)

</div><div class="h3-box" markdown="1">

### Assertion Labels

To add an assertion label to an extracted entity, select the assertion label and select the labeled entity (from NER) in the labeling editor. After this, the extracted entity will have two labels - one for NER and one for assertion. In the example below, the chunks <es>heart disease</es>, <es>kidney disease</es>, <es>stroke</es> etc., were extracted first using the NER label - _Symptom_ (pink color) and then the assertion label - _Absent_ (green color).

<img class="image image__shadow" src="/assets/images/annotation_lab/4.1.0/assertion.png" style="width:100%;"/>

</div><div class="h3-box" markdown="1">

### Relation Extraction

Creating relations with the Generative AI Lab is very simple. First, click on any one labeled entity, then press the <es>r</es> key (or click **Add Relation** in the expanded region) and click on the second labeled entity. The relation is drawn as an arrow between the two entities.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/annotation/relation_annotation.gif" style="width:100%;"/>

Click **Relations & Connected Words** in the toolbar to see the list of relations. Each relation shows its source and target entities and its confidence score; use the arrow button to change the direction of the relation, the eye icon to hide it, or the trash icon to delete it.

<img class="image image__shadow" src="/assets/images/annotation_lab/new_ui/annotation/relations_panel.png" style="width:100%;"/>

</div><div class="h3-box" markdown="1">

#### Cross page Annotation

Generative AI Lab supports cross-page NER annotation for <es>Text</es> projects. It means that Annotators can annotate a chunk starting at the bottom of one page and finishing on the next page. This feature is also available for <es>Relations</es>. The way to do this is to first [change the pagination settings](/docs/en/alab/import#dynamic-task-pagination) to include the tokens to be linked on the same page, then create the relation annotation between the tokens and finally go back to the original pagination settings. The annotation is presented through connectors after updating the pagination.

<img class="image image__shadow" src="/assets/images/annotation_lab/4.1.0/crosspage_annotation-min.gif" style="width:100%;"/>

</div><div class="h3-box" markdown="1">

## Visual NER Annotation

Annotating text included in image documents (e.g., scanned documents) is a common use case in many verticals but comes with several challenges. With the <es>Visual NER</es> labeling config, we aim to ease the work of annotators by allowing them to select text from an image and assign the corresponding label to it.

This feature is powered by <bl>Visual NLP</bl> library; hence a valid [Visual NLP](/docs/en/ocr) license is required to get access to it.

Here is how we can use it:

1. Upload a valid <bl>[Visual NLP](/docs/en/ocr)</bl> license. See how to do this [here](/docs/en/alab/byol).
2. Create a new project, specify a name for your project, add team members if necessary, and from the list of predefined templates (Default Project Configs) choose `Visual NER Labeling` under **IMAGE** content type.
3. Update the configuration if necessary. This might be useful if you want to use other labels than the default ones. Click the `Save Config` button. While saving the project, a confirmation dialog is displayed to ask if you want to deploy the OCR pipeline. Select `Yes` from the confirmation dialog.
4. Import the tasks you want to annotate (images or PDF documents).
5. Start annotating text on top of the image by clicking on the text tokens, or by drawing bounding boxes on top of chunks or image areas.
6. Export annotations in your preferred format.

The entire process is illustrated below:

<img class="image image__shadow" src="/assets/images/annotation_lab/4.1.0/visual_ner-min.gif" style="width:100%;"/>

</div><div class="h3-box" markdown="1">

## Redesigned Annotation Interface for NER Projects
The annotation widget interface has been streamlined for Text and Visual NER project types. This update focuses on enhancing clarity, reducing visual clutter, and improving overall usability, without altering the core workflow. All previously available data remains intact in the exported JSON, even if not shown in the UI. 

**Cleaner interface layout**
- Removed redundant or non-essential data from the annotation view.
- Grouped the Meta section visually to distinguish it clearly and associate the delete button specifically with metadata entries.
- Default confidence scores display (1.00) with green highlighting.
- Hover functionality on labeled text reveals text ID.

![Regions view of the Annotations tab](/assets/images/annotation_lab/new_ui/annotation/regions_view.png)

## Support for multi-page PDF documents

When a valid Visual NLP license is available, Generative AI Lab offers support for multi-page PDF annotation. We can import, annotate, and export multi-page PDF files easily.

Users have two options for importing a new PDF file into the Visual NER project:

1. Import PDF file from local storage.
2. Add a link to the PDF file in the file attribute.

<img class="image image__shadow" src="/assets/images/annotation_lab/4.1.0/import_pdf_from_link.png" style="width:100%;"/>

After import, the task becomes available on the <es>Tasks</es> Page. The title of the new task is the name of the imported file. On the labeling page, the PDF viewer has pagination support so that annotators can annotate on the PDF document one page at a time.

Users can also jump to a specific page in multi-page task, instead of passing through all pages to reach a target section of a PDF document.

<img class="image image__shadow" src="https://user-images.githubusercontent.com/26042994/203706994-ebb86f14-0a9c-4633-a4c9-8873ae613acb.gif" style="width:100%;"/>

</div><div class="h3-box" markdown="1">

### Support for multiple OCR servers

Just like for [Preannotation](/docs/en/alab/preannotation) servers, Generative AI Lab supports deployment of multiple OCR servers. If a user has uploaded a [Visual NLP](/docs/en/ocr) license, <es>OCR inference</es> is enabled.

To work on a Visual NER project, users have to deploy at least one OCR server. Any OCR server can perform preannotation. To select the OCR server, users need to go to the <es>Import</es> page, click on the OCR Server button on the top-right corner and from the popup, choose one of the available OCR servers. If no suitable OCR server is present, you can create a new server by selecting the `Create Server` option and then clicking on the `Deploy` button.

<img class="image image__shadow" src="/assets/images/annotation_lab/4.1.0/ocr_server-min.gif" style="width:100%;"/>

</div>