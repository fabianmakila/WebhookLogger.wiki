## Setup
Start by clicking the "Edit Channel" icon on the right side of the text channel.

![edit-channel](https://github.com/fabianmakila/WebhookChatLogger/assets/44451855/33fe2ecf-e0ca-4ed8-86cc-9f213cf4f185)

Next navigate to the "Integrations" tab on the sidebar and click the "Create Webhook" button.

> [!TIP]
> It is recommended to create a new webhook for every single WebhookLogger instance to work around Discord's rate limits.

![integrations-create-webhook](https://github.com/fabianmakila/WebhookChatLogger/assets/44451855/edbab549-ead1-4edc-ac04-54bf75a58221)

Here you can configure the name and icon of the webhook as well as copy the Webhook URL.

![webhook-settings](https://github.com/fabianmakila/WebhookChatLogger/assets/44451855/5c3c4bce-213a-41d6-83c5-40c80ce844d0)

When you're done, press the "Copy Webhook URL" button. This will copy the URL to the clipboard.

Navigate to the WebhookLogger's main configuration (`config.yml`) and paste the copied URL into the Discord section like so:

![Discord configuration section](https://github.com/fabianmakila/WebhookLogger/assets/44451855/a8d53f4b-b7c2-47f0-aa6a-889c0dac4a04)

Make sure to save the configuration after making changes. When you're done run the command `/webhooklogger reload`.
