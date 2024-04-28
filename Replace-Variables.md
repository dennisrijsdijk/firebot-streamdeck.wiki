##  Stream Deck Replace Variables

The Firebot Stream Deck Plugin exposes a subset of replace variables from Firebot.
Variables always retrieve data from the instance configured on the Action (button)

As of version 0.2.1.0, the following variables are available:

### Data Variables
- [$counter](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#countercountername)
- [$customRoleUserCount](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#customroleusercountrolename)
- [$queueActive](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#queueactivequeuename)
- [$queueLength](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#queuelengthqueuename)
- [$timerActive](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Data-Variables#timeractivetimername)
- [$customVariable](https://github.com/dennisrijsdijk/firebot-streamdeck/wiki/Variables-%E2%80%90-Custom-Variables)

### $true
Returns a boolean `true` value. Used as return type and in comparisons.

### $false
Returns a boolean `false` value. Used as return type and in comparisons.

### $null
Returns a literal `null` value. Used as a return type, in comparisons and as a parameter to other variables. Does not render text.

### $math[expression]
Evaluates the expression using [mathjs expression syntax](https://mathjs.org/docs/expressions/syntax.html)

# Expressionish Variables
- $ALL
- $AND
- $ANY
- $if
- $NALL
- $NAND
- $NANY
- $NOR
- $NOT
- $OR

The usages for these variables are identical to those in Firebot.