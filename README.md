# tools4all
A curated collection of tools to aid transcriptionists and subtitlers.

# Aegisub
While all subtitle formats can be handled by the Subtitle Edit application also listed here, Aegisub specifically focuses on the Advanced SubStation Alpha format. So, if you only plan on building Advanced SubStation Alpha scripts, you may consider using Aegisub as an alternative because its GUI is specifically designed with ASS in mind and brings all of the ASS-specific options right to the forefront, as well as comes with ASSDraw to aid in designing vector images which can be included in your scripts.

**Aegisub**  
https://github.com/Aegisub/Aegisub/releases

# FontBase
FontBase allows you to quickly load and unload only the fonts you want when you want them, without having to actually install any of them. This allows you to more effectively manage your resources when working with large collections of fonts, such as Google Fonts. You can also load individual fonts or folders of fonts, or watch folders of fonts if you are actively adding and/or removing fonts from a given font folder.

**FontBase**  
https://fontba.se/

# Google Colab
Google Colab allows everyone free and instant access to a high-powered cloud-hosted virtual machine with a templated environment ready to go and specifically optimized for Python AI projects. The below colab notebooks are also clearly labeled in parentheses as to whether they are a GPU or CPU notebook, which could be important to know since GPU usage is much more restrictive/limited than CPU usage, depending on whether you pay for credits or just use the free daily quotas.

**Whisper (GPU)**  
Whisper is OpenAI's speech recognition system, which is the upstream repository upon which most other such projects are forked from or based on somehow, and is still paving the way for much of the cutting-edge development in the space.  
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Transcripts4All/tools4all/blob/main/whisper.ipynb)

**faster-whisper (GPU)**  
As the name implies, faster-whisper is a much faster and much less GPU-intensive Whisper implementation, for the same accuracy, based on the CTranslate2 inference engine.  
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Transcripts4All/tools4all/blob/main/faster-whisper.ipynb)

**Faster-Whisper-XXL (GPU)**  
A stand-alone compiled version of faster-whisper which also supports diarization and adding speaker tokens.  
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Transcripts4All/tools4all/blob/main/Faster-Whisper-XXL-GPU.ipynb)

**Faster-Whisper-XXL (CPU)**  
The same thing as the above Faster-Whisper-XXL, supporting diarization, but running on CPU instead of GPU.  
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Transcripts4All/tools4all/blob/main/Faster-Whisper-XXL-CPU.ipynb)

# Google Fonts
Google Fonts are a go-to for anyone needing free and open-source fonts since they have a huge selection to choose from, are the most popular font collection used on the Web, as well as are the native fonts used by Android, so basically everyone is already familiary with them in one way or another.

**Google Fonts Website**  
The Google Fonts website provides a nice front end to the Google Fonts collection, with browsing and search capabilities based on a number of criteria.  
https://fonts.google.com/

**Google Fonts GitHub Repository**  
The Google Fonts GitHub repository is where the actual magic is happening behind the scenes in the curation of the actual fonts themselves. You can either clone the repo with git or grab the master.zip and instantly have all of the Google Fonts at your disposal on your local machine.  
https://github.com/google/fonts

# InqScribe
This is not FOSS, but the free version has everything you need to quickly and easily trascribe any audio or video file. It's a nice, clean, streamlined application with a small footprint, so transcribing even large media files on machines with quite limited resources is still quite a smooth process with this. The only slight annoyance is that you cannot save directly from the interface in the free version. However, since this is not a word precessor anyway and not good for things like spell-checking, etc., you will probably want to manually periodically cut and paste your work into a word processor anyway and save your work through the word processor application (Microsoft Word, LibreOffice Writer, etc.).

**InqScribe**  
https://www.inqscribe.com/

# LibreOffice
FOSS office suite of applications. If you were ever worried you might have to buy Microsoft Office to get work done and collaborate with others sharing Microsoft Office documents, think again!

**LibreOffice**  
https://www.libreoffice.org/download/download/

# Media Player Classic - Home Cinema
This is a nice lightweight media player that works with Avisynth and FFmpeg pipes out of the box and is much more streamlined than VLC, so a great minimalistic media player if you want a GUI that's a bit more extensive than FFplay but not as resource-intensive as VLC.

**Media Player Classic - Home Cinema**  
https://github.com/clsid2/mpc-hc/releases

# Opcion
A nice little open-source font viewer that lets you sample fonts using any text you want, and especially great for if you need to quickly sample through a lot of fonts. If you're wary about downloading the installer executable, just get the portable .jar Java file instead and it should work as is as long as you have Java installed on your machine.

**Opcion**  
http://opcion.sourceforge.net/

# Subtitle Edit
As the name suggests, this is a great subtitle editor to quickly and easily put together or convert substitles for a variety of subtitle formats.

**Subtite Edit**  
https://github.com/SubtitleEdit/subtitleedit/releases

# TranscribeFile
This is not FOSS, but it is free and needs no account or install. It runs the Whisper model right inside your web browser, so the audio or video file is processed on your own machine and never uploaded, which matters when you are handling confidential recordings. You get a first-draft transcript with timestamps, then a built-in subtitle editor where you can fix wording, split or merge lines and adjust timings while the media plays. It exports TXT, DOCX, SRT and VTT, and it can also open existing SRT, VTT or SBV files for editing or converting. A machine with WebGPU support is much faster; without it, the model falls back to running on the CPU.

**TranscribeFile**  
https://transcribefile.com/subtitle-editor/

# VLC
You probably already know what VLC is, but I am just including it here for completeness since it can easily be part of any AV workflow. You can also pipe FFmpeg directly into VLC just like FFplay and it can serve as a more robust replacement.

**VLC**  
https://www.videolan.org/vlc/
