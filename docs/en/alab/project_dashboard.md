---
layout: docs
comment: no
header: true
seotitle: Generative AI Lab | John Snow Labs
title: Dashboard
permalink: /docs/en/alab/project_dashboard
key: docs-training
modify_date: "2026-11-11"
use_language_switcher: "Python-Scala"
show_nav: true
sidebar:
  nav: annotation-lab
---

When logging in to the Generative AI Lab, the user sees the main `Projects` dashboard. Each project is shown as a card with its name, project type (for example *Text Project*, *De-id Project*, *DICOM Project*), description, team members, number of tasks, creation date and any assigned group, so users can quickly identify the projects they need to work on without opening the project. The actions menu (**⋮**) on each card gives quick access to project-level operations.

The toolbar at the top of the dashboard holds the **Search Projects** box, the **Filters** and **Sort** menus, and the **Assign Groups**, **Import** and **New Project** buttons.

### Filter projects

Click **Filters** to narrow the list of projects:

- **Groups** shows only the projects assigned to the selected group.
- **Projects** filters projects by owner: **All Projects** (projects created by the current user plus those shared with them), **My Projects** (created by the current user) or **Shared With Me** (created by other users and shared with the current user). The number of matching projects is shown next to each option.

![Projects dashboard Filters menu](/assets/images/annotation_lab/new_ui/dashboard/dashboard_filters.png "lit_shadow")

### Sort projects

Click **Sort** to order the projects **By Date** or **By Project Name**. When sorting by date, click the order toggle (for example **Oldest First**) to switch between ascending and descending order. A dot on the **Sort** button indicates that a custom sort order is applied.

![Projects dashboard Sort menu](/assets/images/annotation_lab/new_ui/dashboard/dashboard_sort.png "lit_shadow")

### Search projects

Type in **Search Projects** to find projects by name. Search works together with the selected filters and sort order, which keeps the dashboard efficient even when working with a large number of projects.

![Filtering and searching projects on the dashboard](/assets/images/annotation_lab/new_ui/dashboard/dashboard_filter_search.gif "lit_shadow")

Use the **Show** selector at the bottom of the page to change how many projects are displayed per page, and the page navigation to move between pages.
