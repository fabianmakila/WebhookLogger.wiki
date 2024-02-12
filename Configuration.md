The configuration file is located at `/plugins/WebhookChatLogger/config.yml`.

Any configuration changes can be reloaded on the fly using the `/webhookchatlogger reload` command. Permission for the reload command is `webhookchatlogger.reload`.

# General options

### messageFormat
Which format logged messages will use. Supports MiniMessage and MiniPlaceholders.
Keep in mind that not all webhooks support all features e.g. colors.

Available placeholders: `<author_name>`, `<author_display_name>`, `<message>`, `<timestamp>`, `<cancelled>`

### logCancelledMessages
Whether cancelled chat messages should be sent to the webhook.

## Placeholders
### timestampFormat
Format for the `<timestamp>` placeholder.

### timeZone
The timezone used in `<timestamp>` placeholder.  
Set to 'default' to use the server timezone.

### cancelled
The text used in `<cancelled>` placeholder.

# Client options
## Discord
### id
Discord webhook's ID.

### token
Discord webhook's secret token.

### sendRate
How often to send messages (in seconds).
Should be a value between 1 and 10.
The default value is 5.

### textReplacements