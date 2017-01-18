# REST Service:

Spring MVC is used for developing REST Service.

Spring Boot (With Embedded Tomcat) and Spring IO is used for easy Bootstrapping. 
More about [this](https://www.linkedin.com/pulse/simplify-spring-boot-development-using-io-naveen-chowdary?trk=prof-post)

# DB Layer:

# AWS S3:

AWS primarily exposes REST API for each of their services (S3, RDS, etc.,). There are wrappers built on top REST Service like AWS Console (Used by Admins), Command Line Interface (Devops & Developers) and SDK (Applications). COREAPI Service utilizes S3 to store profile pics and it uses Amazon SDK to interact with AWS S3 Service. 

### Steps for AWS S3 Access:
* **_Dependency management:_** Include AWS SDK BOM in dependency management and it in turn will manage the versions of all the dependencies.

* **_AWS S3 Service Client:_** Each AWS service has a service interface that has methods for each action in the service API and each service interface has a corresponding client builder you can use to construct an implementation of the service interface and a builder can create multiple clients with the same configuration. More about [this](http://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/creating-clients.html)

* _**AWS Credential Configuration:**_ We use default credential provider and in current scenario it is designed to pick credentials depending on Environment type. In a Dev/Localhost environment A Developer will generally install AWS CLI and configures these credentials. In a Test/Stage/Production IAM Role configured for the EC2 instance will provide credentials.
More about [this](http://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html)

# User Controller Design 
File Upload
ResponseBody vs ResponseEntity
File Download)

# Exception handling