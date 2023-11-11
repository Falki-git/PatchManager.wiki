```css
/* Example of a top level variable */
$minCommRange: 1000000000;

:parts {
    /* Select parts with a DataTransmitter module. */
    /* Then, take the value from DataTransmitter field 'CommunicationRange' and return it as a variable called 'commRange' */
    .Module_DataTransmitter:[$commRange: $$CommunicationRange;] {                
        /* Select only parts that have a higher comm range value than the defined minimum */
        @if $commRange > $minCommRange {
            /* Add your own MyCustomModule to selected parts */
            +Module_MyCustomModule {
                /* Add ModuleData to MyCustomModule */
                +Data_MyCustomModule {
                    /* Add your custom made class that will hold some data */
                    +MyComplexClassProperty {
                        MyString: "initial value of the property";
                        MyInt: 1;
                        MyBool: true;
                    }
                    /* Change the value of other properties */
                    MyStateStringProperty: "initial value of the property";
                    MyDefinitionStringProperty: "initial value of the property";
                }
            }
            /* Adds your module section to Parts Manager
            PAMModuleVisualsOverride: +[
                {
                    PartComponentModuleName: "PartComponentModule_MyCustomModule",
                    ModuleDisplayName: "PartModules/MyCustomModule/Name",
                    ShowHeader: true,
                    ShowFooter: false
                }
            ];
            /* Define sorting for your module
            PAMModuleSortOverride: +[
                {
                    PartComponentModuleName: "PartComponentModule_MyCustomModule",
                    sortIndex: 100
                }
            ];
        }
    }
}
```
