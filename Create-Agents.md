# Create Agents

Low level agents interact with Nodes and Arcs. They behaves according to an implemented behaviour. This section will explain how to instantiate them and implement some behaviors.

# Table of contents
1. [Example](#Example)
2. [Agent Hierarchy](#agent-hierarchy)
3. [Shuttle Behavior](#shuttle-behavior)
4. [Shuttle Body](#shuttle-body)
5. [Shuttle Agent](#shuttle-agent)
6. [Build Agents](#build-agents)

## Example
Let's create agents that move in the graph below, that has been implemented in the [previous section](Simple-Graph) : 

<img src="simpleGraph.png" alt="Simple Graph Example" width="250"/>

For the purpose of this example, we will start by creating *shuttle* agents that perform round trips between two given nodes, using the shortest path.

## Agent hierarchy


Because shuttles are object moving in the graph, we will use the available "moving" classes.
- `ShuttleAgent`, child of `MovingAgent`
- `ShuttleAgentBody`, child of `MovingAgentBody`
- `ShuttleBehavior`, child of `MovingBehavior`

## Shuttle Behavior
Create a new `ShuttleBehavior` class.

### Constructor
For now, let's just build a constructor that take our `TestContext` (created in [a previous section](Create-a-SmartGov-project) and our `ShuttleBody` (we will create it just after) as arguments.

`node1` and `node2` are the nodes between which our shuttle will do round trips. At initialization, they will be used respectively as `origin` and `destination` of the `MovingBehavior` instance, and the body's plan will be updated with the shortest path between those nodes.
```java
public class ShuttleBehavior extends MovingBehavior {
	
	public ShuttleBehavior(ShuttleBody agentBody, Node node1, Node node2, TestContext context) {
		super(agentBody, node1, node2, context);
	}
}
```

### provideAction

If your using an IDE, it should automatically add the unimplemented `provideAction` function. For now, we will complete it as follow : 
```java
@Override
public MoverAction provideAction() {
	return MoverAction.MOVE();
}
```
This means that, for now, whatever the environment conditions are, our shuttle will move at each simulation tick. How exactly the shuttle move will be defined after in the `ShuttleBody` class.

### Refresh behavior
When our shuttle reach its destination, we want it to go back to its origin by the shortest path. The simpler way to implement that is using the provided *events* of the `MovingAgentBody`. All the available events are describe in detail in the [event section](). For now, let's implement an `EventHandler` that refresh the shuttle trajectory when it has reached its destination. In the `ShuttleBehavior` class, create the following function : 
```java
private void registerDestinationReachedListener(ShuttleBody agentBody) {
	agentBody.addOnDestinationReachedListener(new EventHandler<DestinationReachedEvent>() {
		@Override
		public void handle(DestinationReachedEvent event) {
			// On destination reached, invert origin and destination to do the return trip
			// The agentBody's plan will be updated accordingly to find the shortest path
			// from the new origin to the new destination.
			refresh(getDestination(), getOrigin());
		}
		
	});
}
```
> Make sure that the `import` statement of `EventHandler` is `import smartgov.core.events.EventHandler;`

And call it from the constructor : 
```java
public ShuttleBehavior(MovingAgentBody agentBody, Node node1, Node node2, TestContext context) {
	super(agentBody, node1, node2, context);
	registerDestinationReachedListener(agentBody);
}
```
### Complete Behavior class
This is how your `ShuttleBehavior` class should look like for now : 
```java
public class ShuttleBehavior extends MovingBehavior {
	
	public ShuttleBehavior(MovingAgentBody agentBody, Node node1, Node node2, TestContext context) {
		super(agentBody, node1, node2, context);
		registerDestinationReachedListener(agentBody);
	}

	private void registerDestinationReachedListener(MovingAgentBody agentBody) {
		agentBody.addOnDestinationReachedListener(new EventHandler<DestinationReachedEvent>() {

			@Override
			public void handle(DestinationReachedEvent event) {
				// On destination reached, invert origin and destination to do the return trip
				// The agentBody's plan will be updated accordingly to find the shortest path
				// from the new origin to the new destination.
				refresh(getDestination(), getOrigin());
			}
			
		});
	}
	
	@Override
	public MoverAction provideAction() {
		return MoverAction.MOVE();
	}

}
```

## Shuttle Body

Now, let's implement the `ShuttleBody` class. Think of it as the concrete shuttle that moves in a city.

Create a class that extends `MovingAgentBody`. Your IDE should add the unimplemented functions : 
```java
public class ShuttleBody extends MovingAgentBody {

	@Override
	public void handleMove() {

	}

	@Override
	public void handleEnter(ParkingArea parkingArea) {
		
	}

	@Override
	public void handleLeave(ParkingArea parkingArea) {
		
	}

	@Override
	public void handleWait() {
		
	}

}
```
Those functions describe how the `ShuttleBody` will handle[MoverAction]()s provided by the previously implemented `ShuttleBehavior`. For now, we only provide [MoverAction.MOVE()]() actions to our shuttle, so we only need to implement `handleMove`. For this example, shuttles "jump" from a node to an other and arc lengths are considered equals, so we just have to do : 
```java
@Override
public void handleMove() {
	plan.reachANode();
}
```
what means that, at each simulation tick, the shuttle will reach the next node of its current `Plan`.

## Shuttle Agent

Finally, let's create our `ShuttleAgent` that will be instantiated and added to our context. To do so, just extend the [MovingAgent]() class and define a constructor with our new classes : 
```java
public class ShuttleAgent extends MovingAgent {

	public ShuttleAgent(String id, ShuttleBody body, ShuttleBehavior behavior) {
		super(id, body, behavior);
	}
}
```
And that's all for the `ShuttleAgent` class!

## Build agents

Now, let's see how we can implement agents so that they will be added to our context.

To do so, we are going to edit the `TestScenario` class, created in [a previous section](Create-a-SmartGov-project#create-a-scenario).

To add agents to our context, let's implement the [buildAgents]() function.
```java
@Override
public Collection<Agent> buildAgents(SmartGovContext context) {
	// New body for the first shuttle
	ShuttleBody shuttleBody = new ShuttleBody();
		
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

Now, [run your application again](Create-a-SmartGov-project#instantiate-smartgov) and you should see something like : 
```
14:02:13.844 [main] INFO  smartgov.SmartGov - Loading config from ./testConfig.properties
14:02:13.847 [main] INFO  smartgov.SmartGov - Starting SmartGov
14:02:13.847 [main] INFO  smartgov.SmartGov - Loading World for TestScenario
14:02:13.848 [main] INFO  smartgov.SmartGov - 5 nodes added to SmartGovContext
14:02:13.856 [main] INFO  smartgov.SmartGov - 10 arcs added to SmartGovContext
14:02:13.857 [main] INFO  smartgov.SmartGov - Creating the simulation OrientedGraph
14:02:13.861 [main] INFO  smartgov.SmartGov - 2 agents added to SmartGovContext
14:02:13.861 [main] INFO  smartgov.SmartGov - Time to process simulation creation: 14 ms.
```
what shows that our two agents are now created by the scenarion.

You can now go to the [next section](Running-Simulations) to learn how to run simulations and monitor the shuttles behaviours.