The **whatsapp** module provides an easy and intuitive interface to construct and send WhatsApp messages.  Currently this feature is only implemented via the [Twilio-WhatsApp API](https://www.twilio.com/docs/sms/whatsapp), **thus you need a Twilio number and account to use**.

## WhatsApp API
WhatsApp(**from_**=None, **to**=None, **auth**=None,
      **body**='', **attachments**=None, **profile**=None, **save**=False, **verbose**=False)

* **from_**: (str) The phone number the message will originate from, i.e. '+16195553232'.  **Required** if not pulling phone number from config file.  **Not required** if using saved phone number in config file.
* **to**: (str) [required] The destination phone number.
* **body**: (str) [optional] The body text of the message to send.  Use body text from a **file** by setting body=file.read().
* **auth**: (list or tuple) Twilio api credentials: (acct_sid, auth_token).  **Required** if not pulling auth from config file.  **Not required** if using saved auth in config file.
* **attachments**: (str) [optional] a url, who's content you wish to attach in the message, such as a url for a picture.
* **profile**: (str) [optional] profile name to configure or use, see [Configuration](https://github.com/trp07/messages/wiki/Configuration)
* **save**: (bool) [optional] save profile by name for later use, see [Configuration](https://github.com/trp07/messages/wiki/Configuration)
    * params saved: **from_**, **acct_sid**, **auth_token** (via keyring).
* **verbose**: (bool) [optional] print verbose output.

## Usage
After instantiating a WhatsApp object, using the API above, the following two methods can be used to send the message:
* **send()**: sends the message **synchronously**.
* **send_async()**: sends the message **asynchronously**.


### Example _**before**_ Configuring/Saving a profile, see [Configure](https://github.com/trp07/messages/wiki/Configuration)

### Script/REPL
```python
>>> from messages import WhatsApp
>>> w = WhatsApp(from_='+16195553232',
              to='+16198675309',
              auth=('ACjfkldjl', 'asdjfklsdfianfd'), 
              body='TestMessage', 
              attachments='https://imgs.xkcd.com/comics/python.png', 
              profile=myProfileName,
              save=True)
>>> w.send()          # send synchronously
>>> w.send_async()    # send asynchronously
Message sent...
```

### Example _**after**_ Configuring/Saving a profile, see [Configure](https://github.com/trp07/messages/wiki/Configuration)

### Script/REPL
```python
>>> from messages import WhatsApp
>>> w = WhatsApp(from_='+16195553232',
              to='+16198675309',
              body='TestMessage', 
              attachments='https://imgs.xkcd.com/comics/python.png', 
              profile=myProfileName)
>>> w.send()          # send synchronously
>>> w.send_async()    # send asynchronously
Message sent...
```

### CLI
```shell
$ messages whatsapp -t '+16198675309' \
-m 'Hello,\n\tTry this new package called MESSAGES!' \
-a 'https://imgs.xkcd.com/comics/python.png' \
-P myProfileName
Message sent...
```

## Twilio Service
In order to use this service, you must register with [twilio](https://www.twilio.com/), purchase a **from_** number, get the required API credentials, and register the **from_** number for the WhatsApp API sandbox.  This is a paid service.