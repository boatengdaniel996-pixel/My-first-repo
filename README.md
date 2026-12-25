# My To-Do List

A small web page where you can add tasks, mark them as done, delete one, or clear them all.
It is built with plain HTML, CSS and JavaScript.

**To run it:** download the project, open the `To do list` folder and double-click `index..html`.

## The big idea

Three files work together, and each has one job:

| File | Job | Think of a house |
|---|---|---|
| `index..html` | What is on the page | The walls and rooms |
| `style.css` | How it looks | The paint and furniture |
| `script.js` | What it does | The electricity |

## How the files connect

The HTML file is the centre. The browser opens it first, and it loads the other two:

```html
<link rel="stylesheet" href="style.css">
<script src="script.js"></script>
```

After that, they find each other by **name**:

| In the HTML | Who uses it | What for |
|---|---|---|
| `id="taskInput"` | JavaScript | To read what you typed |
| `id="taskList"` | JavaScript | To know where to put new tasks |
| `onclick="addTask()"` | JavaScript | To run the `addTask` function on a click |
| `class="container"` | CSS | To style the white box |

If a name is spelled differently in the two files, that connection breaks.

The script is at the bottom of the page so the input and list already exist when it loads.

## What happens when you click Add

```mermaid
flowchart TD
    A[You type a task and click Add] --> B[HTML calls addTask]
    B --> C[JavaScript reads the input]
    C --> D{Is it empty?}
    D -- Yes --> E[Show an alert and stop]
    D -- No --> F[Create the list item, text and Delete button]
    F --> G[Put the item inside taskList]
    G --> H[CSS styles the new item]
    H --> I[Clear the input for the next task]
```

The new task is not written in the HTML file. JavaScript creates it while the page is open.

## The other actions

- **Mark as done:** clicking the text makes JavaScript add the class `completed`. CSS sees that class and draws the line through the text. Clicking again removes it.
- **Delete:** each task has its own button, which removes only that task with `li.remove()`.
- **Clear All:** `clearTasks()` empties the whole list.

Marking a task as done shows the teamwork best: HTML holds the text, JavaScript changes the class, and CSS changes the look.

## Words to know

- **Element:** one piece of the page, such as a button or a list.
- **DOM:** the browser's live version of the page, which JavaScript can change.
- **Function:** a named set of steps that runs when called.
- **Event:** something that happens, such as a click.
- **id:** a name for one element. **class:** a name many elements can share.

## Test your understanding

Guess first, then try it. Undo each change afterwards.

1. Remove the `<link>` line. What still works?
2. Remove the `<script>` line. What happens when you click Add?
3. Change `id="taskList"` to `id="myList"` in the HTML only. Why does Add stop working?
4. Add some tasks and refresh the page. Where did they go, and why?
5. Type only spaces and click Add. Which line in `script.js` should catch this?

To see errors, press **F12** and open the **Console** tab.

## What to build next

- [ ] Rename `index..html` to `index.html`, and update this README
- [ ] Stop tasks that are only spaces, using `trim()`
- [ ] Make the box fit small phones
- [ ] Add a task by pressing Enter
- [ ] Save tasks with `localStorage` so they survive a refresh
