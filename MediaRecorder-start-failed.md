```
                                // Unlock the camera object before passing it to media recorder.
				mCamera.unlock();
				mMediaRecorder.setCamera(mCamera);
				mMediaRecorder.setVideoSource(MediaRecorder.VideoSource.CAMERA);
				mMediaRecorder.setAudioSource(MediaRecorder.AudioSource.MIC);
				// .3gp
				mMediaRecorder
						.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP);
				// video encoder
				mMediaRecorder.setVideoEncoder(MediaRecorder.VideoEncoder.H264);
				// audio encoder
				mMediaRecorder
						.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB);

				File dir = new File(Environment.getExternalStorageDirectory()
						+ "/DVR");
				if (!dir.exists()) {
					dir.mkdir();
				}

				File videoFile = new File(dir, "dvr"
						+ System.currentTimeMillis() + ".3gp");
				mMediaRecorder.setOutputFile(videoFile.getPath());
```
				**mMediaRecorder.setVideoSize(960, 720);**
```
				mMediaRecorder.setVideoFrameRate(videoFramesPerSecond);
				mMediaRecorder.setPreviewDisplay(mSurfaceHolder.getSurface());
				mMediaRecorder.setMaxDuration(maxDurationInMs);
```
hello