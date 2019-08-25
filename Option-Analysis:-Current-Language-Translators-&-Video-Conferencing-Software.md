# Skype Real-Time Language Translator with Azure Microsoft Cognitive Services
* SaaS offering for real-time language translation as part of Skype
* Conversion for 10 languages
* Text translator for over 60 languages
* Utilizes machine learning
* Available on Windows 7 & Up, OSX, and in desktop, mobile, wearables
* Automatic speech recognition -> speech correction -> Microsoft translate -> text to speech
* SMT vs NMT to translate, uses a model that has been trained through uploading millions of sentences, words, speech
* https://www.skype.com/en/features/skype-translator/
* https://blogs.skype.com/news/2014/12/15/skype-translator-how-it-works/
* https://www.microsoft.com/en-us/translator/business/machine-translation/

# Google Assistant & Pixel Buds with Google Cloud Translator
* Google Assistant bilingual capabilities only available in the US
* AutoML translation & translation API - train a model with phrases in desired languages, evaluate model and repeat
* Google Translate API: https://cloud.google.com/translate/
* How Pixel Buds Work: https://techxplore.com/news/2017-11-google-pixel-buds-earphones-languages.html

# Amazon Translate & Polly

# Google Hangouts, Amazon Chime, Zoom, Slack, GoToMeeting, Join.Me, Facebook Video, FaceTime
* Most popular video conferencing applications in industry (https://www.turbinehq.com/blog/5-video-conferencing-apps, https://zapier.com/blog/best-video-conferencing-apps/)
* Currently, non of these platforms support bilingual video conferencing

# General Notes
* The basic flow of real time bilingual video conferencing: Condition input, language identification, automatic speech recognition, speech to text, text "cleanup", natural language processing, text to speech
* Basic system for a bilingual video conferencing application: Frontend display -> video API/Lambda -> speech to text (ASR) -> translation api (Neural network) -> text to speech -> output to service -> output to user
