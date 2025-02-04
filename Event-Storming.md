# Event Storming

The image represents the final result of an **Event Storming** session for the FrameUp project, divided into three main areas: **User**, **Order**, and **Processing**. Each area contains events, commands, and well-defined rules, illustrating the complete system workflow.  

![Grupo 1 - Pos Tech - Frame 1](https://github.com/user-attachments/assets/cc5aef3d-9b9e-4b3a-9a93-6aa72a431da0)

1. **User:**  
   - Represents initial interactions, such as login/authentication and video uploads.  
   - Includes validations for authentication and actions that initiate the processing.  
   - Events and commands related to the interface and direct user actions are highlighted.  

2. **Order:**  
   - Acts as the intermediary to manage and track the status of requests.  
   - Contains events that register status changes, such as "processing" or "completed."  
   - Business rules, like notifications in case of failures, are applied here.  

3. **Processing:**  
   - Focuses on the technical stages of video handling.  
   - Covers actions like image extraction, .zip file generation, and making the file available for download.  
   - Includes events to handle errors and finalize the processing.  

The diagram details the dependencies and information flow between the modules, emphasizing a scalable and event-driven system.  

Access all process of Event Storming [here](https://miro.com/app/board/uXjVKUq0krI=/?moveToWidget=3458764615878785886&cot=14)