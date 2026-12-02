---
layout: docs
comment: no
header: true
seotitle: Generative AI Lab | John Snow Labs
title: Section Based Annotations  
permalink: /docs/en/alab/section_based_annotations
key: docs-training
modify_date: "2026-11-12"
use_language_switcher: "Python-Scala"
show_nav: true
sidebar:
    nav: annotation-lab
---

## Section-Based Annotation for Advanced NLP Tasks

Section-Based Annotation (SBA) provides an efficient strategy for managing both manual and automated text annotation across long or complex documents. It enables users to split tasks into smaller, meaningful sections — at the level of sentences, paragraphs, or pages — and focus annotation efforts on only the parts of a document that matter for the project’s goals.

This approach improves control and clarity for annotators while optimizing how large language models (LLMs) and deep learning (DL) models process data. Users can define **relevant sections** using a combination of:
- Specific keywords found in the text,
- Regular expressions (regex) that match desired patterns, or
- Classifiers trained to recognize particular section types.

By combining these methods, only the sections most likely to yield valuable insights are selected for annotation.  
Key benefits include:
- **Streamlined and targeted annotation:** ignore irrelevant content to save time.  
- **Improved model performance:** limit context sent to DL or LLM models, increasing speed and reducing cost.  
- **Customizable taxonomies:** assign distinct labels or choices to each section for more precise pre-annotation and training.

Relevant sections can be automatically identified during task import or adjusted later by annotators directly within their completions.  
Focusing annotation and model input on relevant sections not only enhances accuracy but also minimizes noise, speeds up predictions, and optimizes resource usage.

Section-based workflows also improve **Named Entity Recognition (NER)** precision by associating relevant labels with specific text sections, reducing false positives and ensuring higher-quality results. For **classification** tasks, users can classify text at the sentence, paragraph, or page level — offering fine-grained flexibility suited to different document types.

During **model training**, only annotations from relevant sections are used, which significantly reduces training time and computational load. Similarly, **pre-annotation** steps using models, prompts, or rules operate only within those relevant sections, producing faster and more accurate outcomes.

Overall, Section-Based Annotation helps teams focus on the most meaningful content, streamline their workflows, and train better models with less effort — driving higher productivity and more precise results across NLP projects.


## NLP Tasks compatible with Section-Based Annotation

Generative AI Lab offers Section-Based Annotation features for the following tasks:

1. **Named Entity Recognition (NER):**
NER tasks involving text can now be partitioned into sections using bespoke rules, facilitating an efficient examination and annotation of only the pertinent sections. 

2. **Text Classification:**
With the introduction of Section-Based Annotation, tasks can now be divided into relevant sections, and each section can be independently classified, eliminating the limitations of classifying the entire task as a whole.

3. **Combined NER and Classification:**
Generative AI Lab's versatility enables it to support project configurations combining NER and assertion labeling, with classification or relation extraction. Users can now identify relevant sections within the project and carry out classification as well as NER and relation labeling within each section. Specific taxonomies can be defined for each such section that offers more control over the annotation targets.

4. **Visual NER:**
Section-Based Annotation is now available for Visual NER projects, specifically designed for image-based tasks. This feature is particularly beneficial when dealing with lengthy PDFs that are divided into sections by page. Users have the ability to specify the specific pages that are relevant to their needs.
With Section-Based Annotation, Generative AI Lab offers a more granular approach to annotation and analysis, allowing users to focus on specific sections and achieve more accurate and efficient results.

![Types of SBA 1](/assets/images/annotation_lab/5.1.0/1.gif)

## Task Splitting 

Task splitting is configured in the **Annotation Definition** step of the project configuration (**Setup > Configuration**), right after the **Content Type** step. Users can opt for annotating the entire task by choosing the **Entire Document** card, or annotating only the relevant sections by choosing the **Relevant Sections** card. Selecting **Relevant Sections** displays the options to split the document (1), the table of section rules (2) and the names of additional sections (3).
Three methods are available for splitting your tasks:

**Split by Page:**
In text projects, a page is delineated by a specific character count. Users will find a dropdown menu featuring the same two default options as seen in the annotation screen for identifying a page: 1800 and 3600 characters. For Visual NER projects, a page represents a single page in the PDF document or an image. The page boundaries are automatically established, eliminating the need for further user inputs.

**Split by Paragraph:**
Text tasks can be divided into paragraphs by using a dynamic regex such as "\n". Custom regex expressions are also supported and can be defined to adapt the task splitting to the particularities of your documents. 

**Split by Sentence:**
This selection enables users to partition text documents into individual sentences, using single or multiple delimiters. The full-stop sign '.' is the default delimiter used to identify sentence boundaries. Since a sentence may end with various delimiters. users have the flexibility to include multiple delimiters for sentence segmentation.

![Relevant Sections: splitting and section rules](/assets/images/annotation_lab/new_ui/section_based/relevant_sections_rules.gif "lit_shadow")

**IMPORTANT REMARKS:**
- The Split by Paragraph and Split by Sentence options are not applicable for Visual NER projects.
- Section Based annotations cannot be enabled for pre-existing projects with annotated tasks or any project with tasks already in progress. 

  ![visNER-split-docs](/assets/images/annotation_lab/5.1.0/3.png)

## What Makes a Section Relevant?

After enabling the "Relevant Sections" feature and selecting a method to split documents into smaller parts (either by page, paragraph, or sentence), users can proceed to **define the rules** for identifying the relevant sections they want to work on. Only the sections that match the added section rules will be considered relevant. 

Each section has a name that can be linked to the taxonomy elements (NER, assertion, or classification labels) that apply to that specific section. As such, all taxonomy elements that do not apply to section A, for instance, will be hidden on the annotation screen when section A is active or selected, making it easier for human users to check pre-annotations or define new annotations. 
Four types of rules can be combined to identify relevant sections:

### Index-Based Rules
The section index refers to the crt. number of a section in the ordered list of sections created for a task. Index values are positive or negative integers, and can be specified in various formats. For example, you can define a sequence of integers such as 4, 5, 9 for the fourth, fifth and ninth sections, a range of values such as 1-10 to include all values from 1 to 10 or a negative value -1 to denote the last section in the task. 

### Keyword-Based Rules
Keywords can be used to mark a section as relevant. Each keyword can be a single word or a phrase consisting of alphanumeric characters. Multiple keywords can be used by separating them with commas (","). All sections containing the specified (list of) keywords will be considered relevant. 

### Regex-Based Rules:
Regex (regular expressions) can also be used to identify relevant sections. If a match is found within the document based on the provided regex, the corresponding page, paragraph, or sentence will be considered relevant.

### Classifier-Based Rules:
Identification of relevant sections can also be done using pre-trained classifier models. Users can select one classifier from the available ones (downloaded or trained within Generative AI Lab) and pick the classes considered relevant for the current project. Those will be associated to a section name. Multiple relevant sections can be created with the same classifier. Please note that only one classifier can be used for section classification as part of one project. Saving this rule will deploy a classifier server, which can be viewed on the Cluster page. Licensed classifiers require a free valid license to run, and the deployment of a classifier is subject to the availability of server capacity.

To add a rule, click **ADD NEW RULE**, enter the **Section Name**, pick the rule type in **Section Rules** (**Section Index**, **Including Keywords**, **Including Regex** or **Classified by**) and fill in **Define Rules**. Click **Save Section** to save the rules (see the animation above).

### Merge Consecutive Sections for Simplified Workflows:
Successive sections with the same name can be merged into one section. This feature is available by checking the corresponding option below the section definition widget. This simplifies the annotation process by grouping together neighboring sections with the same name for which the same taxonomy applies. 



**IMPORTANT REMARKS:**

For Visual NER projects, the rules for defining relevant sections are limited to index, keywords, and regex.

![visNER_section_rulse](/assets/images/annotation_lab/5.1.0/6.gif)

## Section Specific Taxonomies
The section-based annotation options provide users with the flexibility to customize and configure the labels and choices that are displayed in specific sections. This setup can be conveniently accomplished via the project configuration page, which presents a visual mode for label customization.

In the **Label Customization** step, click **Associate Sections** to open the **Section Association** dialog. It shows a matrix with the labels (or choices, using the **LABELS** / **CHOICES** toggle) as rows and the sections as columns. Check the sections where each label or choice should be available and click **Done**, then **Save Config**. Labels that are not associated with any section are available in all sections.

![Associating labels with sections](/assets/images/annotation_lab/new_ui/section_based/section_association.gif "lit_shadow")

In the case of Named Entity Recognition (NER) labels, users can simply click on individual labels and choose the specific sections where they want the label to be visible. By doing so, users have the ability to define the sections within the task where each NER label should appear, ensuring that the annotation is precise and applicable to the intended sections.

Similarly, for choices, users can navigate to the three-dot menu, typically located next to each choice name. By selecting this menu, users can access the configuration settings to designate the relevant sections where the particular choice should be displayed. This feature allows users to tailor the choices available for annotation in specific sections, making the annotation process more precise and efficient.



By providing the ability to configure labels and choices at the section level, users can ensure that their annotation efforts are focused on the most relevant parts of the text. This ensures that the annotation process is efficient, saving valuable time and resources. Ultimately, this level of customization empowers users to create high-quality annotations tailored to their specific tasks and objectives.

## Pre-annotation Focused on Relevant Sections

In Section-Based Annotation projects, users can mix DL models, rules, and prompts for pre-annotating relevant sections according to their specific taxonomies. By splitting tasks into relevant sections, pre-annotation leverages the trained/deployed model to generate predictions focusing exclusively on those smaller chunks of text. This significantly streamlines the pre-annotation workflow, enabling users to leverage the precision and efficiency of predictions derived from DL models, LLM prompts, and rules. 

Also when leveraging prompts-based annotation it is important to consider the context limitations. The LLMs can only process a certain number of tokens (words or characters, depending on the model) at a time. For instance, for OpenAI's GPT-3, the maximum limit is approximately 6500 words, while the context length of GPT-4 is limited to approximately 25,000 words. There is also a version that can handle up to 50 pages of text, but the more context you send to LLM the higher the costs.

If the document you are trying to pre-annotate is larger than the LLM's limit, you will need to break it down into smaller sections. This is where section-based annotation becomes particularly useful. It allows you to focus on the most relevant parts of the document without exceeding the token limit.

It's also important to note that LLMs do not have a memory of previous requests. Therefore, the context that is sent for each request should contain all the necessary information for generating accurate predictions.

![Preannotation for SBA](/assets/images/annotation_lab/5.1.0/9.gif)

## Model Training with Section-Level Annotations
In projects that support Section-Based Annotation, each section is treated as an individual document during the training process. This means that the annotations contained within a given section, along with the section's text, are provided to the training pipeline. By considering the specific content and context of the relevant sections, the training process becomes more targeted and accurate, resulting in improved model performance.

This advanced training approach allows for a more focused training experience by excluding irrelevant sections and solely focusing on the sections that contain annotations. Training specifically on these relevant sections optimizes the training process, resulting in improved pre-annotation efficiency and accuracy. This targeted approach enhances the precision and overall accuracy of trained models.

## Manual Annotation of Relevant Sections

### Start from the Default Relevant Sections
When importing a new task, the relevant sections are automatically created based on the rules defined on the section configuration page. This division allows the annotator to focus on annotating the relevant sections individually. By breaking down the task into manageable sections, the annotation process becomes more focused and efficient.

When a task is opened in the annotation screen, a new completion is generated by default, based on the automatically detected sections. The first relevant section is active by default and shown highlighted with a yellow background, while the text outside the relevant sections is greyed out. The name of the active section is displayed in the **Section Controls** bar above the labels (for example *Active: History*), next to the button for creating a section, the button for deleting the active section, and the arrows for navigating between sections. Only the labels associated with the active section are displayed.

![Labeling page with relevant sections](/assets/images/annotation_lab/new_ui/section_based/section_labeling_page.png "lit_shadow")

Click a section in the text to make it active; the list of labels is updated to show the labels available for that section.

![Switching sections](/assets/images/annotation_lab/new_ui/section_based/section_switch_labels.gif "lit_shadow")

### Manual Creation/Removal of Relevant Section
There may be occasions when the predefined rules do not accurately capture the necessary relevant sections. For such scenarios, the user has the option to manually select the required text regions within the document and add a new section using the 'Create' button located at the top of the annotation area (see item 2 in the below image). A pop-up window allows users to choose the section to which the selected region belongs. (see item 3 in the image below). This ensures that no relevant information is overlooked or omitted during the annotation process. The custom-created sections are specific to the completions created by each user, and it can be possible that different users will submit starred completions with different relevant sections for the same task. This type of situation should be discussed in Inter Annotator Agreement meetings and consensus should be reached on what defines a relevant section. 

![Create Section](/assets/images/annotation_lab/5.1.0/11.png)

By incorporating both automated section generation based on configuration rules and the ability to manually create sections, the annotation system offers a comprehensive approach that balances convenience and customization. Annotators can annotate efficiently on the automatically detected sections, while also having the flexibility to modify or create sections manually when necessary.
It is also possible to remove an existing section. For this, users can simply click on the delete button associated with that section (see item 4 on the above images).

### Navigating Between Relevant sections
Users can easily navigate to relevant sections using the arrow buttons in the **Section Controls** bar. Clicking these navigation buttons moves the user's view to the appropriate area where the relevant section is located. If the relevant section is on the next page, the display will automatically transition to that page, ensuring seamless access to the desired section.

### Cloning Completions with Custom Sections
In section-based tasks, cloning a completion entails automatically duplicating the section as well as the associated annotations.

In other words, the process of copying completions ensures that the section structure, along with its corresponding annotations, is replicated in the new completion. This feature allows users to work on multiple iterations or variations of the task, each with its distinct relevant section, without losing any work - annotations, and labels - done in the original completion.

![Copying a completion](/assets/images/annotation_lab/5.1.0/12.gif)

By supporting the duplication of completions while preserving the section-based context, the annotation system grants users the flexibility to modify and refine their work as needed. It enables users to submit different versions of completions, each with its unique relevant section, facilitating a more nuanced and specific analysis of the underlying data.

### Creating New Completions
If there are multiple completions submitted by different annotators and the user decides to create a new completion from scratch, the relevant sections will be generated based on the rules that were initially set when the task was imported.

**IMPORTANT REMARKS:** Changes made to the section rules do not apply to existing imported tasks. The updated rules are only applied to newly imported tasks.

## Section-based annotation improvements
**Support for task splitting with external services**

Users are able to import sections created outside of the platform. Users can import tasks already split into sections using external tools like Open AI’s ChatGPT. 
For this, we added support for “Additional sections” – sections that do not have a definition to allow their automatic identification by Generative AI Lab. Those sections can only be manually created by annotators or imported via the JSON import format. On the import screen users must check the “Preserve Imported Sections" options, if the imported JSON file includes a section definition. 

## Targeted Pre-Annotation for Relevant Sections

The annotation screen now supports filtering not only the list of available labels or choices based on their associated sections, but also the **pre-annotations** generated by models, rules, or prompts.  

When pre-annotation is triggered, the system automatically applies section-specific configurations—ensuring that predictions appear only in the sections where their corresponding labels or choices are defined. This results in cleaner, more accurate annotations and eliminates noise from unrelated sections.

For example, if **Label A** is configured to appear only in **Section 1** and **Label B** in **Section 2**, the pre-annotation process will generate predictions exclusively within those respective sections. This focused approach improves efficiency during both automated and manual review.


![preannotationviasections](/assets/images/annotation_lab/5.2.2/4.gif)

Users can configure labels to be displayed exclusively in specific sections during the manual annotation and the automatic pre-annotation process. For instance, let's consider a NER project with a taxonomy composed of two labels: Label1, which is now set to be shown only in Section1, and Label2, configured to be shown solely in Section2.

When running pre-annotation, Generative AI Lab will automatically adhere to these associations. Consequently, during the pre-annotation process, in Section 1, users will only see annotations for Label1, and similarly, in Section 2, only instances of Label2 will be shown.

## Pre-Annotations Applied Across All Defined Sections

Pre-annotation now automatically considers the **union of all relevant sections** associated with a task — including those imported from external sources, created manually by annotators, or automatically detected based on section rules.  

This ensures that every defined section is taken into account during pre-annotation, enhancing collaboration and consistency across team members. Different annotators may define or adjust sections in their own completions, but when pre-annotation runs, the system aggregates all section definitions to produce comprehensive results.

For example, if one annotator deletes auto-generated sections and adds new custom ones, while another keeps the original sections and creates additional ones, pre-annotation will include all of them. This guarantees that no relevant content is missed, even when multiple annotators have customized their section views.

To fine-tune the behavior, the **Predictions** card on the right-hand side of the labeling screen includes the option **“Filter pre-annotations according to my latest completion.”**  
When enabled, pre-annotation focuses only on the sections defined in the user’s most recent completion, providing a more personalized and controlled workflow.

![union-section](/assets/images/annotation_lab/5.2.2/5.gif)

