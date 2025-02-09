# FrameUp Videos Processor

FrameUp is a cutting-edge solution developed to meet the growing demand for video processing and image extraction. Initially conceptualized by FIAP X, the project was designed to process videos and generate a .zip file containing extracted frames. This simple yet innovative idea was presented during an investment round and received overwhelming approval from investors.

### FrameUp: Key Features  

FrameUp has evolved into a robust and feature-rich platform, addressing critical needs for scalability, security, and user experience. The current system includes the following capabilities:  

- **Scalability for High Demand:** FrameUp ensures no request is lost, even during peak usage, maintaining reliability under heavy workloads.  
- **Secure Access:** The platform is protected by a user authentication system requiring both a username and password, safeguarding user data and resources.  
- **Video Status Tracking:** Users can easily monitor the progress of their video processing through a dedicated status listing interface.  
- **Notifications:** In case of processing errors, the system promptly notifies users via email or other communication channels, ensuring transparency and a seamless experience.  
- **Logged-in User Area:** Users can update their profile information, including password and communication preferences (e.g., email notifications).  

These features demonstrate FrameUp's commitment to delivering a secure, scalable, and user-friendly solution for video-to-image processing.


# Services
## Order Service
FrameUp.OrderService is a comprehensive project designed to handle the processing of video orders efficiently and effectively. The project leverages the latest technologies and adheres to best practices to ensure high performance, scalability, and maintainability.

[Order Service Swagger UI](http://48.216.187.82:5003/swagger/index.html)

[Order Service Repository Here](https://github.com/Team-One-Pos-Tech/FrameUp.OrderService)

## Processing Service
The Processing Service is designed to process a video and extract thumbnails based on a given parameters. The video should be previously stored at a Bucket/BlobStorage and it expected to be done by FrameUp.OrderService

[Processing Service Repository Here](https://github.com/Team-One-Pos-Tech/FrameUp.ProcessService)

## IdentityService
IdentityService is a .NET service designed to manage client for a Snack Hub restaurant and Framup. This project includes an API, database context, and behavior tests to ensure the functionality of the system.

[IdentityService Swagger UI](http://20.242.144.191:5001/swagger/index.html)

[IdentityService Repository Here](https://github.com/Team-One-Pos-Tech/IdentityService)

## FrameUp Web App
The FrameUp Web App is an Angular-based application designed to serve as the primary client interface for FrameUp. Its main objective is to deliver an intuitive and engaging user experience, ensuring seamless interaction for FrameUp users.

[FrameUp Web App UI](http://frameup.avh8hkefa0cjbsf8.eastus.azurecontainer.io/)

[FrameUp Web App Repository Here](https://github.com/Team-One-Pos-Tech/FrameUp.webapp)