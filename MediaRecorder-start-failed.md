

>                               if (mMediaRecorder == null)
> 					mMediaRecorder = new MediaRecorder();
> 				else
> 					mMediaRecorder.reset();

> //				Parameters parameters = mCamera.getParameters();
> //				List<Size> sizes = parameters.getSupportedVideoSizes();

> 				// Unlock the camera object before passing it to media recorder.
> 				mCamera.unlock();
> 				mMediaRecorder.setCamera(mCamera);
> 				mMediaRecorder.setVideoSource(MediaRecorder.VideoSource.CAMERA);
> 				mMediaRecorder.setAudioSource(MediaRecorder.AudioSource.MIC);
> 				// .3gp
> 				mMediaRecorder
> 						.setOutputFormat(MediaRecorder.OutputFormat.THREE_GPP);
> 				// video encoder
> 				mMediaRecorder.setVideoEncoder(MediaRecorder.VideoEncoder.H264);
> 				// audio encoder
> 				mMediaRecorder
> 						.setAudioEncoder(MediaRecorder.AudioEncoder.AMR_NB);

> 				File dir = new File(Environment.getExternalStorageDirectory()
> 						+ "/DVR");
> 				if (!dir.exists()) {
> 					dir.mkdir();
> 				}

> 				File videoFile = new File(dir, "dvr"
> 						+ System.currentTimeMillis() + ".3gp");
> 				mMediaRecorder.setOutputFile(videoFile.getPath());

> 				**mMediaRecorder.setVideoSize(960, 720);**
> 				mMediaRecorder.setVideoFrameRate(videoFramesPerSecond);
> 				mMediaRecorder.setPreviewDisplay(mSurfaceHolder.getSurface());
> 				mMediaRecorder.setMaxDuration(maxDurationInMs);
> 				// mMediaRecorder.setProfile(CamcorderProfile
> 				// .get(CamcorderProfile.QUALITY_HIGH));
> 				// mMediaRecorder.setMaxFileSize(maxFileSizeInBytes);

> 				try {
> 					mMediaRecorder.prepare();
> 					mMediaRecorder.start(); // Recording is now started
> 					isRecording = true;
> 				} catch (IllegalStateException e) {
> 					Log.e(TAG, e.getMessage());
> 					e.printStackTrace();
> 					return;
> 				} catch (IOException e) {
> 					Log.e(TAG, e.getMessage());
> 					e.printStackTrace();
> 					return;
> 				}

