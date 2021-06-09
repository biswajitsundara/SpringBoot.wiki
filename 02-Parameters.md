Let's see how can we pass parameters from the request to the apis.

## The Application
<pre>
package com.wishingapi;

@SpringBootApplication
public class WishingApiApplication {

	public static void main(String[] args) {
		SpringApplication.run(WishingApiApplication.class, args);
	}
}
</pre>

## The Controller
<pre>
package com.wishingapi;

@RestController
public class WishController {

	@GetMapping("/goodmorning/{city}")
	public String goodMorningCity(@PathVariable String city) {
		return "Good Morning " +city;
	}

	@GetMapping("/goodnight")
	public String goodNightUser(@RequestParam(value="name") String name) {
		return "Good night User "+name;
	}
}
</pre>

## Path Parameters
* Path parameters are separated by slash in the resource url
* The `@PathVariable` annotation reads the variable from the request url
* The path variables will be within curly braces `{city}` 
* When someone hits the url `http://localhost:8080/goodmorning/chennai`
* Then it will read `chennai` from the url and pass the same to the request handler method
* The response here will be `Good morning chennai`

## Request Parameters
* Request parameters are denoted with `?key=value` in the resource url
* @RequestParam annotation reads the request parameter from the request url
* When someone hits the url `http://localhost:8080/goodnight?name=Biswajit`
* Then it will be injected to the request handler method
* The response here will be `Good night User Biswajit`

