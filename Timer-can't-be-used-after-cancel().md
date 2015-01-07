```
				timer = new Timer();
				timer.schedule(task, maxDurationInMs, maxDurationInMs);

			} else {
				timer.cancel();
				timer = null;
```