# Firestarter User Guide

## Editing Object Properties
A *property sheet* is a table that can be used to edit the properties of a Java object. The most common use case for *firestarter* is creating and displaying basic property sheets for editing object properties. Here is the basic code for editing the properties of a *JLabel*:

        // set up UI elements with a parent window "window"

        // before showing the property sheet, you need to register the editors
        EditorRegistration.registerEditors();

        // to show a dialog for editing a component
        JLabel label = new JLabel();
        PropertySheetDialog.show(window, true, label);

The parameters of this static method include the parent window for the dialog, a *modal* property indicating whether the dialog should be modal, and the object to be edited. When executed, this shows a dialog as shown below:

![Firestarter Property Sheet Example](FirestarterPropertySheet.png)

If you want to limit what properties are being edited, you can provide a `Predicate` as a fourth argument. (See [the wiki page on Google guava's functional programming support](https://github.com/google/guava/wiki/FunctionalExplained) for more on predicates.)

        PropertySheetDialog.show(this, true, jLabel1, new Predicate<String>(){
            @Override
            public boolean apply(String input) {
                return Arrays.asList("foreground", "background", "text").contains(input);
            }
        });

![Firestarter Property Sheet Example 2](FirestarterPropertySheet_Filtered.png)