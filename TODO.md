These are just some items that I would like the package to be able to do; however, please feel free to add features that are not on this list!

### General:
1.  Create a nice logo that captures the intent of the package: messages via python.
2.  Continue to update docs and examples.
3.  Improve any area in this package that can be improved, made more efficient, made more compatible, etc.
4.  Create a better ```__repr__``` method in the ```messages._interface.Message``` interface class that mimics the output the **attrs** package creates.
5.  Incorporate logging

### CLI:
1.  Verify CLI options and validate behavior... _Does the CLI make sense_?
2.  Make sending messages asynchronously execute a background process.  The way it currently is, the process still hangs even when calling ***.send_async()**.

### API:
1.  Is the api specified in the **api.py** module intuitive
2.  Allow for specifying multiple message types in one messages.send() call
3.  Is there a better way to import a particular message class without having to import all of them at once?

### Ideas for Message Additions:
*  WhatsApp
*  [Textbelt](https://textbelt.com/)
*  [Slack postMessage](https://api.slack.com/methods/chat.postMessage)
*  [Facebook Messenger](https://developers.facebook.com/docs/messenger-platform)
*  AWS relevant messages
*  IRC
*  Discord
*  **ANYTHING** you can think of! 