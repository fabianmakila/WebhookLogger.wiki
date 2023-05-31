The configuration file is located at `/plugins/WebhookChatLogger/config.yml`.

Any configuration changes can be reloaded on the fly using the `/webhookchatlogger reload` command. Permission for the reload command is `webhookchatlogger.reload`.

# General options

### url
The webhook URL.

### client
The format in which the webhook messages will be sent.

List of supported formats:
- `DISCORD`

### logCancelledMessages
Whether cancelled chat messages should be sent to the webhook.

# Client options
## Discord
### messageStyle
The style in which the messages are sent.

- `MESSAGE` - The default and most compact of the three. Drawback with this method is that players can ping Discord users.
- `EMBED_COMPACT` - While still being fairly compact, prevents players pinging Discord users. However keep in mind that embeds can be hidden quite easily which sometimes results in accidental message "deletions".
- `EMBED_PRETTY` - Display's player head in addition to the message. Very space inefficient but visually the best.



### messageFormat
The format used for `EMBED_COMPACT` and `MESSAGE` styles.

**Placeholders:** `%1$s` - Player name, `%2$s` - Message  
**Default value:** `**%1$s > ** %2$s`