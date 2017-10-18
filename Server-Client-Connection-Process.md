# New Session with client secrets disabled

To connect to the server, connect to the WebSocket url the server is running on. For this example, `localhost:8080` will be used and a Ruby WebSocket client will be used for demo purposes.

```
ws = WebSocket::Client::Simple.connect 'ws://localhost:8080/ws'
```

Once the client connects, a welcoming message consisting of the `SessionToken` will be sent. It will look like this:
```
KjIQhKUPNrvHkUHv1VySBg==
```
Save this token. It will be required to be attached to every message sent to the server.

From this point on you can begin sending/receiving messages to the server. 

# Resuming a Session
When a WebSocket connection is closed, the session state is maintained for a period of time determined by the application configuration. 

tbd

# Sending Messages

In order to send messages, a route must be defined so the server knows the destination controller and method to handle the incoming message. Consider this example application:
```
// Controller definition
type ExampleController struct {}

// Method implementation for a controller
func (c *ExampleController) PrintFooParameterToConsole(req *buddy.Request) {
  fmt.Println(req["foo"])
}

func main() {
  // Route registration in the form of endpoint, controller, method, and whether the endpoint requires streaming
  buddy.Add("print_foo_param", ExampleController{}, "PrintFooParameter", false)
}
```

In order to send a message to this endpoint, all we need to do is specify the endpoint in our message. Messages for carrot take on the following form:
```
{
	"session_token": "KjIQhKUPNrvHkUHv1VySBg==",
	"endpoint": "print_foo_param",
	"params": {
		"foo": "bar"
	}
}
```

If this message is sent to the server over the WebSocket connection established, it will create a new instance of the `ExampleController` and route the message to the `PrintFooParam` function. Inside the function, we will log the value of the `foo` parameter to the server log. 

# Receiving Messages

# Controller Types

## EventController

## StreamController