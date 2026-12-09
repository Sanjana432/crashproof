# Engineering walkthrough

## Reproduce the comparison

Use the [README setup](README.md) to start the bundled demo and run the checks.

Run the durable workflow sample twice, using the same injected interruption and then allowing recovery. Inspect activity history and the durable side-effect state.

## Verify the result

Recovering a task can reattempt an activity. The order-side effect should remain idempotent across the retry and maintain consistent workflow status.

## Explain the tradeoff

The durability boundary crosses workflow history and the side-effect store. Activity retries alone cannot provide exactly-once external effects. External systems need an idempotency contract.
