## The `WorkFlow` API

A work flow is represented by the `WorkFlow` interface:

```java
public interface WorkFlow extends Work {

}
```

A workflow is also a work. This design choice is what makes workflows composable.

## Built-in flows

Easy Flows comes with 4 implementations of the `Workflow` interface:

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/j-easy/easy-flows/images/easy-flows.png" width="70%">
</p>

#### Conditional flow

#### Sequential flow

#### Parallel flow

#### Repeat flow

Those are the only basic flows you need to know to start creating workflows with Easy Flows.
You don't need to learn a complex notation or concepts, just a few natural APIs that are easy to think about.

## Creating custom flows

You can create your own flows by implementing the `WorkFlow` interface.
The `WorkFlowEngine` works against interfaces, so your implementation should be interoperable with with built-in flows without any issue.