## The `WorkFlowEngine` API

The `WorkFlowEngine` interface represents a workflow engine :

```java
public interface WorkFlowEngine {

    WorkReport run(WorkFlow workFlow);

}
```

Easy Flows provides an implementation of this interface that you can get using the `WorkFlowEngineBuilder` :

```java
WorkFlowEngine workFlowEngine = aNewWorkFlowEngine().build();
```

You can then execute a `WorkFlow` by invoking the `run` method :

```java
WorkFlow workFlow = ... // create work flow
WorkReport workReport = workFlowEngine.run(workflow);
```

At the end of execution, a `WorkReport` is returned.
