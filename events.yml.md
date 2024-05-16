Each of the events can be configured seperately. By default only the chat logging is enabled.

The format in each event configuration supports MiniMessage and [MiniPlaceholders](https://github.com/MiniPlaceholders/MiniPlaceholders/wiki/User-Getting-Started).

There are common placeholders that work in every format:
- `audience_name`
- `audience_display_name`
- `audience_uuid`
- `timestamp`

Some event formats also support additional placeholders which are listed below.

## Chat

### enabled
Whether chat messages will be logged.

### format
Which format logged messages will use. Supports MiniMessage and MiniPlaceholders.
Keep in mind that not all webhooks support all features e.g. colors.

Placeholders: `<message>`, `<cancelled>`

### logCancelledMessages
Whether cancelled chat messages should be sent to the webhook.

## Command

## Death

## Join/Quit