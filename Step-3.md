### [[Previous Step|Step 2]]

# Code Solution

Now that we have created and configured the project, it's time for the fun stuff...the code.

## Import Libraries

We will reference the ```JSLinkMenu``` external library. Add the import command under the default ones.

```ts
import { override } from '@microsoft/decorators';
import { Log } from '@microsoft/sp-core-library';
import {
  BaseListViewCommandSet,
  Command,
  IListViewCommandSetListViewUpdatedParameters,
  IListViewCommandSetExecuteEventParameters
} from '@microsoft/sp-listview-extensibility';

// Reference the SP2013 solution
import "jslinkMenu";
declare var JSLinkMenu;
```

## Events

### Update onListViewUpdated Event

This event will be used to set the visibility of the commands. We want to ensure items are selected, so we will set the visibility based on this.

```ts
@override
public onListViewUpdated(event: IListViewCommandSetListViewUpdatedParameters): void {
  let commands = ["COMMAND_1", "COMMAND_2"];

  // Parse the command names
  for (let commandName of commands) {
    // Ensure the command exists
    const command: Command = this.tryGetCommand(commandName);
    if (command) {
      // Display the command if items have been selected
      command.visible = event.selectedRows.length > 0;
    }
  }
}
```

### Update onExecute Event

I wasn't able to get the items objects similar to JSLink, but we can create it from the selected items. This is important, since we are referencing the JSLink solution from the SP2013 solution. This will ensure the customizations can be viewed on both classic and modern pages.

Once we have the selected items, we will pass this array to the commands. This is similar to how we did this in the JSLink code.

```
@override
public onExecute(event: IListViewCommandSetExecuteEventParameters): void {
  // Parse the fields
  let fieldNames = [];
  let fields = event.selectedRows.length > 0 ? event.selectedRows[0].fields : [];
  for (let field of fields) {
    // Save the field name
    fieldNames.push(field.internalName);
  }

  // Parse the selected rows
  let items = [];
  for (let selectedItem of event.selectedRows) {
    let item = {};

    // Parse the field names
    for (let fieldName of fieldNames) {
      // Add the item value
      item[fieldName] = selectedItem.getValueByName(fieldName);
    }

    // Add the item
    items.push(item);
  }

  switch (event.itemId) {
    case 'COMMAND_1':
      // Execute command 1
      JSLinkMenu.Commands.Command1(items);
      break;
    case 'COMMAND_2':
      // Execute command 2
      JSLinkMenu.Commands.Command2(items);
      break;
    default:
      throw new Error('Unknown command');
  }
}
```

### [[Next Step|Step 4]]
