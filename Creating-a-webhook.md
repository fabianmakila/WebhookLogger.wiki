Start by clicking the "Edit Channel" icon on the right side of the text channel.

![edit-channel](https://github.com/fabianmakila/WebhookChatLogger/assets/44451855/33fe2ecf-e0ca-4ed8-86cc-9f213cf4f185)

Next navigate to the "Integrations" tab on the sidebar and click the "Create Webhook" button.

> [!TIP]
> To circumvent Discord's rate limits, it's recommended to separate each of the webhooks into their own text channels. (1 webhook per text channel)

![integrations-create-webhook](https://github.com/fabianmakila/WebhookChatLogger/assets/44451855/edbab549-ead1-4edc-ac04-54bf75a58221)

Here you can configure the name and icon of the webhook as well as copy the Webhook URL.

![webhook-settings](https://github.com/fabianmakila/WebhookChatLogger/assets/44451855/5c3c4bce-213a-41d6-83c5-40c80ce844d0)

When you're done, press the "Copy Webhook URL" button. This will copy the URL to the clipboard.

Navigate to the WebhookLogger's main configuration (`config.yml`) and paste the copied URL into the `webhooks` section like so:

```yml
# You should only configure 1 webhook per Discord channel to avoid rate limits.
# Available events: CHAT, COMMAND, DEATH and JOINQUIT
webhooks:
- url: 'https://discord.com/api/webhooks/<id>/<token>'
  events:
  - CHAT
```

Make sure to save the configuration after making changes. When you're done run the command `/webhooklogger reload`.
