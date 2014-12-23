```
		// selection
		String selection = MediaStore.Video.Media.DATA + " like '%mnt/sdcard/DVR%'";
		// set query directory
		String path = Environment.getExternalStorageDirectory() + "/DVR";
		// selectionArgs：
		String[] selectionArgs = { path};

		ContentResolver cr = this.getContentResolver();
```

Assign selection like "like ?" and use selectionArgs, but doesn't work, so just set it as null.
```
		Cursor cursor = cr.query(MediaStore.Video.Media.EXTERNAL_CONTENT_URI,
				null, selection, null, null);
```

```
		BitmapFactory.Options options = new BitmapFactory.Options();
		options.inDither = false;
		options.inPreferredConfig = Bitmap.Config.ARGB_8888;

		if (cursor.moveToFirst()) {
			do {
				int id = cursor.getInt(cursor
						.getColumnIndex(MediaStore.Video.Media._ID));

				Bitmap thumbnail = MediaStore.Video.Thumbnails.getThumbnail(
						cr, id, Images.Thumbnails.MINI_KIND,
						options);
				mVideoThumbnailers.add(thumbnail);
			} while (cursor.moveToNext());
		}
		cursor.close();
```