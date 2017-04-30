[Sensu provides a handler that posts data to Slack](https://github.com/sensu-plugins/sensu-plugins-slack).

## Intercepting alerts

The Slack handler accepts a `webhook_url` parameter. It should be a simple matter of redirecting the incoming message to our system.

## Message formatting

[The handler ships with a default formatting behavior](https://github.com/sensu-plugins/sensu-plugins-slack/blob/master/bin/handler-slack.rb#L93-L124). We can either support the default template, or require that the user specify a template that makes our lives easier.