The main configuration of the plugin.

Any configuration changes can be reloaded on the fly using the `/webhooklogger reload` command. Permission for the reload command is `webhooklogger.command.reload`.

## Webhooks
This is where you define the webhook URL's and which events go to which webhook.

The default configuration section will look like this:
```yml
# You should only configure 1 webhook per Discord channel to avoid rate limits.
# Available events: CHAT, COMMAND, DEATH and JOINQUIT
webhooks:
- url: ''
  events:
  - CHAT
```

Instructions on how to acquire the webhook URL can be found [here](./setting-up-a-webhook).

### Multiple webhooks
Defining multiple webhooks is just a simple matter of copy pasting the existing webhook like this:
```yml
# You should only configure 1 webhook per Discord channel to avoid rate limits.
# Available events: CHAT, COMMAND, DEATH and JOINQUIT
webhooks:
- url: 'https://discord.com/api/webhooks/<id>/<token>'
  events:
  - CHAT
  - COMMAND
- url: 'https://discord.com/api/webhooks/<id>/<token>'
  events:
  - DEATH
```

> [!IMPORTANT]
> YAML uses spaces for intendation and will break if formatted incorrectly.
> You can use a tool such as [YAMLlint](https://www.yamllint.com/) to check if your configuration is valid.

In the example above we've defined 2 webhooks. First one logging `CHAT` and `COMMAND` events and the second one just the `DEATH` event.


## Message send rate
To circumvent Discord's rate limits WebhookLogger buffers incoming events and sends them as a one message every x seconds.
The `sendRate` configuration option controls the interval in which the plugin sends the buffered messages.

```yml
# How often to send messages (in seconds).
# Should be a value between 1 and 10.
# The default value is 5.
sendRate: 5
```

## Text replacements
```yml
# You can use this to filter or replace text.
# Supports regex.
textReplacements:
  '#': (hashtag)
  '@': (at)
```

## Placeholders
```yml
placeholders:
  # Format for the <timestamp> placeholder.
  timestampFormat: HH:mm:ss
  # The timezone used in <timestamp> placeholder.
  # Set to 'default' to use the server timezone.
  timestampTimezone: default
  # The text used in <cancelled> placeholder.
  cancelled: '[Cancelled] '
```