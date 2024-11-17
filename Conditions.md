Conditions can be used to limit the execution of an action to specific cases, for example, only executing an action if the donated amount is higher than 50$.

## Example Configuration
```yaml
actions:
  example_reward:
    ...
    conditions:
      - "{amount}>50"
      - "{amount}<100"
      - "{currency}=USD"
```
The configuration above will make sure that the action `example_reward` only triggers when the donated amount is between 50 and 100 USD.
You can add as many conditions as you want, for the action to execute, all of the conditions have to be **true**.

## Format
A condition consists of 2 **elements** and one **operator**. For the first condition in the example above, the `{amount}` placeholder is the first element, the `>` is the operator and the `50` is the second element. Both elements can either be text, numbers or a placeholder. Be aware that misspelling placeholders will just convert them to text and only placeholders from the event type specified in the current action can be used. Also make sure not to include unneccessary spaces as those might cause problems as well.
```yaml
conditions:
  - "(element 1)(operator)(element 2)"
```

## Inverting
Any condition can be inverted by adding a `!` in front of the rest.
```yaml
conditions:
  - "!(element 1)(operator)(element 2)"
  - "!{message}.>i hate cats" # Example
```
The example condition above will only execute the action if the donation message does not contain the text "i hate cats".

## Operators
Currently, the plugin supports **7** different operators for comparing elements. Operators can require the element(s) to be of a specific type, so either numeric or just text (placeholders count as the value they get replaced with here). The following operators are currently supported:
- `=` (Equality operator): Checks whether two elements equal eachother, independent of the element type (number, text)
- `>` (Larger than operator): Checks if element 1 is larger than element 2, requires both of them to be a number
- `>=` (Larger-equals operator): Checks if element 1 is larger than element 2 or equal to element 2, requires both of them to be a number
- `<` (Smaller than operator): Checks if element 1 is smaller than element 2, requires both of them to be a number
- `<=` (Smaller-equals operator): Checks if element 1 is smaller than element 2 or equal to element 2, requires both of them to be a number
- `.>` (Contains operator): Checks if element 2 contains element 1, requires both of them to be text
- `<.` (Opposite contains operator): Checks if element 1 contains element 2, requires both of them to be text

## The Donation Condition
Every action can optionally contain a **Donation Condition**, which can be used to limit the execution based on the donated amount in different currencies.
```yaml
donation_condition:
  - "USD>10.2"
  - "EUR>10"
```
The donation condition above will only execute the action if someone donates either above 10€ or above 10$. Note that only the one condition in the `donation_condition` list that uses the currency of the actual donation will actually be checked. Donation conditions also support any operator, be aware that placeholders are not currently supported.