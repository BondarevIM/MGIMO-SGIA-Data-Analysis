<div style="text-align: center; font-family: 'Times New Roman', Times, serif; font-size: 16pt; font-weight: bold">

# Cheat Sheet for Data Analysis<br>Windows and JupyterLab Keyboard Shortcuts
</div>

<div style="font-family: 'Times New Roman', Times, serif; font-size: 12pt; text-align: left">

`Win` is the Windows logo key. For `Ctrl + C`, hold `Ctrl` and tap `C`. Left-click means click the left mouse button once. Click the window you want to use first. The board shortcuts are bold in the tables.

---

## Windows

| Task | Shortcut | *Meaning* |
| --- | --- | --- |
| Open File Explorer | **`Win + E`** | See the files and folders on your PC. |
| Show the desktop | **`Win + D`** | Press once to see the desktop and again to return. |
| Switch windows | `Alt + Tab` | Hold Alt and tap Tab until you see the window you want. Release Alt. |
| Put windows side by side | `Win + ←` or `Win + →` | Put the active window on one side. Choose another window for the other side. |
| Change keyboard layout | `Win + Space` | Switch between installed layouts. Choose English to type Python code. |
| Close a whole window | `Alt + F4` | Close the active window and all its tabs. |

---

## Files and folders in File Explorer

| Task | Shortcut | *Meaning* |
| --- | --- | --- |
| Select several files | `Ctrl + left-click` | Hold Ctrl and click each file you want to select. |
| Copy a file | **`Ctrl + C`** then **`Ctrl + V`** | Select the file and copy it. Open the destination folder and paste. The original stays in place. |
| Move a file | `Ctrl + X` then `Ctrl + V` | Select the file and cut it. Open the destination folder and paste it there. |
| Create a folder | `Ctrl + Shift + N` | Type the new folder name and press Enter. |
| Rename a file | `F2` | Select the file, press F2, type its new name and press Enter. Keep the `.ipynb` or `.csv` ending. |
| Find a file | `F3` | Type part of its name to search the current folder. |

---

## Browser tabs and pages (for example, in Google Chrome)

A browser window can hold several tabs. Each tab shows a separate page.

| Task | Shortcut | *Meaning* |
| --- | --- | --- |
| Open a new tab | `Ctrl + T` | Start another page in the same browser window. |
| Use the address bar | `Ctrl + L` | Select the current web address. Paste a course link and press Enter to open it. |
| Switch tabs | `Ctrl + Tab` | Go to the next tab in this browser window. |
| Open a link in a new tab | **`Ctrl + left-click`** | Click the link while holding Ctrl. The current page stays in front. |
| Open a link in a new window | `Shift + left-click` | Click the link while holding Shift. A separate browser window opens. |
| Find text on a page | **`Ctrl + F`** | Type a word to highlight matches on the current page. |
| Find a download | `Ctrl + J` | Open the list of downloaded files. |
| Close this tab | **`Ctrl + W`** | Close the active tab. In a browser or File Explorer, closing the last tab can also close the window. |
| Reopen a closed tab | `Ctrl + Shift + T` | Bring back the browser tab you closed most recently. |

**From Windows to JupyterLab.** Keep the `.ipynb` notebook and its `.csv` data file together. If JupyterLab runs on a course server, use **Upload Files** in its left file list to put both files in the same folder there.

Official help · [Windows shortcuts](https://support.microsoft.com/en-us/accessibility/windows/keyboard-shortcuts-in-windows) · [Chrome shortcuts](https://support.google.com/chrome/answer/157179?hl=en) · [Edge shortcuts](https://support.microsoft.com/en-us/edge/keyboard-shortcuts-in-microsoft-edge) · [Uploading files](https://jupyterlab.readthedocs.io/en/stable/user/files.html#uploading-and-downloading)

---

## JupyterLab notebooks and code

In JupyterLab's file list on the left, double-click your `.ipynb` notebook. Each box is a cell. Click one before using the shortcuts below.

### Edit and run a cell

| Task | Shortcut | *Meaning* |
| --- | --- | --- |
| Start typing in a cell | `Enter` | With the cell selected, press Enter to enter edit mode. A text cursor appears. Enter now adds a line. |
| Run and stay here | **`Ctrl + Enter`** | Run the selected code cell. Its output, if any, appears below it. The same cell stays selected. |
| Run and continue | **`Shift + Enter`** | Run the cell and select the next one. At the end of the notebook, a new cell appears. |
| Save the notebook | `Ctrl + S` | With the notebook active, save your code, written answers and current outputs. |

### Edit Python code

Click inside a code cell so you can see the text cursor.

| Task | Shortcut | *Meaning* |
| --- | --- | --- |
| Copy and paste text | **`Ctrl + C`** then **`Ctrl + V`** | Highlight the code and copy it. Click where you want it to go and paste. |
| Undo a text edit | `Ctrl + Z` | Undo the last change you typed in the editor. |
| Comment out a line | `Ctrl + /` | Add a `#` so Python skips the line. Press again to remove it. Select several lines to change them together. |
| Find code or text | `Ctrl + F` | Search the active notebook for a word or variable name. |

### Work with whole cells

Use command mode for the letter keys below. Press each letter on its own.

| Task | Shortcut | *Meaning* |
| --- | --- | --- |
| Select the whole cell | `Esc` | Enter command mode. The typing cursor disappears and the cell stays selected. |
| Add an empty cell | **`B`** or `A` | B inserts a cell below the selected cell. A inserts one above. Press Enter to type in it. |
| Write text or code | `M` or `Y` | M sets the cell to Markdown for a written answer. Y sets it back to Code for Python. |
| Copy a whole cell | `C` then `V` | C copies the cell. Select where you want the copy and press V to paste it below that cell. |
| Delete a cell | `D` then `D` | Tap D twice quickly to remove the selected cell. |
| Restore a deleted cell | `Z` | Immediately after deleting a cell, press Z in command mode to bring it back. |

Official help · [Opening and uploading files](https://jupyterlab.readthedocs.io/en/stable/user/files.html) · [Notebook modes](https://jupyterlab.readthedocs.io/en/stable/user/notebook.html#edit-mode-vs-command-mode) · [JupyterLab commands](https://jupyterlab.readthedocs.io/en/stable/user/commands_list.html)

</div>
