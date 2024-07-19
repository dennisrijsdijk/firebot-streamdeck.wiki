The Firebot Stream Deck Plugin provides a number of actions to make interacting with Firebot easier and more productive.
<br />
Each action is able to use [Replace Variables](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Replace-Variables) in the title.

### Run Command

The Run Command action executes a Firebot System Command or Firebot Custom Command when it is pressed. 
<br />
Arguments can be provided to the command like in a chat message.

![Run Command example with arguments](https://github.com/dennisrijsdijk/firebot-streamdeck/assets/70665154/09c5ecff-3140-4ad2-904a-9904852d14f2)

### Run Preset Effect List

The Run Preset Effect List action executes a Firebot Preset Effect List when pressed, and allows including preset list arguments.

![Run Preset Effect List example with arguments](https://github.com/dennisrijsdijk/firebot-streamdeck/assets/70665154/445f5f84-6bb1-40ce-8a67-0787095dbf06)

### Update Counter

The Update Counter action updates or overwrites a counter with the specified value.
<br />
This action allows [$counter](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#countercountername) to be used without specifying a counter name. 

Title: 
```
WHEEL
#$math[floor($counter / 1e4) + 1] $math[floor($counter % 1e4 / 500)]/20
ADD POINT
```

![Update Counter example with complex title](https://github.com/dennisrijsdijk/firebot-streamdeck/assets/70665154/e9028365-1cdf-467e-ab14-df3113c494d3)

### Update Queue

The Update Queue action enables, disables or toggles the queue, or removes all items from the queue.
<br />
This action allows [$queueLength](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#queuelengthqueuename) and [$queueActive](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#queueactivequeuename) to be used without specifying a queue name.
<br />
This action provides two states. The first state is active when the queue is active (not paused). The second state is only active when the queue is paused.

Title:
```
Alerts
Queue: $queueLength
$if[$queueActive, Active, Paused]
```

![Update Queue example with active state](https://github.com/dennisrijsdijk/firebot-streamdeck/assets/70665154/1fb28a5d-610d-4208-a9a3-c2666ae696e1)
![Update Queue example with paused state](https://github.com/dennisrijsdijk/firebot-streamdeck/assets/70665154/2f9b2e4a-5ce8-4059-a134-def1ddd752f5)

### Update Timer

The Update Timer action enables, disables or toggles the timer, or resets the timer's interval.
<br />
This action allows [$timerActive](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#timeractivetimername) to be used without specifying a timer name.
<br />
This action provides two states. The first state is active when the timer is active (not paused). The second state is only active when the timer is paused.

Title:
```
Minute
Ticker
$if[$timerActive, Active, Paused]
```

![Update Timer with active state](https://github.com/dennisrijsdijk/firebot-streamdeck/assets/70665154/b7b2246f-bdcb-4fae-bab3-deedc0ee6b4d)
![Update Timer with paused state](https://github.com/dennisrijsdijk/firebot-streamdeck/assets/70665154/19483b5f-19be-4db1-a165-1ee075efb71a)

### Clear Custom Role

The Clear Custom Role action clears all viewers out of a Firebot Custom Role
This action allows [$customRoleUserCount](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#customroleusercountrolename) to be used without specifying a role name.

![Clear Custom Role example with customRoleUserCount variable](https://github.com/dennisrijsdijk/firebot-streamdeck/assets/70665154/e03e33b7-bce9-422a-80c5-3ddb92f188a6)

### Set Custom Variable

The Set Custom Variable action allows setting a custom variable, or setting a custom variable's value at a specific property path.

For more information regarding Property Paths, consult the [Custom Variables](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Custom-Variables) page.

![Set Custom Variable example](https://github.com/dennisrijsdijk/firebot-streamdeck/assets/70665154/64bc2b96-032c-4ff5-9ab6-6ef6a7b7462d)

### Display Variables

The Display Variables action displays the variable title without triggering an action when pressed.

![Display Variables example using wheel goal and math](https://github.com/dennisrijsdijk/firebot-streamdeck/assets/70665154/2396f063-4698-4b73-afec-a23de78c09b8)
