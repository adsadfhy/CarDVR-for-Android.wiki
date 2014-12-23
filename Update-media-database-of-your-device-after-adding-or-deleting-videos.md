Android won't update its media database if you save or delete a video file on sdcard, you have to use some code to update it. If you don't do this, you can't get information of videos you just saved by using query.
```c#
	public void updateGallery(String filename)
	{
		MediaScannerConnection.scanFile(this, new String[] { filename }, null,
				new MediaScannerConnection.OnScanCompletedListener() {

					@Override
					public void onScanCompleted(String path, Uri uri) {
						// TODO Auto-generated method stub
						Log.i("ExternalStorage", "Scanned " + path + ":");
						Log.i("ExternalStorage", "-> uri=" + uri);
					}

				});
	}
```

