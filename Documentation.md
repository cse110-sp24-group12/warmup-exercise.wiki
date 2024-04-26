## Component

### Purpose

This todo list is designed to help organize and keep track of various events that one will need to complete by specified deadlines.

### Requirement

This should be capable of adding new tasks, checking tasks off your list, deleting tasks and language selection. It should store the changes in localStorage so that the user can access them without the need to have an internet connection.

### Reasoning behind the choices

We wanted to make sure the user would have the needed features for a todo list, while also preventing the site from containing too many unnecessary features. Another thing we considered was to have a local first approach, meaning that the widget would still be usable even without a network connection. That's why we chose to store our data using the localStorage API.

## Usage

```js
<body>
  <task-list-widget src="tasks.json"></task-list-widget>
  <script src="script.js"></script>
</body>
```
The widget is added to the html in the webpage using the <task-list-widget> tag. We can pass a json to the src attribute so that it can read some predefined tasks upon loading. We also need to include the javascript file using the <script> tag.

## Task JSON format

```json
{
        "title": "Clean the garage",
        "is_done": false,
        "due_date": "2024-04-23T18:25:43.511Z"
}
```
The JSON format must include a specified "title" (of type string), value for "is_done" (of type boolean), as well as a value for "due_date" (of type string in the standard date format).

## Limitations and areas of improvement

There seems to be issues with large quantities of tasks on devices with smaller screens, where the tasks at the bottom of the page get cut off and the title of the page gets cut off. When refreshing, the language selection tool sometimes disappears.

Features we could add if we had more time:
- Editing tasks
- Color coding tasks based on the deadline
- Make the widget more responsive for different display sizes
- Add the 'context' field to each task (like school, work, ...)
- Reorganize the list by dragging/dropping tasks around