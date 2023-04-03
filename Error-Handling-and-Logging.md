To make Error Handling work in the backend and the frontend (without exceptions in the backend breaking the frontend), we use the python logging module ([documentation](https://docs.python.org/3/library/logging.html), [introduction](https://realpython.com/python-logging/)) and the Django messages framework ([documentation](https://docs.djangoproject.com/en/4.1/ref/contrib/messages/)). Exceptions get send as messages to the frontend and displayed there and logged in the console.

### Usage:
This is how to use it in a calculation method:
```
from django.contrib import messages

def by_filter_something():
    # ...
    try:
        # your code that could cause an Exception e goes here
    except ATypeOfError as e:
        msg = "A step by a filter something method does not support ..., consider doing ... instead or some other descriptive message."
        level = messages.ERROR
        trace = str(e)
        aTypeOfErrorMessage = dict(level=level, msg=msg, trace=trace)
```


* `level`: Determines the priority, currently implemented are: `ERROR`, `WARNING` and `INFO` (all levels but the `DEBUG` level that map directly between Django messages framework and logging module). Ideally, our styling will reflect the different levels. It should be possible to add new levels if needed (see [django docu](https://docs.djangoproject.com/en/4.1/ref/contrib/messages/), [this post](https://stackoverflow.com/questions/2183233/how-to-add-a-custom-loglevel-to-pythons-logging-facility/35804945#35804945), don't forget the mapping in `constants/logging.py`).
* `msg` is the message that gets printed in the console and shown in the frontend.
* `trace` (_optional_) is the python Exception trace to make it easier to understand what caused the Exception.
* one message is a dict of level, msg and trace

In an appropriate location return the df, a dict with your usual outputs and a list of all messages/all errors that occurred during the method:
```
return intensity_df, dict(
            filtered_protein_list=None,
            anomaly_df=None,
            messages=[aTypeOfErrorMessage],
        )
```

Do not forget to test this behavior e.g. by asserting that certain keywords are in the messages output. For an example in the code see the outlier detection methods.