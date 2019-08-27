Now that we have a [newly created geographical graph](Geographical-Graph), let's see how we can make agent move into it in a realistic way.

<img src="geoGraph.png" width="200px"/>

To do so, we will use, **as is**, the previously implemented [ShuttleBehavior](Create-Agents#shuttlebehavior). Actually, because the description of such a behaviour does not depend on the nature of the nodes, it was important to make it natively usable with any kind of nodes.


Our `buildAgents` function will use the following provided classes : 
- `GeoAgent` : A `MovingAgent` with a `GeoAgentBody`
- `GeoAgentBody` : An agent body with a geographical position
- `BasicGeoMover` : A basic `GeoMover` implementation that make an agent moves realistically in the geographical environment at each ticks, according to its *speed* in m/s.

For more information, do not hesitate to check the corresponding Javadocs.

So, for now, let's build one agent, that make round-trips between nodes 1 and 3 thanks to the `ShuttleBehavior` : 
```java
	@Override
	public Collection<Agent<?>> buildAgents(SmartGovContext context) {
		BasicGeoMover mover = new BasicGeoMover();
		GeoAgentBody agentBody = new GeoAgentBody(mover);
		mover.setAgentBody(agentBody);
		
		agentBody.setSpeed(1);

		GeoAgent geoAgent = new GeoAgent(
				"1",
				agentBody,
				new TestMovingBehavior(
						agentBody,
						context.nodes.get("1"),
						context.nodes.get("3"),
						(GeoTestContext) context));
		agentBody.setPosition(((GeoNode) context.nodes.get("1")).getPosition());
		
		return Arrays.asList(geoAgent);
	}
```

A few notes : 
- This agents will constantly move at a speed of 1m/s
- Don't forget to associate the agent body to the mover with `mover.setAgentBody(agentBody);`
- Don't forget to set the initial position of the agent body with `agentBody.setPosition()`. Notice that at each tick, the agent body will go straight to next node of the plan, whatever its position is.


You can now [run a simulation](Running-simulations#run-a-simulation) to ensure everything is ok.

Also check the [next section]() to learn how to monitor the agents behaviour and ensure that they are moving correctly.