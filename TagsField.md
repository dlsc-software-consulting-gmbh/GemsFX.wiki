This field is a specialisation of the [SearchField](SearchField) control and supports the additional feature of using the selected object as a tag. Tags are shown in front of the text input field. The control provides an observable list of the currently added tags. In addition, the field also allows the user to select one or more of the tags. The selection state is provided by the selection model. The field adds and removes tags via undoable commands which means that, for example, a deleted tag can be recovered by pressing the standard undo (or redo) shortcut.

## Usage

* **Adding, removing, clearing tags** should always be done via the methods addTags(), removeTags(), or clearTags() as these methods execute their work as an undoable command. This way the field supports undo / redo behaviour so that changes to the tags list can be undone or redone easily. The standard shortcuts for undo / redo are available (CTRL-Z on Windows / Linux, and Command-Z on Mac).
* **Tag selection operations** are fully supported via a specialised selection model. The user can select single tags, multiple tags (by pressing CTRL (Windows, Linux) or COMMAND (Mac). Selecting a range of tags is also possible by pressing SHIFT while selecting a start and an end tag.
* **Tags views** are simply instances of Label. If an application requires a more complex tag view then it can provide a custom tag view factory.


