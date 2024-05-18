Each of the events can be configured seperately. By default only the chat logging is enabled.

The format in each event configuration supports [MiniMessage](https://docs.advntr.dev/minimessage/format.html) and [MiniPlaceholders](https://github.com/MiniPlaceholders/MiniPlaceholders/wiki/User-Getting-Started).

There are common placeholders that work in every format:
- `audience_name`
- `audience_display_name`
- `audience_uuid`
- `timestamp`

Some event formats also support additional placeholders which are listed below.

## Chat

### enabled
**Description:** Whether chat messages will be logged.  
**Default:** `true`

### format
**Description:** The webhook format for chat messages.  
**Default:** `<cancelled>[<timestamp>] <audience_name>: <message>`  
**Placeholders:** `<message>`, `<cancelled>`

### logCancelled
**Description:** Whether cancelled chat messages will be logged.  
**Default:** `true`

## Command

### enabled
**Description:** Whether commands will be logged.  
**Default:** `false`

### format
**Description:** The webhook format for executed commands.  
**Default:** `<cancelled>[<timestamp>] <audience_display_name>: <command>`  
**Placeholders:** `<command>`, `<cancelled>`

### logCancelled
**Description:** Whether cancelled commands will be logged.  
**Default:** `true`

### logConsole
**Description:** Whether console commands will be logged.  
**Default:** `false`

### logOther
**Description:** Whether other entities commands will be logged.  
**Default:** `false`

## Death

### enabled
**Description:** Whether player deaths will be logged.  
**Default:** `false`

### format
**Description:** The webhook format for when a player dies.  
**Default:** `<cancelled>[<timestamp>] <message> (<location>)`  
**Placeholders:** `<message>`, `<location>` `<cancelled>`

### logCancelled
**Description:** Whether cancelled death events will be logged.  
**Default:** `false`

## Join/Quit

### enabled
**Description:** Whether player joins and quits will be logged.  
**Default:** `false`

### format
**Description:** The webhook format for when a player joins or quits.  
**Default:** `[<timestamp>] <message>`  
**Placeholders:** `<message>`, `<address>`