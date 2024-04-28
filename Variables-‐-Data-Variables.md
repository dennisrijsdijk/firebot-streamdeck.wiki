Firebot Stream Deck has a few variables to retrieve information from Firebot.

These variables can be used in any action. When no name is specified and the variable is used in the correct action, it'll use the action's settings.

eg. `$counter` will return the value of the counter selected in the `Update Counter` effect.

When a name is specified, the variable will search with the name and use the first result. If there is no result, `$null` is returned.

## Variables

### $counter[counterName?]
Action: Update Counter

Returns the value for the specified or attached counter or `$null` if the counter doesn't exist.

### $customRoleUserCount[roleName?]
Action: Clear Custom Role

Returns the amount of viewers in the specified or attached role or `$null` if it doesn't exist.

### $queueActive[queueName?]
Action: Update Queue

Returns `$true` when the specified or attached queue is active, `$false` when it's paused or `$null` if it doesn't exist.
Action: Update Queue

### $queueLength[queueName?]
Action: Update Queue

Returns the amount of items in the specified or attached queue or `$null` if it doesn't exist.

### $timerActive[timerName?]
Action: Update Timer

Returns `$true` when the specified or attached timer is active, `$false` when it's paused or `$null` if it doesn't exist.

References:
- [$true](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Replace-Variables#true)
- [$false](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Replace-Variables#false)
- [$null](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Replace-Variables#null)