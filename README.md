Project Overview and Purpose

This notebook provides a comprehensive solution for generating meeting minutes from audio or video recordings. It leverages OpenAI's Whisper for audio transcription and a fine-tuned Llama model (Meta-Llama-3.1-8B-Instruct) from Hugging Face for generating structured meeting minutes. The script is designed to be flexible, supporting various input methods (Google Drive, direct upload, local files) and handling large audio/video files by automatically extracting audio and splitting it into manageable chunks for transcription. It aims to automate the tedious process of creating meeting summaries, discussion points, takeaways, and action items.

Key Features and Functionalities:

Colab Integration: The script intelligently detects if it's running within a Google Colab environment (IN_COLAB flag) to adapt its behavior for file handling and authentication.

Flexible File Input: Users can choose from three methods to provide audio/video files:
  Google Drive: Mounts Google Drive to access files directly.
  File Upload: Allows direct file uploads within the Colab environment.
  Local File System: Supports providing a path to a local file (for non-Colab environments).
  
MP4 Audio Extraction: If an .mp4 video file is provided, the extract_audio_from_mp4 function (using moviepy) automatically extracts the audio track and saves it as an .mp3 file, which is then used for transcription.

Audio Splitting for Large Files: To circumvent OpenAI's Whisper API size limitations (25MB), the transcribe_audio_with_splitting function (using pydub) intelligently splits large audio files into smaller, manageable chunks (default 60 seconds). Each chunk is then individually transcribed, and the results are concatenated to form a full transcription.

OpenAI Whisper Transcription: Utilizes the whisper-1 model via the openai library to convert spoken audio into text. This is a crucial step for generating the content for the meeting minutes.

Hugging Face Model for Minute Generation: Employs a pre-trained, fine-tuned meta-llama/Meta-Llama-3.1-8B-Instruct model from Hugging Face Transformers. The model processes the transcription to generate structured meeting minutes, including a summary, key discussion points, takeaways, and action items with owners.

4-bit Quantization: The Llama model is loaded with BitsAndBytesConfig for 4-bit quantization, which helps in reducing memory usage and potentially speeding up inference on resource-constrained environments like Colab.

Authentication: Securely handles API key authentication for both Hugging Face (HF_TOKEN) and OpenAI (OPENAI_API_KEY) by retrieving them from Colab's userdata or environment variables.

Output Display: Presents the generated meeting minutes in Markdown format, either directly within the Colab notebook (IPython.display.Markdown) or printed to the console for non-Colab execution.
