Welcome to the bizProcess wiki!

This wiki describes how business processes may be represented using UTP.

A process flow in BVR can be represented like this:

<img width="1505" height="267" alt="image" src="https://github.com/user-attachments/assets/3f1c4750-0f67-4872-addc-3619f9fb1b57" />

The (generic) output from each step is the input to the next set and serves to create the dependencies between the steps.

Inside each table that represents a step you are free to add detailed conditions and actions that perform the work in each step.

If a step requires interaction with a human (or some other asynchronous process) then the <async> UTP may be used

