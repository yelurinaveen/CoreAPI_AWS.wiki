# REST Service:

Spring MVC is used for developing REST Service.

Spring Boot (With Embedded Tomcat) and Spring IO is used for easy Bootstrapping. 
More about [this](https://www.linkedin.com/pulse/simplify-spring-boot-development-using-io-naveen-chowdary?trk=prof-post)

By default the REST Service accepts JSON data and return JSON response. However in case of profile pic upload and download it is handled differently.

File upload is handled through Spring MultiPartFile with file size limit configured as 4MB.
File download is tricky as it has to return image/jpeg or json(for errors). Hence ResponseEntity is used to return response with different content type.

# DB Layer: 

MySQL configured in AWS RDS is used as Database. Connecting to it is similar to any other Database connection my mentioning Driver, URL(Host &  Port) and Credentials.

Hibernate is the JPA provider with Apache DBCP for connection pooling. Most of the [DB Configuration](https://github.com/yelurinaveen/CoreAPI_AWS/blob/master/src/main/java/com/adiye/happyhome/coreapi/utils/DBConfiguration.java) is pretty straight forward.

# AWS S3:

AWS primarily exposes REST API for each of their services (S3, RDS, etc.,). There are wrappers built on top REST Service like AWS Console (Used by Admins), Command Line Interface (Devops & Developers) and SDK (Applications). COREAPI Service utilizes S3 to store profile pics and it uses Amazon SDK to interact with AWS S3 Service. 

### Steps for AWS S3 Access:
* **_Dependency management:_** Include AWS SDK BOM in dependency management and it in turn will manage the versions of all the dependencies.

* **_AWS S3 Service Client:_** Each AWS service has a service interface that has methods for each action in the service API and each service interface has a corresponding client builder you can use to construct an implementation of the service interface and a builder can create multiple clients with the same configuration. More about [this](http://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/creating-clients.html)

* _**AWS Credential Configuration:**_ We use default credential provider and in current scenario it is designed to pick credentials depending on Environment type. In a Dev/Localhost environment A Developer will generally install AWS CLI and configures these credentials. In a Test/Stage/Production IAM Role configured for the EC2 instance will provide credentials.
More about [this](http://docs.aws.amazon.com/sdk-for-java/v1/developer-guide/credentials.html)

# Exception handling: 
[Controller Advice](https://github.com/yelurinaveen/CoreAPI_AWS/blob/master/src/main/java/com/adiye/happyhome/coreapi/exception/CoreAPIExceptionHandler.java) is created to handle exceptions at Global level and it does multiple ExceptionHandlers for each of the error types. The idea is to catch exception and return [Custom Error Response](https://github.com/yelurinaveen/CoreAPI_AWS/blob/master/src/main/java/com/adiye/happyhome/coreapi/exception/ErrorInfo.java) for each of the Exceptions.
More about [this](https://spring.io/blog/2013/11/01/exception-handling-in-spring-mvc)