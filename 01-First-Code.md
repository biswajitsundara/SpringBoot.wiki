As we know to start a project, go to spring initializr and select the dependency `Spring Web` Then import the project to `sts`

## The Application
* This is the main application file
* During the run time it will check the annotation @SpringBootApplication and consider it as the main file.
* The `SpringApplication.run` accepts two arguments -- one is `class file name` & then String `run time arguments`
<pre>
package com.helloapi;

@SpringBootApplication
public class HelloApiApplication {

	public static void main(String[] args) {
		SpringApplication.run(HelloApiApplication.class, args);
	}

}
</pre>


## The Controller
* RestController annotation is used to create RESTful web services using Spring MVC.
* Spring RestController takes care of mapping request data to the defined request handler method
* Means when someone hits the endpoint `hi` the controller will invoke the method `hi()`
* Once response body is generated from the handler method, it converts it to `JSON` or `XML` response.
<pre>
package com.helloapi;

@RestController
public class HelloController {

	@GetMapping("/hi")
	public String hi(){
		return "Hi User";
	}

	@GetMapping("/hello")
	public String hello(){
		return "Hello User";
	}
}
</pre>

## Run the App
* Right click on the project -> Run As -> Spring Boot App
* In the console we will see something like this - Tomcat started on port(s): 8080 (http)
* That means the embeded tomcat server is started at port 8080
* Then at the last we will see something - Completed initialization in 0 ms

## Test the App
* Open Google chrome or any other browser
* Hit the url `http://localhost:8080/hi`
* Hit the url `http://localhost:8080/hello`
* You will see its returning the `hi user`/`hello user`

## Note
* If you notice, the controller and the app files are under the same package
* That's not possible to organize in large projects, however the app file should be at the root folder, else it will not work



Hurrah! we are done with our first spring boot app.