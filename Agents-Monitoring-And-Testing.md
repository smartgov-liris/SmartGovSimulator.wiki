In this section we will see an example of how we can monitor the [previously created geographical agent](Geographical-Agents) and ensure its behaviour is consistent.

# Concept
Until now, agents and behaviours are quite abstract in the sense that we don't have a "visual" output.

However, the implementation of a graphical interface to monitor agents is out of the scope of this low-level tutorial series.

Also, each scenarios and features presented in those tutorial have been unit tested. Even if the implementation of such tests is out of the scope of this documentation, this section will provide basic examples that could easily be used in JUnit tests.

The idea is that models could even be developed without any graphical interface, assuming that well designed unit tests on a few agents can make a sufficient proof for hundreds or thousands of agents working with the same behaviour, what is quite relevant in our *multi-agent* context.

# Computing indicators about the model
## Round length
As a reminder, our agent performs round trips between nodes 1 and 3 in the following graph:

<img src="geoGraph.png" width="200px"/>

so that it will cross once all the arcs of the graph.

From there, we can create in our main class a function to compute the total length of the round, in meters :
```java
private static double roundLength(SmartGov smartGov) {
    	double roundLength = 0;
    	for (Arc arc : smartGov.getContext().arcs.values()) {
    		roundLength += arc.getLength();
    	}
    	return roundLength;
    }
```

## Round time
Let's use it in our `main` function to compute a simulation time in ticks, and add a few logs : 
```java
public static void main(String[] args) {
    	// Create a TestContext instance.
    	TestContext context = new TestContext("./testConfig.properties");
    	
    	// Create a SmartGov instance from the previous context, that will
    	// load TestScenario
        SmartGov smartGov = new SmartGov(context);
        
        double roundLength = roundLength(smartGov);
        
        // Round time in seconds (agent speed = 1m/s, constant)
        double roundTime = roundLength / ((GeoAgentBody) context.agents.get("1").getBody()).getSpeed();
        
        // Round time in ticks. Adds one tick to be sure that the agent reach the final node.
        int roundTimeInTicks = (int) Math.floor(roundTime / SmartGov.getRuntime().getTickDuration()) + 1;
        
        System.out.println("Round length : " + roundLength);
        System.out.println("Round time in seconds : " + roundTime);
        System.out.println("Round time in ticks : " + roundTimeInTicks);
        
        
        // Run the simulation for one round
        SmartGov.getRuntime().start(roundTimeInTicks);
    }
```

We get the following output : 
```
15:53:13.951 [main] INFO  smartgov.SmartGov - Loading config from ./testConfig.properties
15:53:13.955 [main] INFO  smartgov.SmartGov - Starting SmartGov
15:53:13.956 [main] INFO  smartgov.SmartGov - Loading World for GeoScenario
15:53:13.957 [main] INFO  smartgov.SmartGov - 4 nodes added to SmartGovContext
15:53:13.959 [main] INFO  smartgov.SmartGov - 4 arcs added to SmartGovContext
15:53:13.959 [main] INFO  smartgov.SmartGov - Creating the simulation Graph
15:53:13.971 [main] INFO  smartgov.SmartGov - 1 agents added to SmartGovContext
15:53:13.972 [main] INFO  smartgov.SmartGov - Time to process simulation creation: 15 ms.
Round length in meters : 1045.5106645767685
Round time in seconds : 1045.5106645767685
Round time in ticks : 1046
15:53:13.972 [main] INFO  smartgov.core.main.SimulationRuntime - Start simulation
15:53:13.989 [Thread-1] INFO  smartgov.core.main.SimulationRuntime - Stop simulation after 1046 ticks.
```

# Monitor the agent using listeners
Let's create a function to print a log when the agent reach a node : 
```java
    private static void registerAgentListener(MovingAgentBody agentBody) {
    	agentBody.addOnNodeReachedListener(new EventHandler<NodeReachedEvent>() {

			@Override
			public void handle(NodeReachedEvent event) {
				System.out.println("Node " + event.getNode().getId() + " reached at tick " + SmartGov.getRuntime().getTickCount());
			}
    		
    	});
    }
```

And call it from our main, before starting the simulation : 
```java
public static void main(String[] args) {
    	// Create a TestContext instance.
    	TestContext context = new TestContext("./testConfig.properties");
    	
    	// Create a SmartGov instance from the previous context, that will
    	// load TestScenario
        SmartGov smartGov = new SmartGov(context);
        
        double roundLength = roundLength(smartGov);
        
        // Round time in seconds (agent speed = 1m/s, constant)
        double roundTime = roundLength / ((GeoAgentBody) context.agents.get("1").getBody()).getSpeed();
        
        // Round time in ticks. Adds one tick to be sure that the agent reach the final node.
        int roundTimeInTicks = (int) Math.floor(roundTime / SmartGov.getRuntime().getTickDuration()) + 1;
        
        System.out.println("Round length in meters : " + roundLength);
        System.out.println("Round time in seconds : " + roundTime);
        System.out.println("Round time in ticks : " + roundTimeInTicks);

        registerAgentListener((GeoAgentBody) context.agents.get("1").getBody());
        
        // Run the simulation for one round
        SmartGov.getRuntime().start(roundTimeInTicks);
    }
```
And here is the kind of output we get : 
```
16:01:23.460 [main] INFO  smartgov.SmartGov - Loading config from ./testConfig.properties
16:01:23.463 [main] INFO  smartgov.SmartGov - Starting SmartGov
16:01:23.464 [main] INFO  smartgov.SmartGov - Loading World for GeoScenario
16:01:23.466 [main] INFO  smartgov.SmartGov - 4 nodes added to SmartGovContext
16:01:23.467 [main] INFO  smartgov.SmartGov - 4 arcs added to SmartGovContext
16:01:23.467 [main] INFO  smartgov.SmartGov - Creating the simulation Graph
16:01:23.479 [main] INFO  smartgov.SmartGov - 1 agents added to SmartGovContext
16:01:23.479 [main] INFO  smartgov.SmartGov - Time to process simulation creation: 15 ms.
Round length in meters : 1045.5106645767685
Round time in seconds : 1045.5106645767685
Round time in ticks : 1046
16:01:23.480 [main] INFO  smartgov.core.main.SimulationRuntime - Start simulation
Node 2 reached at tick 367
Node 3 reached at tick 592
Node 3 reached at tick 592
Node 4 reached at tick 855
Node 1 reached at tick 1045
Node 1 reached at tick 1045
16:01:23.496 [Thread-1] INFO  smartgov.core.main.SimulationRuntime - Stop simulation after 1046 ticks.
```

The output seems consistent again, considering that : 
- the very first *node reached event* on Node 1 is not caught, because the event is sent when the behaviour is initialized and our listener has been registered after.
- When the *shuttle* reaches its destination, two *node reached events* are triggered on the same node : once when it is reached as the destination of the shuttle, and one more as the origin, even if the shuttle has not moved physically.

## Conclusion
Such mechanism can easily be used to perform unit tests and ensure that the simulation is running as you want. For example, you could even compute the exact number of ticks between each node at a given speed to write some assets.

The idea is that if an agent successfully move between 4 nodes, 100 agents in a 10.000 nodes graph will do the same.
