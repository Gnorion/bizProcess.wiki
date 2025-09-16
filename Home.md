Welcome to the bizProcess wiki!

This wiki describes how business processes may be represented using UTP.

## A Simple Process Flow
A process flow in BVR can be represented like this:

<img width="1505" height="267" alt="image" src="https://github.com/user-attachments/assets/3f1c4750-0f67-4872-addc-3619f9fb1b57" />

The (generic) output from each step is the input to the next set and serves to create the dependencies between the steps.

Inside each table that represents a step you are free to add detailed conditions and actions that perform the work in each step.

## A flow that interacts with a human
If a step requires interaction with a human (or some other asynchronous process) then the <async> UTP may be used.

An asynchronous process would be trigger that would interact with the user to present the dialog and return the results to the process (which would hibernate until that data was received)

For example:

<img width="1326" height="516" alt="image" src="https://github.com/user-attachments/assets/ce2293b9-555f-4f07-92a4-1d4cde8bf941" />

The content of the UTP Table might look something like this where each row in the action section defines a different property of each field list across the columns:

<img width="989" height="611" alt="image" src="https://github.com/user-attachments/assets/1344859c-4eaa-439c-bafc-c2cad23f5763" />

This basically defines the content and structure of a dialog with a human.

The actual rendering of this would depend on which device (phone, tablet, laptop, desktop, browser etc) was being used.


Any number of columns can be added for each piece of data that needs to be gathered. Any number of rows can be added to accommodate additional properties of the fields.

## A more complex flow with branching

<img width="1299" height="531" alt="image" src="https://github.com/user-attachments/assets/ce85ae5c-87e7-4c29-a800-00e6fdbdad9f" />


The UTP that specifies the branching logic might look like this:

<img width="564" height="302" alt="image" src="https://github.com/user-attachments/assets/4a9a1198-e808-460a-8b31-909f64182955" />

## A more complex branching UTP that invokes a function

<img width="694" height="341" alt="image" src="https://github.com/user-attachments/assets/814b6cd3-6531-4349-b055-6d243b7390b0" />





