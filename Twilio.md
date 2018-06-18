The **text** module provides an easy and intuitive interface to construct and send text messages.  Currently the only text message service offered is **twilio**

## Twilio API
Twilio(**from_**=None, **to**=None, **acct_sid**=None, **auth_token**=None,
      **body**='', **attachments**=None, **profile**=None, **save**=False)

* **from_**: (str) The phone number the message will originate from, i.e. '+16195553232'.  **Required** if not pulling phone number from config file.  **Not required** if using saved phone number in config file.
* **to**: (str) [required] The destination phone number.
* **body**: (str) [optional] The body text of the message to send.  Use body text from a **file** by setting body=file.read().
* **acct_sid**: (str) the account sid, the **public** API credential you received from twilio.  **Required** if not pulling acct_sid from config file.  **Not required** if using saved acct_sid in config file.
* **auth_token**: (str) the authentication token, the **private** API credential you received from twilio.  Stored securely in your system's keyring backend if save=True.  **Required** if not pulling auth_token from config file.  **Not required** if using saved auth_token in config file.
* **attachments**: (str) [optional] a url, who's content you wish to attach in the message, such as a url for a picture.
* **profile**: (str) [optional] profile name to configure or use, see [Configuration](https://github.com/trp07/messages/wiki/Configuration)
* **save**: (bool) [optional] save profile by name for later use, see [Configuration](https://github.com/trp07/messages/wiki/Configuration)
    * params saved: **from_**, **acct_sid**, **auth_token** (via keyring).

## Usage
After instantiating a Twilio object, using the API above, the following two methods can be used to send the message:
* **send()**: sends the message **synchronously**.
* **send_async()**: sends the message **asynchronously**.

## Example

### Example _**before**_ Configuring/Saving a profile, see [Configure](https://github.com/trp07/messages/wiki/Configuration)

### Script/REPL
```python
>>> from messages import Twilio
>>> t = Email(from_='+16195553232',
              to='+16198675309',
              acct_sid='ACjfkldjl',
              auth_token='asdjfklsdfianfd', 
              body='TestMessage', 
              attachments='https://imgs.xkcd.com/comics/python.png', 
              profile=myProfileName,
              save=True)
>>> t.send()          # send synchronously
>>> t.send_async()    # send asynchronously
Message sent...
```

### Example _**after**_ Configuring/Saving a profile, see [Configure](https://github.com/trp07/messages/wiki/Configuration)

### Script/REPL
```python
>>> from messages import Twilio
>>> t = Email(from_='+16195553232',
              to='+16198675309',
              body='TestMessage', 
              attachments='https://imgs.xkcd.com/comics/python.png', 
              profile=myProfileName)
>>> t.send()          # send synchronously
>>> t.send_async()    # send asynchronously
Message sent...
```

### CLI
```shell
$ messages twilio -t '+16198675309' \
-m 'Hello,\n\tTry this new package called MESSAGES!' \
-a 'https://imgs.xkcd.com/comics/python.png' \
-P myProfileName
Message sent...
```


## Twilio Service
In order to use this service, you must register with [twilio](https://www.twilio.com/), purchase a **from_** number, and get the required API credentials.  This is a paid service.
