# Build a simple graph

Nodes are the first important structure of any SmartGov simulation. They are
used to represent OSM nodes, buildings, parking spots are any other punctual
object with which agents can interact with. They can even be used to represent
more abstract concepts.

Nodes can then be connected between them using Arcs. An Arc represents a
structure that an agent can use to *travel* between nodes.

Even if you are more likely to use some geolocalised nodes in your simulation,
it's important to understand the behaviour of the simulator with basic nodes.
Moreover, Nodes and GeoNodes instantiation are very similar. Also, basic Nodes
and Arcs are the structures that allow SmartGov extensibility to complex
problems.

This example will describe how you can instanciate the following graph, programmatically or using some JSON inputs.

<img src="simpleGraph.png" alt="Simple Graph Example" width="250"/>

> This example assumes that you have successfully created a basic SmartGov project. Else, see [this section](Create-a-SmartGov-project).

## Table Of Content
1. [Programmatically](#programmatically)
   - [The Node class](#the-node-class)
   - [Nodes Instantiation](#nodes-instantiation)
   - [The Arc class](#the-arc-class)
   - [Arcs Instantiation](#arcs-instantiation)
   - [Complete workflow](#complete-workflow)

2. [From JSON input](#from-json-input)

## Programmatically

### The Node class
Basically, a Node contains 3 information : 
- an ID
- a list of incoming Arcs
- a list of outgoing Arcs

For the detailed API, check the complete [Node
reference](https://smartgov-liris.github.io/SmartGovSimulator/org/liris/smartgov/simulator/core/environment/graph/Node.html).

### Nodes Instantiation
To create Nodes, add the following lines to the constructor of the [TestScenario](Create-a-SmartGov-project#create-a-scenario) : 
```java
private List<Node> testNodes;
	
public TestScenario() {
	testNodes = new ArrayList<>();
	for(int i = 0; i < 5; i++) {
		testNodes.add(new Node(String.valueOf(i + 1)));
	}
}
```
And, now that we have nodes, we can provide them to the `SmartGovContext` overriding the `buildNodes` function of the `Scenario` : 
```java
@Override
public Collection<Node> buildNodes() {
	return testNodes;
}
```

### The Arc class
Arcs are oriented links between Nodes. Non-oriented arcs (or bi-directionnal arcs) are represented with two Arcs between two nodes.

An Arc has 4 properties : 
- an ID
- a source Node
- a target Node
- a length, used to compute shortest paths for example. Notice that this length does not necessarily correspond to distances.

For the detailed API, check the complete [Arc reference].

### Arcs Instantiation
Let's create Arcs that correspond to the example graph pictured in [the introduction](#build-a-simple-graph), with equal lengths.

To do so, complete your `TestScenario` with the following lines : 
```java
private List<Arc> testArcs;
	
public TestScenario() {

	...

	// Creating Arcs
	testArcs = new ArrayList<>();
	Arc arc1 = new Arc("1", testNodes.get(0), testNodes.get(1), 1);
	Arc arc2 = new Arc("2", testNodes.get(1), testNodes.get(4), 1);
	Arc arc3 = new Arc("3", testNodes.get(1), testNodes.get(2), 1);
	Arc arc4 = new Arc("4", testNodes.get(4), testNodes.get(2), 1);
	Arc arc5 = new Arc("5", testNodes.get(2), testNodes.get(3), 1);
	Arc arc6 = new Arc("6", testNodes.get(3), testNodes.get(0), 1);
	Arc arc7 = new Arc("7", testNodes.get(0), testNodes.get(2), 1);
	Arc arc8 = new Arc("8", testNodes.get(2), testNodes.get(0), 1);
	Arc arc9 = new Arc("9", testNodes.get(1), testNodes.get(2), 1);
	Arc arc10 = new Arc("10", testNodes.get(2), testNodes.get(1), 1);
		
	testArcs.addAll(Arrays.asList(arc1, arc2, arc3, arc4, arc5, arc6, arc7, arc8, arc9, arc10));
		
}
```

And override the `buildArcs` function as follow : 
```java 
@Override
public Collection<Arc> buildArcs() {
	return testArcs;
}
```

### Complete Workflow
Now, run your app, and you should obtain the following output : 
```
14:56:08.449 [main] INFO  smartgov.SmartGov - Loading config from ./testConfig.properties
14:56:08.451 [main] INFO  smartgov.SmartGov - Starting SmartGov
14:56:08.452 [main] INFO  smartgov.SmartGov - Loading World for TestScenario
14:56:08.452 [main] INFO  smartgov.SmartGov - 5 nodes added to SmartGovContext
14:56:08.452 [main] INFO  smartgov.SmartGov - 10 arcs added to SmartGovContext
14:56:08.452 [main] INFO  smartgov.SmartGov - 0 agents added to SmartGovContext
14:56:08.452 [main] INFO  smartgov.SmartGov - Time to process simulation creation: 1 ms.
```

#### Explanations
From there, a few explanations about what we just did seem necessary.
1. Nodes and Arcs are all built in the `TestScenario` **constructor**, and stored as instance attributes. So, by definition, Nodes and Arcs will be constructed when the `loadScenario` function is called.
2. Then, after some other initialization steps, SmartGov will call the `buildNodes` and `buildArcs` functions to get the previously created objects, and add them to the current context, ready to be handled by the simulation.

One may think that Nodes and Arcs should be created directly in the `buildNodes` and `buildArcs` functions. However, this is not a good approach because of the dependencies between nodes and arcs.

Moreover, keeping a reference to nodes and arcs lists in the `Scenario` can be useful to avoid useless castings, because they can explicitly contain some Nodes and Arcs child classes whereas the `SmartGovContext` only uses `Nodes` and `Arcs`.

If everything is fine until there, you can now go to the [next section](Create-Agents) to learn how to create agents and implement a basic behaviour.

## From JSON Input

Work in progress.
