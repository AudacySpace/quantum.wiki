## Procedure Sections
* A procedure section is a list of steps to be executed to complete. 
* Any x.0 step in a procedure is considered as a section heading.
* Sections can have sub sections with step number x.x.0.
* A section is completed when all its steps or sub sections are completed.A sub section is completed when all its steps are completed.
* On completion of a section or a sub section, the UTC timestamp is displayed on the step in the Info column. 

## Procedure Steps
A step can be a task to be executed, an information to be read, a decision to be made, a value to be recorded or verified. All the steps have a background color blue when not marked. Color changes on green when step is completed. A step completion is marking the checkbox displayed in each step of a procedure instance. These checkboxes are enabled based on user role.

## Step Types
Below are the step types used in a procedure in Quantum:

1. Heading: This step is a heading for a section or a sub section. 
    * The steps which have step number as x.0 or x.x.0 are considered as heading type steps. 
    * The content of this step type is text. 
    * This step is marked as completed automatically when all its child steps are completed.

2. Action: This step is used to tell the operator to perform an action.
    * The action examples are sending a command to a satellite or ground station for example. 
    * The content of the step needs to identify the command to be sent, any command arguments and the anticipated response. 
    * This step is marked completed when the operator has sent the command and received a response.

3. Warning: This step is used to provide information on a situation that can result in physical harm to a human.
    * For example, it could remind the operator to make sure no person is located within the “stay out zone” around a teleport antenna before commanding the antenna to move into a new direction. 
    * The content of a warning step can contain text, links to additional information.
    * This step is marked completed when the operator has reviewed the provided information and taken necessary action.

4. Caution: This step provides information on a situation that can result in damaged equipment.
    * For example, it could remind the operator to make sure not to command the satellite to extend solar arrays unless it is an open area with no obstructions. 
    * The content of a caution step can contain text, links to additional information.
    * This step is marked completed when the operator has reviewed the provided information and taken necessary action.

5. Record: This step prompts the operator to record a value from telemetry. 
    * All record steps have an input field to enter the telemetry value to be recorded.
    * This step is completed when the desired telemetry value is recorded in the input field.

6. Verify: This step prompts the operator to verify that a given telemetry channel value of condition is as expected. 
    * It has text instructions.
    * This step is marked completed when the text instructions are followed to verify a condition.

7. Decision: This step gives instruction on what to do based on a set of conditions. 
    * It has text instructions on what condition to check and what to do next in case of certain determinations.
    * It can contain a link to the appropriate procedure and step.
    * This step is marked completed when the necessary procedure steps in the decision process are completed.

8. Info: This step gives text information. The operator acknowledges s/he has read the info by completing the step.
   