**Commands** are a way to streamline the operations performed inside the SkilletUI editor and make them undoable.

## Usage

All commands are objects located in the `src/Editor/Commands` directory.
In order to perform a command, `require` the appropriate command and construct it. Then, call `Editor:executeCommand()` and pass the command inside.

In order to undo the latest executed command, call `Editor:undoLastCommand()`, and to redo it - `Editor:redoLastCommand()`.

Executing a command clears the redo buffer.

## Command Types
### Properties
- `EditorCommandNodeRename(NodeList nodeList, string name)` - Sets the name of one or more Nodes to the provided name. Duplicate names are allowed and will not be resolved.
- `EditorCommandNodeResize(NodeList nodeList)` - Exits the resizing mode for the provided Nodes and sets their new sizes.
- `EditorCommandNodeDrag(NodeList nodeList)` - Exits the dragging mode for the provided Nodes and sets their new positions.
- `EditorCommandNodeMove(NodeList nodeList, Vector2 offset)` - Moves one or more Nodes by the provided offset.
- `EditorCommandNodeSetProperty(NodeList nodeList, string property, T value)` - Sets a new value for the provided nodes' property.
- `EditorCommandNodeSetWidgetProperty(NodeList nodeList, string property, T value)` - Sets a new value for the property for the widget of the provided nodes.

### Tree
- `EditorCommandNodeAdd(NodeList nodeList, Node parent)` - Attaches one or more Nodes as children of the specified parent.
- `EditorCommandNodeDelete(NodeList nodeList)` - Removes one or more Nodes from their trees.
- `EditorCommandNodeSetParent(NodeList nodeList, Node parent)` - Attaches one or more Nodes as children of the specified parent.

### Tree Order
- `EditorCommandNodeMoveUp(NodeList nodeList)` - Moves one or more Nodes up by one in their parents' node tree order.
- `EditorCommandNodeMoveDown(NodeList nodeList)` - Moves one or more Nodes down by one in their parents' node tree order.
- `EditorCommandNodeMoveToTop(NodeList nodeList)` - Moves one or more Nodes to the top in their parents' node tree order. The relative order of the affected Nodes is preserved.
- `EditorCommandNodeMoveToBottom(NodeList nodeList)` - Moves one or more Nodes to the bottom in their parents' node tree order. The relative order of the affected Nodes is preserved.
- `EditorCommandNodeMoveToIndex(NodeList nodeList, integer index)` - Moves one or more Nodes to the specified position in their parents' node tree order. `1` is the first element. If multiple Nodes are affected, the topmost node (not the one selected first) will be given the provided index. The relative order of the affected Nodes is preserved.