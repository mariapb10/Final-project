Patria Milagro – Abelardo de la Espriella TikTok Compilation
About the Project

The purpose of this project was to create a video compilation of all the times Abelardo de la Espriella said "Patria Milagro" in his TikTok videos since he became president on August 7.

I wanted to find out how many times he used this expression and create one single video with all the moments in which he said it.

To do this, I collected his TikTok videos, downloaded them, transcribed their audio, searched through the transcriptions, and finally put together the relevant clips into one video.

Project Steps

I divided the project into different steps, each one corresponding to a Jupyter Notebook in this repository.

1. Scraping the TikTok profile

Notebook: Final project - tiktok scrapping.ipynb

First, I saved the HTML of Abelardo de la Espriella's TikTok profile page, including the videos posted since August 7, when he became president.

Then, I scraped the HTML to extract the links to all the TikTok videos I wanted to analyze. I saved these links so I could use them in the following steps.

2. Downloading the TikTok videos

Notebook: Final project - download tiktoks.ipynb

Once I had collected all the TikTok links, I used yt-dlp to download the videos.

This gave me the video files that I would later use for transcription and analysis.

3. Transcribing the videos

Notebook: Final project - transcription.ipynb

After downloading the videos, I used Whisper to transcribe their audio into text.

This allowed me to work with the spoken words instead of having to watch every video individually.

4. Counting how many times he said "Patria Milagro"

Notebook: Final project - Patria Milagro count.ipynb

I then examined the transcriptions to find every time Abelardo de la Espriella said "Patria Milagro".

By searching through the transcripts, I could identify the videos in which the expression appeared and count how many times he said it.

5. Creating one single video

Notebook: Final project - one single video.ipynb

Once I identified the relevant moments, I went back to the original videos and located the clips in which he said "Patria Milagro".

I extracted these clips and joined them together to create one continuous video compilation containing all the moments.

6. Creating the webpage

Notebook: Final project - web page.ipynb

Finally, I created a webpage where the final video could be uploaded and watched.

I used Claude Code to help me build the webpage.

Tools Used
Python: To organize and process the data.
Jupyter Notebook: To work through the different steps of the project.
HTML scraping: To collect the TikTok video links.
yt-dlp: To download the TikTok videos.
Whisper: To transcribe the audio from the videos.
Claude Code: To help create the webpage where the final video is uploaded.
Final Result

The final result is one video compilation containing all the clips I could identify in which Abelardo de la Espriella says "Patria Milagro" in his TikTok videos since August 7.

The goal was to bring all these separate moments together into one video, making it easy to see and count how many times he used the expression.
