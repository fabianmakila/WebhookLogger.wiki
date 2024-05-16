The main configuration of the plugin.

Any configuration changes can be reloaded on the fly using the `/webhooklogger reload` command. Permission for the reload command is `webhooklogger.reload`.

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