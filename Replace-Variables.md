##  Stream Deck Replace Variables

The Firebot Stream Deck Plugin exposes a subset of replace variables from Firebot.
Variables always retrieve data from the instance configured on the Action (button)

As of version 0.2.1.0, the following variables are available:

### $true
Returns a boolean `true` value. Used as return type and in comparisons.

### $false
Returns a boolean `false` value. Used as return type and in comparisons.

### $null
Returns a literal `null` value. Used as a return type, in comparisons and as a parameter to other variables. Does not render text.

### $counter
When used on an "Update Counter" action, this returns the attached counter's value as a number. Otherwise, it returns $null

### $counter[name]
Returns the value of the specified counter as a number, or $null if the counter doesn't exist.

### $customRoleUserCount
When used on a "Clear Custom Role" action, this returns the attached role's viewer count as a number. Otherwise, it returns $null

### $customRoleUserCount[name]
Returns the amount of users in the specified role as a number, or $null if the custom role doesn't exist.

### $customVariable[name]
Returns the value of the specified custom variable, or $null if it doesn't exist

### $customVariable[name, property.path]
Returns the value at the specified path, or $null if the variable doesn't exist or doesn't have data at the path.
Example: Custom Variable `test` has the following value:
```json
{
    "property": {
        "path": 1234
    }
}
```

in this case, `$customVariable[test, property.path]` returns `1234`

### $customVariable[name, $null, defaultValue]
Returns the value of the specified custom variable, or `defaultValue` if the variable doesn't exist.

### $customVariable[name, property.path, defaultValue]
Returns the value at the specified path, or `defaultValue` if the variable doesn't exist or doesn't have data at the path.

### $queueActive
When used in an "Update Queue" effect, it returns $true if the attached queue is active, $false when paused.

### $queueActive[name]
Returns $true when the specified queue is active, $false when it's paused, and $null when it doesn't exist.

### $queueLength
When used in an "Update Queue" effect, it returns the amount of items in the queue.

### $queueLength[name]
Returns the amount of items in the specified queue, or $null if the queue doesn't exist.

### $timerActive
When used in an "Update Timer" effect, it returns $true if the attached timer is active, $false when paused.

### $timerActive[name]
Returns $true when the specified timer is active, $false when it's paused, and $null when it doesn't exist.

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