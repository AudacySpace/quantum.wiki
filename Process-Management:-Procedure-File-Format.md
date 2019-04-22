## File Format

* File must be of excel type or file extension has to be .xlsx . A sample procedure template can be found [here](https://github.com/AudacySpace/quantum/blob/master/testfiles/1.1%20-%20Audacy%20Zero%20-%20Procedure%20Example.xlsx).
* The workbook sheet should be named as Sheet1.

## File Name
* Filename should be in the following format --> **Index - Title.xlsx** 
* Example filename format: 1.1 - Audacy Zero - OBC Bootup.xlsx.
* The Filename should have 2 hyphens, one to separate index with group name and other to separate group name with actual procedure title(Eg: Pass Operations).
* Index is the unique number given to a file. The number should be a decimal number.Eg: 1.1 or 20.2
* Title has two sub parts separated by ' - ' .
    * Group Name: This is the category to which a procedure belongs.The group name can have spaces but no other special characters like hyphen.
    * Procedure title:This is the actual name for which this procedure is being used for.The procedure title can have spaces but no other special characters like hyphen.
    * Example of a Title: “Audacy Zero - OBC Bootup”. Here **Audacy Zero** refers to the category or the group/event name to which the procedure belongs and **OBC Bootup** refers to procedure title.

## File Columns
Excel file must have the following columns.
* Step: It is the hierarchical number of the sections and steps. This field is mandatory.
* Type: It is the type of the step from among the different step types explained above. This field is mandatory.
    * Steps with type Heading must have step number that ends with .0 only. 
    * As steps with Heading type do no have a checkbox in the instance display of the procedure, there are just considered as headers and are mark completed automatically when its sub steps are all completed/executed/checked by clicking on checkbox.
    * For Step type Action, the content has to be provided in the format feasible to your commanding environment. It is plain text.
    * For Step type Warning and Caution, link to additional information need to be provided in the Reference column.
    * For Step type Decision, where it is needed to make a decision by executing another procedure from this procedure, all the necessary dependency procedures have to be stated in the content as descriptive as possible. Also for quick links, provide the dependency procedures index numbers in the Procedures field of the step.
    * Steps with type 'Action','Caution','Decision','Info','Record','Verify','Warning' should not end with .0
    * The last step should not be of type 'Heading' as this step is used to close the procedure instance.

* Role: It is the user call sign permitted to complete a given step. This field is mandatory.
* Content: It is the description of the given step. This field is mandatory.
* Reference: It is the url to external references. This field is not mandatory and can be empty.
    * Make sure the url is valid and accessible when you try it in a browser before adding it to the field. 
    * When you open a procedure instance, the link can be found when you click on 'Reference Link' in the step. 
    * Note:You will find Reference Link option in the step only if you have added the url in the Reference column for that step.
* Procedures: This field is not mandatory and can be empty if the step's content does not describe about it.
    * It can have index number of other procedures(mentioned in contents field of the step) to completed for completion of the step.
    * If there are more than one procedure to be referred, add the procedure index numbers delimited using comma(,).
    * The procedure instance displays links below the content for each index number.
    * If the index number is valid, it appears as a link and displays a dropdown with options to open a new instance, open latest instance, open live index and open archive index.
    * If the index number is not valid(does not exist in quantum), then it displays error message as "Procedure does not exist" as a tooltip.

