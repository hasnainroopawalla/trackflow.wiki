# `trackflow.FlowStore`

`FlowStore` is a centralized factory that stores all active Flows and provides the methods required to create/read them.

The `FlowStore` is a Singleton and all `Flows` persist across the app. This allows all `Flows` to be accessed from anywhere in the app (components, services, etc.).

## `trackflow.FlowStore.newFlow`
```
FlowStore.newFlow(flowName: string, timeoutInMs: number) -> Flow
```

- `flowName`: The name of the Flow
- `timeoutInMs` - The timeout in milliseconds after which the Flow automatically times out

Creates and starts a new Flow followed by adding it to the FlowStore.

## `trackflow.FlowStore.findFlowByName`
```
FlowStore.newFlow(flowName: string) => Flow | undefined
```

- `flowName`: The name of the Flow

Finds a currently active Flow by its name and returns the most recent Flow if there are multiple active Flows with the same name. Returns `undefined` if no Flow is found.

## `trackflow.FlowStore.findFlowById`
```
FlowStore.newFlow(flowId: string) => Flow | undefined
```

- `flowId`: The ID of the Flow

Finds a currently active Flow by its ID. Returns `undefined` if no Flow is found.


# `trackflow.Flow`
A `Flow` tracks a scenario in an app using markers. Each `Flow` contains its own data including timestamps, steps, status, etc. which can eventually be wired with a telemetry provider.

## `trackflow.Flow.info`
```
Flow.info() => IFlowInfo
```

Returns an `IFlowInfo` object containing all information about the Flow. This method should ideally be called **only** for completed Flows. 

```typescript
type IFlowInfo = {
  id: string;
  name: string;
  stepCount: number;
  steps: IFlowStep[];
  data: IFlowData;
  startedAt: number;
  finishedAt?: number;
  delta?: number;
  status?: FlowStatus;
};
```

## `trackflow.Flow.addFlowData`
```
Flow.addFlowData(flowData: IFlowData) => void;
```

- `flowData`: An key-value pair object

Adds data to the Flow.

## `trackflow.Flow.mark`
```
Flow.mark(step: string, data?: IFlowData, status?: FlowStatus) => void;
```

- `step`: The name of the marker
- `data` - [optional] Data to append to the step
- `status` - [optional] Override the default `success` status of the step

Creates a marker/step on the Flow with the current timestamp and other computed fields. Requires the Flow to be active.

## `trackflow.Flow.stop`
```
Flow.stop(data?: IFlowData) => void;
```

- `data` - [optional] Data to append to the `stop` step

Stops the Flow with the `success` status. Requires the Flow to be active.

## `trackflow.Flow.fail`
```
Flow.fail(data?: IFlowData) => void;
```

- `data` - [optional] Data to append to the `fail` step

Stops the Flow with the `failure` status. Requires the Flow to be active.

## `trackflow.Flow.pause`
```
Flow.pause(data?: IFlowData) => void;
```

- `data` - [optional] Data to append to the `pause` step

Pauses the Flow for indefinite amount of time until resumed. The Flow is paused only if its active and not already in a paused state. The ongoing timer is paused after this method is called.

> The `pause` step marker is created when the Flow is resumed.

## `trackflow.Flow.resume`
```
Flow.resume() => void;
```

Resumes the Flow and continues the paused timer. The `pause` step marker is created here.
