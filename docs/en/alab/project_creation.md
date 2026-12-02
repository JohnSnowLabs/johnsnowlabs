---
layout: docs
comment: no
header: true
seotitle: Generative AI Lab | John Snow Labs
title: Project Creation
permalink: /docs/en/alab/project_creation
key: docs-training
modify_date: "2026-11-11"
use_language_switcher: "Python-Scala"
show_nav: true
sidebar:
    nav: annotation-lab
---
<div class="main-docs" markdown="1"><div class="h3-box" markdown="1">

## New project 

Every project in Generative AI Lab should have the following information:
- a unique name and a short description;
- a team of annotators, reviewers and a manager who will collaborate on the project;
- a configuration which specifies the type of annotations that will be created.

You can create a new project using the dedicated wizard, which guides you through each step of the project creation and configuration process: **Project Description**, **Team** and **Configuration**. Those steps are illustrated below.

</div><div class="h3-box" markdown="1">

### Project Description

To open the project creation wizard, click **+ New Project** on the `Projects` dashboard, then provide the following information:
- **Title**: a unique name for the project;
- **Tasks**: the order in which tasks are served to annotators and reviewers, **Random** or **Sequential**. Use the **Tasks Title Editing** toggle next to it to allow or prevent editing of task titles;
- **Description**: a short description that helps users quickly grasp the main purpose of the project. It appears on the project card on the `Projects` dashboard;
- **Instructions**: annotation guidelines that help annotators and reviewers produce high-quality annotations.

Click **Create and Next** to create the project and continue to the **Team** step.

![Project Description step of the New Project wizard](/assets/images/annotation_lab/new_ui/project_creation/project_description.png "lit_shadow")


> **NOTE:** Reserved words cannot be used as project names. Keywords such as `count`, `permission` or `name` are not accepted; if you use one, the error *Cannot use reserved names. Please try another.* is shown and the project is not created.

![Error shown when a reserved word is used as project name](/assets/images/annotation_lab/new_ui/project_creation/reserved_project_name.gif "lit_shadow")

</div><div class="h3-box" markdown="1">

### Adding Team Members

When working in teams, projects can be shared with other team members.

The user who creates a project is called a `Project Owner`. He/she has complete visibility and ownership of the project for its entire lifecycle. If the `Project Owner` is removed from the user database, then all his/her projects are transfered to a new project owner. The `Project Owner` can edit the project configuration, can import/export tasks, can create a project team that will work on his project and can access project analytics.

When defining the project team, a project owner has access to three distinct roles: `Annotator`, `Reviewer`, and `Manager`. These are very useful for most of the workflows that our users follow.

- An `Annotator` is able to see the tasks which have been assigned to him or her and can create annotations on the documents.
- The `Reviewer` is able to see the work of the annotators and approve it or reject in case he finds issues that need to be solved.
- The `Manager` is able to see the work of the `Annotators` and of the `Reviewers` and he can assign tasks to team members. This is useful for eliminating work overlap and for a better management of the work load.

The **Team** step opens automatically after the project is created. You can also reach it at any time from the project's left-side menu: **Setup > Team Setup**.

To add users to the project team, start typing in the **Search Team Members** box. The matching users are shown as cards: select one or more users, choose one or more roles under **Assign Roles** (**Annotator**, **Reviewer**, **Manager**) and click **Add To Team**. The **Team Definition** panel on the right explains each role.

![Adding team members to a project](/assets/images/annotation_lab/new_ui/project_creation/add_team_members.gif "lit_shadow")

Once members are added, the right panel lists the team under **Your team contains the following users**, with each member's **Priority**, **Member Name** and **Member Role**. Use the search box above the list to find a member, and the menu (**⋮**) on each row to update or remove that member. The **priority** is used for CONLL export and can be changed by dragging users up or down the list with the handle on the left of each row. Click **Next** to continue to the **Configuration** step.

> **NOTE:** The priority assigned for users in the `Add Team Member` page is taken into account by the Model Training script for differentiating among the available ground truth completions (when more than one is available for a task) in view of choosing the higer priority completion which will be used for model training. Learn more [here](/docs/en/alab/training_configurations#selection-of-completions).

</div><div class="h3-box" markdown="1">

### Project Configuration

The Project Configuration itself is a multi-step process. The wizard guides you through each step: **Content Type**, **Annotation Definition**, **Resource Re-Use**, **Label Customization** and **Advanced**. A **Preview Window** on the right shows the resulting labels applied to a sample task, so you can check the configuration as you build it. Click **Save Config** to save your changes and **Next** to move to the following step. See [Project Configuration](/docs/en/alab/project_configuration) for details on each step.

![Project configuration wizard steps](/assets/images/annotation_lab/new_ui/project_creation/project_configuration_wizard.gif "lit_shadow")

</div><div class="h3-box" markdown="1">

## Clone
You can create a copy of a project using the **Clone Project** option in the menu (**⋮**) of each project card on the `Projects` dashboard. The cloned project is easy to identify because its name contains the `cloned` suffix. Use **Clone Status** in the same menu to follow the progress of a clone operation.

The project card menu also gives access to **Project Settings**, **Export Project** and **Delete**.

![Project card menu with Clone Project and Export Project options](/assets/images/annotation_lab/new_ui/project_creation/project_card_menu.png "lit_shadow")
  
</div><div class="h3-box" markdown="1">

## Export  

Projects can be exported using the **Export Project** option in the menu (**⋮**) of each project card. All project-related items such as tasks, project configuration, project members, task assignments, and comments are included in the export file.

> **NOTE:**  Project export does not contain the model trained in the project as models are independent and not attached to a particular project.

</div><div class="h3-box" markdown="1">

## Import  

A project can be imported from the `Projects` dashboard by clicking **Import > Start Importing** and uploading the project zip archive in the upload dialog box. Use **Import > My Imports** to check the status of your imports. When the project is imported back to Generative AI Lab, all elements of the original project configuration will be included in the new copy. 

</div><div class="h3-box" markdown="1">

## Project Grouping

As the number of projects can grow significantly over time, Generative AI Lab allows project grouping for easier management and organization. A project owner can assign a group to one or several of their projects. Each group has a color, and once a project is assigned to a group, the group name appears as a colored tag on the project card. At any time, a project can be removed from one group and added to another.

To assign projects to a group:
1. Click **Assign Groups** on the `Projects` dashboard. A checkbox appears on each project card.
2. Select the projects to group and click **Assign (n)**.
3. Choose an existing group from the **Groups** list, or click **Add More** to create a new one: enter a **Group Name**, pick a **Group Color** with the color picker or from the **Most Used** swatches, and click **Save Group**.

![Creating a group and assigning a project to it](/assets/images/annotation_lab/new_ui/project_creation/project_groups.gif "lit_shadow")

To see only the projects in a group, open **Filters** and select the group in the **Groups** list. You can type in the list to search for a group by name.

![Filtering projects by group](/assets/images/annotation_lab/new_ui/project_creation/project_group_filter.png "lit_shadow")

</div></div>