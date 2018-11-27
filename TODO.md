These are just some items that I would like the package to be able to do; however, please feel free to add features that are not on this list!

### General:
1.  Continue to update docs and examples.
2.  Migrate docs from the wiki to a webpage like readthedocs.io
3.  Improve any area in this package that can be improved, made more efficient, made more compatible, etc.
4.  When instantiating a message object and the user changes the profile name, have the instance re-check the config profile.  Perhaps this involves making the **profile** attribute a **property**.


### CLI:
1.  Verify CLI options and validate behavior... _Does the CLI make sense_?  _Is it intuitive_?

### API Module:
1.  Is the api specified in the **api.py** module intuitive
2.  Allow for specifying multiple message types in one messages.send() call
3.  Is there a better way to import a particular message class without having to import all of them at once?

### Testing:
1.  **Integration Testing** - create an end-to-end integration suite that doesn't mock out the actual API calls, that way API changes can be found early and updated in the package.  Maybe this can be done in a couple of phases:  
    * Some VCR service to record HTTP interactions, so end-to-end testing can be done, including offline testing.  Such as through [VCRpy](https://github.com/kevin1024/vcrpy) or [Betamax](https://github.com/betamaxpy/betamax).
    * Actually calling the API in each test, possibly by stored secret credentials using a service like **AWS SSM**

### Eventloop Implementation:
1.  The Eventloop in the `_eventloop.py` module currently uses the **asyncio** module to send asynchronously.  Investigate if it might be better to just use a subprocess with a shared **multiprocessing.queues.Queue** data structure.


### Ideas (non-exhaustive) for Message Additions:
*  [Textbelt](https://textbelt.com/)
*  Texting via [SMS Gateways](https://www.opentextingonline.com/emailtotext.aspx)
*  [Facebook Messenger](https://developers.facebook.com/docs/messenger-platform)
*  Twitter DM
*  AWS relevant messages
*  IRC
*  Discord
*  **ANYTHING** you can think of! 