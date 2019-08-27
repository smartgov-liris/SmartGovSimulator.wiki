# Running simulations

Until now, you should be able to [instantiate a SmartGov instance](Create-a-SmartGov-project) that loads a `Scenario` with Nodes, Arcs and Agents as explained in the [previous sections](Simple-Graph).

Now that we have agents that can *live*, we will see how to run a simulation.

## Run a simulation

To run a simulation for a given amount of *ticks*, just modify your main function as follow : 
```java
public static void main(String[] args) {
    // Create a TestContext instance.
    TestContext context = new TestContext("./testConfig.properties");
    	
    // Create a SmartGov instance from the previous context, that will
    // load TestScenario
    SmartGov smartGov = new SmartGov(context);
        
    // Run the simulation for 20 ticks
    SmartGov.getRuntime().start(20);
}
```
You should now get such an output : 
```
14:26:03.942 [main] INFO  smartgov.SmartGov - Loading config from ./testConfig.properties
14:26:03.944 [main] INFO  smartgov.SmartGov - Starting SmartGov
14:26:03.945 [main] INFO  smartgov.SmartGov - Loading World for TestScenario
14:26:03.946 [main] INFO  smartgov.SmartGov - 5 nodes added to SmartGovContext
14:26:03.946 [main] INFO  smartgov.SmartGov - 10 arcs added to SmartGovContext
14:26:03.955 [main] INFO  smartgov.SmartGov - Creating the simulation OrientedGraph
14:26:03.960 [main] INFO  smartgov.SmartGov - 2 agents added to SmartGovContext
14:26:03.960 [main] INFO  smartgov.SmartGov - Time to process simulation creation: 15 ms.
14:26:03.961 [main] INFO  smartgov.core.main.SmartGovRuntime - Start simulation
14:26:03.963 [Thread-1] INFO  smartgov.core.main.SmartGovRuntime - Stop simulation after 20 ticks.
```
But we have no idea about what our shuttles are doing. Let's see how we can monitor them using Events.

## Monitoring shuttles using Events

Nodes, Arcs and Agents can handle many events, that will be described in detail later.

For now, we will focus on Agents' DestinationReachedEvent and NodeReachedEvent to monitor the trajectory of our shuttles.

To do so, create the following function in your `TestScenario` : 
```java
private void registerShuttleListeners(ShuttleBody shuttleBody) {
	shuttleBody.addOnDestinationReachedListener(new EventHandler<DestinationReachedEvent>(){

		@Override
		public void handle(DestinationReachedEvent event) {
			System.out.println(
					"[" + SmartGov.getRuntime().getTickCount() + "] "
					+ shuttleBody.getAgent().getId()
					+ " : Reached Destination "
					+ event.getNode().getId());
		}
		
	});
	
	shuttleBody.addOnNodeReachedListener(new EventHandler<NodeReachedEvent>(){

		@Override
		public void handle(NodeReachedEvent event) {
			System.out.println(
					"[" + SmartGov.getRuntime().getTickCount() + "] "
					+ shuttleBody.getAgent().getId()
					+ " : Reached node "
					+ event.getNode().getId());
		}
		
	});
}
```
and call it from your `buildAgents` function : 
```java
@Override
public Collection<Agent> buildAgents(SmartGovContext context) {
	// New body for the first shuttle
	ShuttleBody shuttleBody = new ShuttleBody();
	// Register event handlers
	registerShuttleListeners(shuttleBody);
	
	// The first shuttle will perform round trips between nodes 1 and 5.
	ShuttleAgent shuttle1 = new ShuttleAgent(
			"1",
			shuttleBody,
			new ShuttleBehavior(
					shuttleBody,
					context.nodes.get("1"),
					context.nodes.get("5"),
					(TestContext) context)
			);
	
	// New body for the second shuttle
	shuttleBody = new ShuttleBody();
	// Register event handlers
	registerShuttleListeners(shuttleBody);
	
	// The first shuttle will perform round trips between nodes 2 and 4.
	ShuttleAgent shuttle2 = new ShuttleAgent(
			"2",
			shuttleBody,
			new ShuttleBehavior(
					shuttleBody,
					context.nodes.get("2"),
					context.nodes.get("4"),
					(TestContext) context)
			);
	
	return Arrays.asList(shuttle1, shuttle2);
}
```

Now, run the application, and here is the kind of output you should obtain : 
```
15:06:36.557 [main] INFO  smartgov.SmartGov - Loading config from ./testConfig.properties
15:06:36.559 [main] INFO  smartgov.SmartGov - Starting SmartGov
15:06:36.560 [main] INFO  smartgov.SmartGov - Loading World for TestScenario
15:06:36.561 [main] INFO  smartgov.SmartGov - 5 nodes added to SmartGovContext
15:06:36.561 [main] INFO  smartgov.SmartGov - 10 arcs added to SmartGovContext
15:06:36.562 [main] INFO  smartgov.SmartGov - Creating the simulation OrientedGraph
[0] 1 : Reached node 1
[0] 2 : Reached node 2
15:06:36.576 [main] INFO  smartgov.SmartGov - 2 agents added to SmartGovContext
15:06:36.576 [main] INFO  smartgov.SmartGov - Time to process simulation creation: 16 ms.
15:06:36.576 [main] INFO  smartgov.core.main.SmartGovRuntime - Start simulation
[0] 1 : Reached node 2
[0] 2 : Reached node 3
[1] 1 : Reached Destination 5
[1] 1 : Reached node 5
[1] 1 : Reached node 5
[1] 2 : Reached Destination 4
[1] 2 : Reached node 4
[1] 2 : Reached node 4
[2] 1 : Reached node 3
[2] 2 : Reached node 1
[3] 1 : Reached Destination 1
[3] 1 : Reached node 1
[3] 1 : Reached node 1
[3] 2 : Reached Destination 2
[3] 2 : Reached node 2
[3] 2 : Reached node 2
[4] 1 : Reached node 2
[4] 2 : Reached node 3
[5] 1 : Reached Destination 5
[5] 1 : Reached node 5
...
```
If we sum up, the shuttle 1 does : 
- 1 -> 2 -> 5
- 5 -> 3 -> 1

And shuttle 2 does : 
- 2 -> 3 -> 4
- 4 -> 1 -> 2

What is perfectly consistent with our test graph : 

<img src="simpleGraph.png" alt="Simple Graph Example" width="250"/>

## Monitoring shuttle using JSON outputs

The previous approach is quite verbose and not really readable, even if it can be useful to handle events programmatically and to perform [JUnit](https://junit.org/junit5/) tests for example.

Using JSON outputs can be a smarter approach in some cases. Actually, Arcs, Nodes and Agents are compliant with the Jackson library, and you are free to use [Jackson](https://github.com/FasterXML/jackson-databind) annotations in your extending classes.

First, add the Jackson dependency to your `build.gradle` :
```
dependencies {
    ...
    implementation 'com.fasterxml.jackson.core:jackson-databind:2.9.9'
    ...
}
```

Now create the `registerJsonOutputListeners` function, that will print the Agent state at each `DestinationReachedEvent` : 
```java
private void registerJsonOutputListeners(ShuttleBody shuttleBody) {
	shuttleBody.addOnDestinationReachedListener(new EventHandler<DestinationReachedEvent>(){
			
		@Override
		public void handle(DestinationReachedEvent event) {
			ObjectMapper mapper = new ObjectMapper();
			try {
				System.out.println(
						"[" + SmartGov.getRuntime().getTickCount() + "] "
						+ mapper.writeValueAsString(shuttleBody.getAgent()));
			} catch (JsonProcessingException e) {
				e.printStackTrace();
			}
		}
		
	});
}
```
And replace the calls to `registerShuttleListeners` by this new function in your `buildAgents` function, in the `TestScenario`.

You should now have such an output : 
```
[1] {"id":"1","body":{"plan":{"nodes":["1","2","5"],"currentNode":"5","currentArc":"2"}},"behavior":{"origin":"1","destination":"5"}}
[1] {"id":"2","body":{"plan":{"nodes":["2","3","4"],"currentNode":"4","currentArc":"5"}},"behavior":{"origin":"2","destination":"4"}}
[3] {"id":"1","body":{"plan":{"nodes":["5","3","1"],"currentNode":"1","currentArc":"8"}},"behavior":{"origin":"5","destination":"1"}}
[3] {"id":"2","body":{"plan":{"nodes":["4","1","2"],"currentNode":"2","currentArc":"1"}},"behavior":{"origin":"4","destination":"2"}}
[5] {"id":"1","body":{"plan":{"nodes":["1","2","5"],"currentNode":"5","currentArc":"2"}},"behavior":{"origin":"1","destination":"5"}}
[5] {"id":"2","body":{"plan":{"nodes":["2","3","4"],"currentNode":"4","currentArc":"5"}},"behavior":{"origin":"2","destination":"4"}}
...
```

As before, the nodes "plan" and "behavior" are consistent.
A main interest of those JSON serializations is that you can easily write them to files to apply external processes, or even send them dynamically to Web applications.