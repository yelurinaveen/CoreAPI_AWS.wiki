REST Service is developed using Spring MVC.

Spring Boot (With Embedded Tomcat) and Spring IO is used for easy Bootstrapping. More about [this](https://www.linkedin.com/pulse/simplify-spring-boot-development-using-io-naveen-chowdary?trk=prof-post)

DB Layer

## AWS S3:

       AWS primarily exposes REST API for each of their services (S3, RDS, etc.,). There are wrappers built on top REST Service like AWS Console (Used by Admins), Command Line Interface (Devops & Developers) and SDK (Applications). COREAPI Service utilizes S3 to store profile pics and it uses Amazon SDK to interact with AWS S3 Service. 

### Steps for AWS S3 Access:
* _Dependency management:_ Include AWS SDK BOM in dependency management and it in turn will manage the versions of all the dependencies.

	`<dependencyManagement>`
	`<dependency>`
	    `<groupId>com.amazonaws</groupId>`
	    `<artifactId>aws-java-sdk-bom</artifactId>`
	    `<version>${aws-sdk-version}</version>`
	    `<type>pom</type>`
	    `<scope>import</scope>`
	`</dependency>	`
	`</dependencyManagement>`

	`<dependencies>`
	`<dependency>`
	    `<groupId>com.amazonaws</groupId>`
	    `<artifactId>aws-java-sdk-s3</artifactId>`
	`</dependency>`
	`</dependencies>`

* _AWS S3 Service Client:_ Each AWS service has a service interface that has methods for each action in the service API and each service interface has a corresponding client builder you can use to construct an implementation of the service interface.

User Controller Design (File Upload/ResponseBody vs ResponseEntity/File Download)
Exception handling