## What is the difference between @Controller & @RestController
* If we use @Controller then we will have to mention @ResponseBody
* Incase of @RestController the @ResponseBody is activated by default and we don't have to use it
* When we use @RestController then its clear that we are talking about Restful services
* If we use @RestController we cannot return a view (By using ViewResolver in Spring/Spring Boot) 
* If we use @Controller we can return a view in Spring web MVC
<br>
<b>Example 1: Using RestController</b>
<pre>
@RestController
public class WishController {

   @GetMapping("/goodmorning/{city}")
   public String goodMorningCity(@PathVariable String city) {
	return "Good Morning " +city;
   }
}
</pre>

<b>Example 2: Using Controller</b>
<pre>
@Controller
public class WishController {

   @ResponseBody
   @GetMapping("/goodmorning/{city}")
   public String goodMorningCity(@PathVariable String city) {
	return "Good Morning " +city;
   }
}
</pre>
We can see the difference in above codes. @RestController is a good choice if we are developing REST services. 

## Difference between @RequestMapping & @GetMapping
* Both annotations are used to map request handler paths onto specific handler methods
* @RequestMapping annotation is lengthy and requires more typing than @GetMapping method
* @GetMapping is a composed annotation that acts as a shortcut for @RequestMapping
* Best practice is to use `@RequestMapping at class level` and `@GetMapping at method-level`

<b>Example1</b>
<pre>
@RestController
public class AttendanceController {

	@GetMapping("/present")
	public String prsent() {
		return "Student is present";
	}
	
	@RequestMapping(method = RequestMethod.GET, value="/absent")
	public String absent() {
		return "Student is absent";
	}
}
</pre>

<b>Example2</b>
<pre>
@RestController
@RequestMapping(value="/api/v1/attendance")
public class AttendanceController {

	@GetMapping("/present")
	public String prsent() {
		return "Student is present";
	}
	
	@GetMapping("/absent")
	public String absent() {
		return "Student is absent";
	}
}
</pre>