##  Stream Deck Replace Variables

The Firebot Stream Deck Plugin exposes a subset of replace variables from Firebot.
<br />
Replace variables can currently only be used in action titles, not in values.

As of version 0.2.1.0, the following variables are available:

### Data Variables
- [$counter](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#countercountername)
- [$customRoleUserCount](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#customroleusercountrolename)
- [$queueActive](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#queueactivequeuename)
- [$queueLength](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#queuelengthqueuename)
- [$timerActive](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#timeractivetimername)
- [$customVariable](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Custom-Variables)

## Format Variables

These variables are used to format data in specific ways.

- $formatSeconds[seconds, alwaysShowHours = $false]
  - Formats seconds to a human-readable string with the highest unit being hours, eg. HHH:MM:SS, HH:MM:SS, MM:SS
  - When alwaysShowHours is false and the time is less than 1 hour, only MM:SS will be shown (eg. 12:30). When true, the time is padded (eg. 00:12:30)

## Firebot Variables

These variables work identically between Firebot and the Stream Deck Plugin

- $customVariable[name, property.path?, defaultValue?]
- $$name
- $$name[property, path]
  - Custom Variables are explained further on the [Custom Variables page](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Custom-Variables)
<br />

- $math[expression]
  - Evaluate a math equation using [math.js](https://mathjs.org/docs/expressions/syntax.html)
<br />

- $true
  - Returns a literal true value; Useful in comparisons such as in $if[]
<br />

- $false
  - Returns a literal false value; Useful in comparisons such as in $if[]
<br />

- $null
  - Returns a literal null value; Useful in comparisons such as in $if[]
<br />

- $if[condition, when_true, when_false]
  - Returns the parameter based on the condition's result.
<br />

- $ALL[condition, condition, ...]
- $AND[condition, condition, ...]
  - Returns $true if all of the conditions return true.
<br />

- $ANY[condition, condition, ...]
- $OR[condition, condition, ...]
  - Returns $true if any of the conditions return $true
<br />

- $NALL[condition, condition, ...]
- $NAND[condition, condition, ...]
  - Returns $true if any of the conditions return $false.
<br />

- $NANY[condition, condition, ...]
- $NOR[condition, condition, ...]
  - Returns $true if all conditions return $false
<br />

- $NOT[condition]
  - Returns the opposite of the condition's result. eg. $true becomes $false