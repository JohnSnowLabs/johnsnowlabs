---
layout: docs
header: true
seotitle: Release Notes  | Terminology Server | John Snow Labs
title: Terminology Server Release Notes
permalink: /docs/en/terminology_server/release/latest_release
key: docs-term-server
modify_date: "2026-12-08"
show_nav: true
sidebar:
    nav: term-server
---

<div class="h3-box" markdown="1">

## Terminology Server v4.0.2 Release Notes

<p style="text-align:center;" markdown="1">Release date: {{ page.modify_date | date: '%m-%d-%Y' }}</p>

Terminology Server v4.0.2 makes search results more relevant and complete, adds new ways to send documents to Document Search, and makes cloud deployments easier and more reliable. This release changes some search defaults, so read [Before you upgrade](#before-you-upgrade) below.

## Highlights

* **Cleaner search results:** each concept now appears once, with its other names listed as synonyms, so you get more distinct codes for the same top-k.
* **More complete context search:** each code system you search now returns the full number of results you asked for.
* **Better Document Search coverage:** more candidate codes are considered for each entity found in a document.
* **Base64 document upload:** send documents to Document Search as base64-encoded data.
* **New deployment templates:** AWS CloudFormation and Azure Resource Manager templates.

## New features

### One result per concept in search

A concept can have several names (synonyms). Before, each name could come back as its own result, which used up top-k slots and returned fewer distinct codes than you asked for.

`/api/search` and `/api/search_by_context` now take a `unique_concepts` option, which is **on by default**. Each concept appears once, under its best-matching name, and its other matching names are listed in a new `synonyms` field. The top-k limit now counts distinct concepts.

To get the previous behaviour, with one row per name, send `"unique_concepts": false`.

### Base64 input for Document Search

A new endpoint, `POST /api/document/document-search-task-base64`, accepts a document as a base64 data URL (`data_url`) together with a `file_name`. It works like the existing asynchronous Document Search: it returns a `task_id`, which you use to fetch results when processing finishes. This also makes it easier to send documents through the MCP server, and we have added MCP examples for Document Search.

### Assertion status in Document Search results

Document Search results in the web interface now show the assertion status for each finding (for example, present, absent or possible), so you can tell confirmed findings from negated or uncertain ones.

### Easier document review

In the document viewer, highlights now follow your result filters, and the item you select stays selected while you move around the document.

### Redesigned Hierarchy viewer

The Hierarchy viewer in Term-to-Code Search has a new, cleaner design. A concept's ancestry is now shown as a left-to-right tree with clear connecting lines, and the full path opens already expanded. Hover over any node to expand or collapse its branch, or to start a new search for that concept code with one click.

## Improvements

* **Context search returns the full top-k for each code system.** Before, `/api/search_by_context` split top-k across the code systems you searched, so it could return fewer results than asked for, and one code system could crowd out another. Each code system now gets its own top-k, the same as `/api/search`.
* **Document Search considers 5 candidate codes per entity, up from 2.** Correct codes that rank third to fifth are no longer missed. In our testing, coverage rose from 23 to 30 of 40 terms.
* **Context matching ignores case.** `/api/search_by_context` now finds the text chunk in the context whatever its capitalisation.
* **Faster repeated searches.** Search results are now cached in smaller pieces, so repeated and overlapping queries return faster.


</div>

<div class="prev_ver h3-box" markdown="1">

## Versions

</div>


<ul class="pagination pagination_big">
  <li class="active"><a href="release_note_v4_0_2">v4.0.2</a></li>
  <li><a href="release_note_v4_0_1">v4.0.1</a></li>
  <li><a href="release_note_v4">v4</a></li>
  <li><a href="release_note_v3">v3</a></li>
  <li><a href="release_note_v2">v2</a></li>
  <li><a href="release_note_v1">v1</a></li>
</ul>
