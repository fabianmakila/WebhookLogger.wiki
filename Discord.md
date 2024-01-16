## Discord
Start by clicking the "Edit Channel" icon on the right side of the text channel.

![edit-channel](https://github.com/fabianmakila/WebhookChatLogger/assets/44451855/33fe2ecf-e0ca-4ed8-86cc-9f213cf4f185)

Next navigate to the "Integrations" tab on the sidebar and click the "Create Webhook" button.

> [!TIP]
> It is recommended to create a new webhook for every single WebhookChatLogger instance to work around Discord's rate limits.

![integrations-create-webhook](https://github.com/fabianmakila/WebhookChatLogger/assets/44451855/edbab549-ead1-4edc-ac04-54bf75a58221)

Here you can configure the name and icon of the webhook as well as copy the Webhook URL.

![webhook-settings](https://github.com/fabianmakila/WebhookChatLogger/assets/44451855/5c3c4bce-213a-41d6-83c5-40c80ce844d0)

We will need the webhook ID and the token to configure WebhookChatLogger.
Those can be both found in the Webhook URL.

Press the "Copy Webhook URL" button.
This will copy the URL to the clipboard.
Paste the copied URL into something like notepad.

The Webhook URL will look something like this: `https://discord.com/api/webhooks/<id>/<token>`.
From here we can extract both the ID and the token and put those into the WebhookChatLogger's configuration.

Make sure to save the configuration after making changes. When you're done run the command `/webhookchatlogger reload`.
