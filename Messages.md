The `messages` section of any action can be used to send messages in chat or as a title. Note that those messages will only be seen by players in the `affected_players` list in the configuration.

## Example Configuration
```yaml
actions:
  example_reward:
    ...
    messages:
      - "[message]§l§6{user} §r§9donated {amount_formatted}!"
      - "[title]§cNew Donation!"
      - "[subtitle]§a{user} §9donated {amount_formatted}!"
```
This example configuration will send a message in chat informing about the donation and show a title for affected players saying "New Donation!" and showing the donated amount.

## Message Types
Message types are determined by the name in square brackets at the start of the line. If those are left out, the plugin will use the default (currently `message`). The following message types are currently supported:
- **Chat messages** (`message`): Sends the specified message in chat
- **Title messages** (`title`): Shows a title with the specified message, usually used together with `subtitle`
- **Subtitle messages** (`subtitle`): Sets the subtitle of the current title to the given text

## Placeholders, Colors and Formatting
Any placeholder supported by the event type of the current action can be used in a message, be aware that misspelling them will show the placeholder instead of the actual value.

For colors and formatting, the default minecraft color/formatting codes can be used. You might be farmiliar with them in the &-Format (for example `&c` for **red**), which basically works the same way in this plugin, you'll just have to use a `§` instead of an `&`!
If you don't know how to use those, take a look at the [Minecraft Wiki page](https://minecraft.wiki/w/Formatting_codes#Color_codes)!