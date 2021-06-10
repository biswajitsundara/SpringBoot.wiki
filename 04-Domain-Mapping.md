We can make use of the pojo classes to post or retrieve responses. Lets look at an example below.


## Greeting Class
<pre>
package com.greetingapi;

@Component
public class Greeting {

	private int id;
	private String message;

	public int getId() {
		return id;
	}
	public void setId(int d) {
		this.id = d;
	}
	public String getMessage() {
		return message;
	}
	public void setMessage(String message) {
		this.message = message;
	}
}
</pre>

## The controller
<pre>
package com.greetingapi;

@RestController
public class GreetingController {

	@Autowired
	Greeting greeting;

	@GetMapping("/message")
	public Greeting getMessage() {
		greeting.setId((int)(Math.random()*100));
		greeting.setMessage("Hey there, you have won 500$ cash back");
		return greeting;
	}

	@PostMapping("/addmessage")
	public Greeting addMessage(@RequestBody Greeting greeting) {
		return greeting;
	}

	@PostMapping("/addmessages")
	public List<Greeting> addMessage1(@RequestBody List<Greeting> greeting) {
		return greeting;
	}

	@PostMapping("/postmessages")
	public String addMessage2(@RequestBody List<Greeting> greeting) {
		return greeting.get(0).getMessage() + " " + greeting.get(1).getMessage();
	}
}

</pre>

## The Application
<pre>
package com.greetingapi;

@SpringBootApplication
public class GreetingApiApplication {

	public static void main(String[] args) {
		SpringApplication.run(GreetingApiApplication.class, args);
	}
}

</pre>

## Explanation
* Use `@Component` so it will be auto detected
* Here the data is mapped to the Object of Greeting class
* Spring boot uses inbuilt jackson library to convert java objects into json and vice versa
* You will notice we are returning java objects but we will get json response
* Similarly we will post json body and it will be converted to java object

## addmessages API

* EndPoint = http://localhost:8080/addmessages 
* Method = POST
* Payload = 
 <pre>   
  [ {
    "id": 123,
    "message": "hello"
    },

    {
    "id": 125,
    "message": "hi"
    } ] 
 </pre> 
* Response : same json

## addmessage API
* EndPoint = http://localhost:8080/addmessage 
* Method = POST
* Payload = 
 <pre>   
  {
    "id": 123,
    "message": "hello"
  }
 </pre> 
* Response : same json

## Notes
* Use the same payload for `postmessages`
* We can pass single message to the end point `addmessages` but it will have to array of one element
<pre>
  [  {
    "id": 123,
    "message": "hello"
   }
  ]
</pre>

