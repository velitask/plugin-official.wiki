# Templates with AI

[Home](Home) | [Русский](RU-Templates-01-ai-assistant)

A `.vttp` template is a single file that holds the layout and settings of the Mixel indicators in Velitask Telemitri: speed, elevation, distance, time, a map and others. You can build your own template without programming: an AI assistant will make it from your description. Any AI chat that can open links will do.

## Short prompt

```prompt
Make a .vttp template for Velitask Telemitri.
First open and read the instruction, and then all the files it links to:
https://raw.githubusercontent.com/velitask/plugin-official/main/src/main/resources/templates.ai/en/prompt.md
If you cannot open the link, say so and do not invent the format.

My requirements:
- 
```

Copy the whole text and add your requirements after "My requirements".

## How it works

1. Copy the short prompt from this page.
2. Add your requirements to it and paste the prompt into an AI chat that can open links.
3. The AI reads the full instruction from the link in the prompt, and the sample templates, the indicator reference and the format description from the links in the instruction. You do not need to attach any files.
4. The AI sends a ready template. If the chat gives you text instead of a file, copy it into a text editor and save it as a file with the `.vttp` extension, for example `my_template.vttp`.

## How to apply a template

1. Put the `.vttp` file into the project folder (subfolders work too).
2. Open a source and choose **Tools → Apply Template...**, then pick your file in the `Template` list.
3. Check that the video or the map is in place and all the indicators have appeared.

Applying a template clears the current Mixel, and it cannot be undone. Before experimenting, save the project or export the current Mixel: **File → Export → Template...**

To have Telemitri offer a template in every project, put it into the user templates folder:

```text
%USERPROFILE%\.velitask\telemitri\templates
```

If some indicator is not visible, most likely the AI made a mistake in the layer name: the program skips such layers. Tell the AI about it: the instruction requires checking the names against the reference.

## How to refine

Ask for one change at a time and check every version. The AI names the files in order (`name_001.vttp`, `name_002.vttp`…), so you can always go back to the last working one.

Good:

```text
Add only the temperature card under the time card.
```

```text
This file works, go on. Now make the captions a little larger.
```

```text
File 004 does not work. Go back to 003 and add only the next single element.
```

Bad:

```text
Make everything nice at once, add all the indicators, the map, the speedometer, charts and colors.
```

## What can be configured

The template file format and the settings of each indicator are described on the page [Indicator JSON templates](https://github.com/velitask/plugin-official/wiki/User-JSON).
