## **This page is deprecated and will be updated, please disregard all**
- This page shows a high-level overview of how the **messages** package works

## Component Relationship
This is a basic, non-standard UML diagram showing the basic relationships between classes/modules.  

![messages_architecture](https://user-images.githubusercontent.com/18299151/48642970-738ee400-e9ef-11e8-9a4e-b092fbe08202.png)

## Sequence Diagram 
### CLI Use
The sequence of events and life-cycle of objects when sending a message via the CLI.
![messages_sequence_cli](https://user-images.githubusercontent.com/18299151/48645378-92dd3f80-e9f6-11e8-82a1-7e83db9b5668.png)

### Program/REPL Use
The sequence of events and life-cycle of objects when sending a message via the REPL or in a program.  Note the frame at the bottom depicting an **asynchronous** invocation.

![messages_sequence_program](https://user-images.githubusercontent.com/18299151/48646659-8c50c700-e9fa-11e8-91fd-1706f63b28f1.png)