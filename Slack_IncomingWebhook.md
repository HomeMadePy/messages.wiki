The **slack** module provides an easy and intuitive interface to construct and send slack messages via the [**Incoming Webhooks** API](https://api.slack.com/incoming-webhooks).

## SlackWebhook API
SlackWebhook(**from_**=None, **auth**=None, **body**='', **attachments**=None, 
             **params**=None, **profile**=None, **save**=False, **verbose**=False)

* **from_**: (str) [optional] The name/username/nickname the message will originate from, i.e. 'The Boss'
* **auth**: (str) webhook url for installed slack app.  See [API](https://api.slack.com/incoming-webhooks) documentation.  **Required** if not pulling auth from config file.  **Not required** if using saved auth in config file.
* **body**: (str) [optional] The body text of the message to send.  Use body text from a **file** by setting body=file.read().
* **attachments**: (str or list) [optional] a url, or list of urls who's content you wish to attach in the message, such as a url for a picture.
* **params**: (dict) [optional] additional attributes to add to each attachment, i.e. author_name, title, text, etc., see [API](https://api.slack.com/incoming-webhooks) for information on which attributes are possible.
* **profile**: (str) [optional] profile name to configure or use, see [Configuration](https://github.com/trp07/messages/wiki/Configuration)
* **save**: (bool) [optional] save profile by name for later use, see [Configuration](https://github.com/trp07/messages/wiki/Configuration)
    * params saved: **from_**, **url**
* **verbose**: (bool) [optional] print verbose output.

## Usage
After instantiating a SlackWebhook object, using the API above, the following two methods can be used to send the message:
* **send()**: sends the message **synchronously**.
* **send_async()**: sends the message **asynchronously**.

## Example
### Example _**before**_ Configuring/Saving a profile, see [Configure](https://github.com/trp07/messages/wiki/Configuration)

### Script/REPL
```python
>>> from messages import SlackWebhook
>>> s = SlackWebhook(from_='The Boss!',
                auth='https://hooks.slack.com/services/Q7HWV7/EXAMPLE/JKLJDF89', 
                body='TestMessage', 
                attachments='https://imgs.xkcd.com/comics/python.png', 
                profile=myProfileName,
                save=True)
>>> s.send()          # send synchronously
>>> s.send_async()    # send asynchronously
Message sent...
```

### Example _**after**_ Configuring/Saving a profile, see [Configure](https://github.com/trp07/messages/wiki/Configuration)

### Script/REPL
```python
>>> from messages import SlackWebhook
>>> s = SlackWebhook(from_='The Boss!',
                body='TestMessage', 
                attachments='https://imgs.xkcd.com/comics/python.png', 
                profile=myProfileName)
>>> s.send()          # send synchronously
>>> s.send_async()    # send asynchronously
Message sent...
```

### CLI
```shell
$ messages slackwebhook \
-m 'Hello,\n\tTry this new package called MESSAGES!' \
-a 'https://url1.com/picture.gif' \
-a 'https://url2.com/file.pdf' \
-P myProfileName
Message sent...
```

## SlackWebhook Service
In order to use this service, you must be a member of a Slack Team and have the ability to install an app in the team.  See the Slack [API](https://api.slack.com/incoming-webhooks).
