```
				timer = new Timer();
				timer.schedule(task, maxDurationInMs, maxDurationInMs);

			} else {
				timer.cancel();
				timer = null;
```

If I call timer's cancel function, its schedule can't work well again, so I have to new a timer if I want to schedule a repeat task again.

Here are the comments from Google's documents:

>Cancels the Timer and all scheduled tasks. If there is a currently running task it is not affected. No more tasks >may be scheduled on this Timer. Subsequent calls do nothing.

