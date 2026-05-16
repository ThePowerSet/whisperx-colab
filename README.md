# WhisperX on Google Colab

This repository contains a ready-to-use Google Colab notebook for audio transcription and diarization using [WhisperX](https://github.com/m-bain/whisperX).

## Why this notebook?
Running Whisper locally can be resource-intensive and quickly overheat your computer. I created this notebook to easily offload the heavy lifting to Google Colab's GPUs, keeping your local machine cool and usable. And also you won't have to install the model locally and consume storage. 

## Why I find this interesting

Apart from the advantages above, what I think is relevant is that we are creating a virtual environment on Google Colab while also being able to use the GPU/CPU resources offered by Google for free.

That can be very useful in several situations:

1. You use Google Colab and cannot run/install a particular package
2. Some packages and frameworks may not work properly on certain machines (as sometimes happens on recent MacBooks using Metal acceleration)
3. ...

## Note on File Uploads
Currently, the notebook relies on a manual file upload widget. While this gets the job done, it can be quite slow. 
A common and much faster alternative for batch processing is to mount Google Drive. However, **my explicit goal here was to avoid relying on Google Drive**, keeping the workflow completely standalone.

**Future improvements:**
Finding a more efficient way to handle multiple file uploads and batch processing natively within the Colab instance, without falling back to Google Drive integration.

## Credits
A special thanks to [Martín Gaitán](https://mgaitan.github.io/en/posts/whisperx-tutorial/) for the original idea and the very useful guide that inspired this notebook.
