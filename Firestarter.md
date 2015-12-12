# Firestarter User Guide

## Creating Property Sheet Dialogs
The most common use case for *firestarter* is creating and displaying basic property sheets for editing [Java beans](https://docs.oracle.com/javase/tutorial/javabeans/). Here is the basic code for this:

        // set up UI elements with a parent window "window"

        // before showing the property sheet, you need to register the editors
        EditorRegistration.registerEditors();

        // to show a dialog for editing a component
        JLabel label = new JLabel();
        PropertySheetDialog.show(window, true, label);

The parameters of this static method include the parent window for the dialog, a *modal* property indicating whether the dialog should be modal, and the object to be edited. When executed, this shows a dialog as shown below:

![Firestarter Property Sheet Example](FirestarterPropertySheet.png)
