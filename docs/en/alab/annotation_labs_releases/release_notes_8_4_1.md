---
layout: docs
header: true
seotitle: Generative AI Lab | John Snow Labs
title: Generative AI Lab 8.4.1
permalink: /docs/en/alab/annotation_labs_releases/release_notes_8_4_1
key: docs-licensed-release-notes
modify_date: 2026-12-08
show_nav: true
sidebar:
    nav: annotation-lab
---

<div class="h3-box" markdown="1">



**Generative AI Lab 8.4.1** is a maintenance release focused on refining the redesigned user interface introduced in version 8.4, improving task management and assignment workflows, and strengthening platform reliability.

This release introduces updated bulk task assignment logic, additional validation controls, and revised project filtering options. It also addresses issues affecting application navigation, task filtering, team management, DICOM exports, model discovery, assertion training, and license credit consumption.

Additional security updates address identified vulnerabilities, while interface refinements improve consistency and usability across the redesigned application.

## Improvements

### Improved Bulk Task Assignment and Validation

**What's Improved**

The bulk task assignment workflow has been refined to provide more predictable task distribution, clearer visibility into annotator workloads, and improved validation of assignment parameters.

The updated assignment logic ensures that task counts are applied individually to each selected annotator and that tasks are distributed according to the annotator selection order. Additional validation controls help prevent invalid assignment configurations.

**Technical Details**

- **Per-Annotator Task Count**: In Equal Distribution mode, the specified task count represents the number of tasks assigned to each selected annotator rather than the total number of tasks distributed across the team.
- **Sequential Assignment Priority**: Tasks are assigned according to the annotator selection order. When insufficient unassigned tasks are available, the first selected annotator receives their requested allocation before assignment proceeds to the next annotator.
- **Total Workload Tracking**: Project-level assignment totals account for both existing and additional task assignments for each selected annotator.
- **Common Tasks for IAA**: Shared tasks for Inter-Annotator Agreement are selected from the tasks assigned in the current bulk assignment.
- **Common Task Count Validation**: The number of common tasks for IAA must be lower than the total task count.
- **Duplicate Annotator Prevention**: Previously selected annotators are excluded from subsequent annotator selection dropdowns.
- **Required Annotator Selection**: A validation message is displayed when users attempt to assign tasks without selecting at least one annotator.

**User Benefits**

- **Predictable Task Distribution**: Project managers have greater control over how tasks are allocated across annotation teams.
- **Improved Workload Management**: Assignment totals account for existing workloads, supporting more informed distribution decisions.
- **More Reliable IAA Configuration**: Additional validation helps prevent invalid common task assignments.
- **Reduced Assignment Errors**: Duplicate annotator selection and incomplete assignment configurations are prevented.

### Updated Project Type Filters

The category filters on the Projects page have been updated to better reflect the available project types and supported annotation workflows.

The unused Medical Coding, Detection, Summarization, Segmentation, and Transcription filters have been removed. Three new filters, Audio, Video, and Image, have been added to improve project discovery based on content type.

These changes simplify project navigation and make it easier to locate multimedia annotation projects.

### Security Updates and CVE Remediation

Security scanning and vulnerability remediation have been performed to address identified security issues and strengthen platform security.


## Bug Fixes

### Redesigned Interface & Navigation
- **Projects Navigation and Breadcrumb Functionality**

  Users could not return to the Projects page through the main navigation or breadcrumbs after opening a project. Navigation functionality has been restored, allowing users to return to the Projects page directly.

- **Incomplete Team Member List**

  The Team Setup page displayed only the first five team members, preventing users from viewing additional members. All project team members are now accessible through the team management interface.

- **Incorrect Settings Page Descriptions**

  Page descriptions did not update when switching between Settings tabs. Each tab now displays the description corresponding to its functionality.

- **Incorrect Interface Text and Page Descriptions**

  Inconsistent wording, formatting, and page descriptions across the redesigned interface have been corrected, including the Add Prompt, Project Details, Training and Active Learning, Test Suite creation, and NER template selection pages.

- **Incorrect Upload Action on the Online Models Page**

  The Online Models page incorrectly displayed an Upload button intended for local model management. The redundant action has been removed.

- **Missing Save Button on Smaller Screens**

  The Save button on the Test Suite creation page could become inaccessible on smaller screens. The responsive layout has been corrected to keep the action accessible.

### Task Management & Assignment
- **Task Filters Not Working Correctly**

  Filtering tasks by assignee, reviewer, and other available fields did not work, while status-based filters remained functional. All available task filters now operate as expected.

- **Non-Team Members Included in Bulk Task Assignment**

  Bulk task assignment could incorrectly assign tasks to users who were not members of the project team. Assignment is now restricted to eligible project team members.

- **Task Count Ignored During Bulk Assignment**

  Annotators could be assigned all available tasks instead of the number specified in the Task Count field. Bulk assignment now respects the configured task count.

- **Common Tasks for IAA Not Assigned**

  Shared tasks for Inter-Annotator Agreement could not be assigned to selected annotators during bulk assignment. Common task assignment now works as expected.

- **Error During Manual Task Assignment**

  Specifying individual task counts for annotators could redirect users to a "Something Went Wrong" error page. Manual task count assignment now completes successfully.

### DICOM Projects & Export
- **DICOM Files Missing from Project Exports**

  Exporting a DICOM project could produce an archive containing only PNG representations, without the corresponding DICOM files. Project exports now include both DICOM and PNG files, preserving the original medical imaging format alongside its visual representation.

*<center>Note: This correction applies to newly created DICOM projects. Existing DICOM projects are not affected by this change.</center>*

- **DICOM Files Missing from Sample Task Exports**

  Exporting sample tasks from DICOM projects included only PNG files. Sample task export packages now include both the corresponding DICOM and PNG files.

### Models Hub & Medical Terminologies
- **Missing ner_onto_100 Model and Playground Deployment Failure**

  The ner_onto_100 model was unavailable on the Online Models page and could not be deployed to the Playground. The model is now listed correctly and can be deployed successfully.

- **Medical Terminology Pagination Reset After Server Download**

  Downloading or re-downloading the Terminology Server could reset the number of displayed terminologies without updating the selected pagination value. The page no longer reloads unnecessarily during these operations, preserving the selected pagination settings.

- **Models Hub Filter Popup Closed Prematurely**

  Closing the Tags dropdown within the Models Hub Filters menu could also close the entire filter popup, preventing users from applying their selected filters. The filter popup now remains open when the Tags dropdown is closed.

### Training, Pre-Annotation & Licensing
- **Assertion Model Training Failure**

  Assertion model training could fail during execution after an NER model had been trained. Assertion models can now be trained successfully and used for pre-annotation.

- **Pre-Annotate Button Hidden When Tasks Are Selected**

  The Pre-Annotate button could disappear after selecting tasks when a Terminology Server was deployed. The button now remains accessible, allowing users to initiate pre-annotation for selected tasks.

- **Excessive License Credit Consumption by Multiple Terminology Server Workers**

  Running multiple Terminology Server workers could result in additional license credit consumption. License session tracking has been corrected so that multiple workers do not generate separate session entries for the same operation under a Universal License.

---
## Versions

</div>

{%- include docs-annotation-pagination.html -%}