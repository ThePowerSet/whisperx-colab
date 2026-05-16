# WhisperX on Google Colab

This repository contains a ready-to-use Google Colab notebook for audio transcription and diarization using [WhisperX](https://github.com/m-bain/whisperX).

## Why this notebook?
Running Whisper locally can be resource-intensive and quickly overheat your PC. I created this notebook to easily offload the heavy lifting to Google Colab's GPUs, keeping your local machine cool and usable.

## Note on File Uploads
Currently, the notebook relies on a manual file upload widget. While this gets the job done, it can be quite slow. 
A common and much faster alternative for batch processing is to mount Google Drive. However, **my explicit goal here was to avoid relying on Google Drive**, keeping the workflow completely standalone.

**Future improvements:**
Finding a more efficient way to handle multiple file uploads and batch processing natively within the Colab instance, without falling back to Google Drive integration.

## Credits
A special thanks to [Martín Gaitán](https://mgaitan.github.io/en/posts/whisperx-tutorial/) for the original idea and the very useful guide that inspired this notebook.
