---
layout: docs
comment: no
header: true
seotitle: Generative AI Lab | John Snow Labs
title: Project Configuration
permalink: /docs/en/alab/project_configuration
key: docs-training
modify_date: "2026-11-11"
use_language_switcher: "Python-Scala"
show_nav: true
sidebar:
  nav: annotation-lab
---

<div class="h3-box" markdown="1">

Generative AI Lab supports multiple predefined project configurations such as `Text Classification`, `Named Entity Recognition (NER)`, `Visual NER`, `LLM Evaluation`, and `HCC Coding`. Create a setup from scratch or customize a predefined one according to your needs.

The project configuration is defined in the **Configuration** wizard (**Setup > Configuration** in the project's left-side menu), which has five steps: **Content Type**, **Annotation Definition**, **Resource Re-Use**, **Label Customization** and **Advanced**. To customize a predefined configuration, pick a template in the **Content Type** step, then go to the **Label Customization** step and edit the labels to match your needs.

After you finish editing the labels for your project, click **Save Config**.

</div><div class="h3-box" markdown="1">

### Project templates

Generative AI Lab includes multiple predefined project configurations such as **Text Classification**, **Named Entity Recognition**, **Visual NER**, **LLM Evaluation**, and **HCC Coding**.


**Content Type**

The first step when creating a new project or customizing an existing one is to choose what content you need to annotate. The following content types are supported: `Video`, `Audio`, `HTML`, `Image`, `PDF`, and `Text`. For each content type, the available templates are listed and grouped by task (for example *Classification*, *Named Entity Recognition*, *De-identification*, *LLM Evaluation & Comparison*, *Medical Coding*). Pick any one of those as a starting point for your project configuration. The **Preview Window** on the right shows the selected template applied to a sample task.

> **NOTE:** Selecting a different template overwrites the current project configuration. A confirmation dialog is shown before the change is applied.

![Content Type step of the project configuration](/assets/images/annotation_lab/new_ui/project_configuration/content_type.png "lit_shadow")

To customize a predefined configuration, choose a **Content Type** and then a template from the list. Then go to the **Label Customization** step and edit the configuration so it contains the labels you need.

In the **Visual** tab of the **Label Customization** step, click **Add Label** to add custom labels. In the **Add New Label(s)** dialog, enter one or more label names (separate multiple labels with commas), optionally tag the label as an assertion status, set a hotkey and a color, and add annotation guidelines for the label. The **Automation Settings** on the right let you link the label to a **Model**, **Prompt** or **Rule** for pre-annotation, or map it to a standard terminology. The new label is immediately shown in the **Preview Window**.

![Adding a custom label from the Visual tab](/assets/images/annotation_lab/new_ui/project_configuration/add_custom_label.gif "lit_shadow")

After you finish editing the labels, click **Save Config**. You are then asked whether to **Deploy & Save Config** (deploy the pre-annotation server with the models and rules in the configuration) or **Only Save Config**.

> **Note:** Some resource combinations are not supported. For example, **Visual NER** projects do **not** support adding **Rules** or **External Classification Prompts**. The interface disables these options to prevent invalid configurations.

</div><div class="h3-box" markdown="1">

### Named Entity Recognition

Named Entity Recognition (NER) refers to the identification and classification of entities mentioned in unstructured text into pre-defined categories such as person names, organizations, locations, medical codes, time expressions, quantities, monetary values, percentages, etc.

The **Generative AI Lab** offers support for two types of labels:

- Simple labels for NER or assertion models;
- Binary relations for relation extraction models.

The configuration below, shown in the **Code** tab of the **Label Customization** step, defines four NER labels. Three of them are linked to the `ner_clinical` model used for pre-annotation:

![NER project configuration in the Code tab](/assets/images/annotation_lab/new_ui/project_configuration/ner_config_code_view.png "lit_shadow")

</div><div class="h3-box" markdown="1">
 
### Assertion Labels 
The syntax for defining an Assertion Status label is the same as for the NER labels, with an additional attribute - **assertion** which should be set to true (see example below). This convention is defined by Generative AI Lab users which we exploited for identifying the labels to include in the training and prediction of Assertion Models.
A simple Labeling Config with Assertion Status defined should look like the following:

```bash
<View>
<Labels name="ner" toName="text">
	<Label value="Medicine" background="orange" hotkey="_"/>
	<Label value="Condition" background="orange" hotkey="_"/>
	<Label value="Procedure" background="green" hotkey="8"/>
	<Label value="Absent" assertion="true" background="red" hotkey="Z"/>
	<Label value="Past" assertion="true" background="red" hotkey="X"/>
</Labels>
<View style="height: 250px; overflow: auto;">
	<Text name="text" value="$text"/>
</View>
</View>
```

> **NOTE:** Notice assertion="true" in **Absent** and **Past** labels, which marks each of those labels as Assertion Status Labels.

</div><div class="h3-box" markdown="1">

### Classification

The choices tag is used as part of the classification projects to create a group of choices. It can be used for a single or multiple-class classification. According to the parameters used along with the choices tag, annotators can select single or multiple choices.

**Parameters**

The Choices tag supports the following parameters/attributes:

{:.table-model-big}
| Param           | Type                   | Default  | Description                                                                              |
| --------------- | ---------------------- | -------- | ---------------------------------------------------------------------------------------- |
| required        | `boolean`              | `false`  | Verify if a choice is selected                                                           |
| requiredMessage | `string`               |          | Show a message if the required validation fails                                          |
| choice          | `single` \| `multiple` | `single` | Allow user to select single or multiple answer                                           |
| showInline      | `boolean`              | `false`  | Show choices in a single visual line                                                     |
| perRegion       | `boolean`              |          | Use this attribute to select an option for a specific region rather than the entire task |

```bash
<!--text classification labeling config-->
<View>
  <Text name="text" value="$text"/>
  <Choices name="surprise" toName="text" choice="single" required='true' requiredMessage='Please select choice'>
    <Choice value="surprise"/>
    <Choice value="sadness"/>
    <Choice value="fear"/>
    <Choice value="joy"/>
  </Choices>
</View>
```

![Selecting a choice in the Text Classification template preview](/assets/images/annotation_lab/new_ui/project_configuration/classification_choices.gif "lit_shadow")

When using the `perRegion` attribute, choices can be defined for each chunk annotation as shown below:

![perRegion](https://user-images.githubusercontent.com/45035063/197151637-fa9034b1-0d09-4658-b1bb-7c47e68f435c.gif)

</div><div class="h3-box" markdown="1">

### Relation Extraction

Generative AI Lab also offers support for relation extraction. Relations are introduced by simply specifying their label in the project configuration.

```bash
<Relations>
    <Relation value="CancerSize" />
    <Relation value="CancerLocation"/>
    <Relation value="MetastasisLocation"/>
  </Relations>
```

</div><div class="h3-box" markdown="1">

### Constraints for relation labeling

While annotating projects with Relations between Entities, defining constraints (the direction, the domain, the co-domain) of relations is important. Generative AI Lab offers a way to define such constraints by editing the Project Configuration. The Project Owner or Project Managers can specify which Relation needs to be bound to which Labels and in which direction. This will hide some Relations in Labeling Page for NER Labels which will simplify the annotation process and will avoid the creation of any incorrect relations in the scope of the project.
To define such constraint, add allowed attribute to the <Relation> tag:

- L1>L2 means Relation can be created in the direction from Label L1 to Label L2, but not the other way around
- L1<>L2 means Relation can be created in either direction between Label L1 to Label L2

If the allowed attribute is not present in the tag, there is no such restriction.

Below you can find a sample Project Configuration with constraints for Relation Labels:

```bash
<View>
<Header value="Sample Project Configuration for Relations Annotation"/>
<Relations>
    <Relation value="Was In" allowed="PERSON>LOC"/>
    <Relation value="Has Function" allowed="LOC>EVENT,PERSON>MEDICINE"/>
    <Relation value="Involved In" allowed="PERSON<>EVENT"/>
    <Relation value="No Constraints"/>
</Relations>
<Labels name="label" toName="text">
    <Label value="PERSON"/>
    <Label value="EVENT"/>
    <Label value="MEDICINE"/>
    <Label value="LOC"/>
</Labels>
<Text name="text" value="$text"/>
</View>
```

</div><div class="h3-box" markdown="1">

### Using the Visual Menu Editor
 With the Visual Menu Builder, users can easily create, edit, and manage project configurations through a user-friendly interface without the need to understand XML as demonstrated above. This makes the configuration process much more straightforward, especially for those unfamiliar with XML syntax, while also reducing the risk of errors associated with manual coding.

To see the structure of a project configuration XML file and the definitions of the supported tag types and various parameters and variables, and to better understand how Visual Menu Builder maps and creates these elements when configuring your project, see [Project Configuration Overview](https://nlp.johnsnowlabs.com/docs/en/alab/tags_overview).

**Key Features:**

**Add New Element**

The menu user interface allows users to easily add new elements to their project configurations. Hover over a container element and click the green plus icon ("+") to open the **Add Element** dialog. Select the element type in **Select Element to add** (for example `Header`, `Choices`, `Image`, `View`) and configure its parameters directly in the dialog, such as the text and size of a header, the name and choice type of a group of choices, or when a view is visible.

![Adding a new element with the Visual Menu Builder](/assets/images/annotation_lab/new_ui/project_configuration/visual_builder_add_element.gif "lit_shadow")

**Edit an Element**

Users can modify the properties and configurations of existing elements within the project. Hover over an element and click the edit icon (a pencil icon) to open its settings. For a label, the **Edit Label** dialog lets you change the label name, hotkey, color, annotation guidelines and automation settings.

![Editing a label with the Visual Menu Builder](/assets/images/annotation_lab/new_ui/project_configuration/visual_builder_edit_element.gif "lit_shadow")

**Delete an Element**

Users can remove unwanted elements from the project configuration. Users can click on the cross button ("x") associated with a specific element to remove it from the project. This feature helps in keeping the project configuration clean and relevant by allowing users to easily remove elements that are no longer needed.

![Deleting an element with the Visual Menu Builder](/assets/images/annotation_lab/new_ui/project_configuration/visual_builder_delete_element.gif "lit_shadow")

**Drag and Move Element**

The visual menu builder allows users to easily rearrange elements within the project configuration using a drag-and-drop interface. To move an element, users can click and hold on the "Handle" icon, which is represented by a set of six dots (three parallel dots in two vertical rows) next to the element. After clicking on the Handle, users can drag the element to the desired position within the project configuration. Release the mouse button to drop the element in its new location. This feature provides flexibility in organizing the project structure, allowing users to quickly and intuitively reorder elements.

![Moving an element with the Visual Menu Builder](/assets/images/annotation_lab/new_ui/project_configuration/visual_builder_move_element.gif "lit_shadow")

**Show Element Boundaries**

The **Show element Boundaries** button in the visual menu builder highlights the borders of each element within the project configuration, making it easier to visualize and distinguish the different components. By clicking on the "**Show element Boundaries**" toggle, users can toggle the visibility of the boundaries for all elements in the configuration. When enabled, a visible border will appear around each element, clearly outlining its scope and separation from other elements. This feature is particularly helpful when working with complex configurations where multiple elements are closely positioned. By showing the boundaries, users can easily identify and select the correct element they want to edit, move, or delete.

![Show element Boundaries toggle](/assets/images/annotation_lab/new_ui/project_configuration/visual_builder_element_boundaries.gif "lit_shadow")

**Show Parent Action Buttons on Hover**

The **Show parent action buttons on hover** button in the Visual Menu Builder allows users to quickly access action buttons (such as edit, delete, or add) for parent elements by hovering over them. By hiding the action buttons until needed, it reduces visual clutter and allows users to concentrate on their current tasks. The ability to quickly access these buttons by hovering ensures that they remain easily accessible without overwhelming the interface.

![Show parent action buttons on hover toggle](/assets/images/annotation_lab/new_ui/project_configuration/visual_builder_parent_buttons_hover.gif "lit_shadow")

**Fullscreen Mode**

The "**Fullscreen**" button (the icon to the right of the toggles) in the visual menu builder allows users to expand the workspace to occupy the entire screen, providing a larger and more focused view of the project configuration. Clicking on the "**Fullscreen**" button maximizes the Visual Menu Builder, hiding other UI elements so the entire screen is dedicated to the project configuration. To exit fullscreen mode, users can click the "**Fullscreen**" button again or use the Esc key to return to the normal view with all standard UI elements visible.

![Fullscreen mode of the Visual Menu Builder](/assets/images/annotation_lab/new_ui/project_configuration/visual_builder_fullscreen.gif "lit_shadow")

> The Visual Menu Builder automatically validates structure and prevents saving malformed configurations, ensuring projects remain compatible with supported annotation types and pre-annotation workflows.


</div>