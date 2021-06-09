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
We can see the difference in above codes.