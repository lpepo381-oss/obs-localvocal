🧠 **Fine-Tuning Whisper with Common Voice**
If you want to improve subtitle accuracy in OBS using LocalVocal, you can fine-tune OpenAI’s Whisper model with public MP3 datasets from Common Voice.

✅**Why Common Voice?**
• Free and open-source multilingual speech dataset
• Includes MP3 audio files and matching transcriptions
• Suitable for training and evaluating transcription models
• Allows you to preserve your own dialect and improve recognition of regional speech patterns

🔧 **How to Fine-Tune Whisper**
1. Download the dataset
Visit [Common Voice](https://commonvoice.mozilla.org/de)
 and download the ZIP file for your language (e.g. German).
2. **Prepare the training data**
Use the MP3 files and their transcriptions to create a manifest file (e.g. ) that maps audio to text.
3. **Use a fine-tuning script**
Recommended repo: saeedzou/whisper-finetuning
Follow the instructions to train a Whisper model with your custom data.
4. **Integrate into LocalVocal**
Replace the default Whisper model with your fine-tuned version to improve recognition accuracy – especially for dialects, slang, or noisy environments.

⏱️ **Processing Time Note**
For example, processing 365 MB of speech data took just over 3 hours on a standard setup.
This was the smallest dataset available, so expect longer durations for larger language packs.

