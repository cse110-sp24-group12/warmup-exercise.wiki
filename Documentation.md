## Component

### Purpose

This todo list is designed to help organize and keep track of various events that one will need to complete by specified deadlines.

### Requirement

This should be capable of adding new tasks, checking tasks off your list, deleting tasks and language selection

### Reasoning behind the choices

We wanted to make sure the user would have the needed features for a todo list, while also preventing the site from containing too many unnecessary features. 

## Usage

```js
<task-list-widget src="tasks.json"></task-list-widget>
<script src="script.js"></script>
```
The widget is added to the html in the webpage using the <task-list-widget> tag, we also need to include the javascript file using the <script> tag.

## Task JSON format

```json
{
        "title": "Clean the garage",
        "is_done": false,
        "due_date": "2024-04-23T18:25:43.511Z"
}
```
The JSON format must include a specified "title", value for "is_done", as well as a value for "due_date".

## Limitations and areas of improvement

There seems to be issues with large quantities of tasks on devices with smaller screens, where the tasks at the bottom of the page get cut off and the title of the page gets cut off. When refreshing, the language selection tool sometimes disappears.