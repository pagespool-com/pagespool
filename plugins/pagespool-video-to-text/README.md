# Video to Text

Attach a video or link to the file, and Claude writes down what is said in it: a transcript with punctuation, paragraphs, times and speakers, ready to read. An audio file works too.

## What you can ask

- "Transcribe this video into a clean transcript with the time at each paragraph, and give it to me as a Word document: https://upload.wikimedia.org/wikipedia/commons/9/9c/Kate_Rubins-_Science_on_the_Space_Station.webm"
- "Here is an interview. Write out everything that is said and label who is speaking."
- "Turn this lecture into text I can read, and add the subtitles as an SRT file."

The first one works without a video of your own. It is a NASA video in the public domain, under three minutes long.

## What you get

- Every sentence, with a time at each paragraph; broken sentences are repaired, and misheard words are corrected where the context settles them
- The speakers told apart when several people talk
- A short transcript in the chat, a longer one as a Word document, or the format you name
- Subtitles as an SRT file, if you ask for them
- A short list of doubtful words to check, and of parts where no words were recognized

It recognizes 25 languages: Bulgarian, Croatian, Czech, Danish, Dutch, English, Estonian, Finnish, French, German, Greek, Hungarian, Italian, Latvian, Lithuanian, Maltese, Polish, Portuguese, Romanian, Russian, Slovak, Slovenian, Spanish, Swedish and Ukrainian.

## What it can't do

- Other languages, such as Hindi, Arabic, Turkish or Chinese, come out as wrong text.
- YouTube links can't be transcribed. If the video has captions, open its description on a computer, click "Show transcript" and paste the text into the chat. Claude works from that.
- A link has to lead to the video file itself. A Google Drive link or a page with a player doesn't, so attach the file instead.
- Names can come out misspelled, and in a noisy recording voices can be mixed up. Check names, figures and speakers before you quote somebody.
- It writes transcripts and subtitles. For a summary or minutes, ask Claude once the transcript is there.
- It doesn't cut or edit videos.

## Account and limits

You need a free Pagespool account. Claude asks you to sign in the first time. The free account starts with a few free runs on this connector and then has two a day. One transcription is one run.

| What | Limit |
|---|---|
| A free run | the first 10 minutes of a recording |
| A run with Pro | 5 hours, or 2 hours with speakers |
| File size | 400 MB |

On Claude's Free plan, an attached file can have up to 30 MB. The connector transcribes one recording at a time for everyone. If it is busy, the call is refused and uses no run.

Claude can send attached files to connectors in normal chats, and asks you before the first one. It can't in incognito chats, and not yet on every Free account. On Team and Enterprise plans an owner has to turn it on. The details are in [Claude's help article](https://support.claude.com/en/articles/18534325-send-files-to-connected-apps-and-save-files-from-them). A link to a video file works without it.

Plans are on the [pricing page](https://pagespool.com/pricing).

## Data

The plugin sends your video, its sound or the link to api.pagespool.com. The recording is saved there until it has been transcribed and is deleted then. The transcript is deleted 7 days after you sent the recording. Neither reaches a backup. To tell speakers apart, the voices are grouped within that one recording, and no voice profile is kept. Usage records say which tool was called, when and how the call ended, with the file type and ranges of its size and length. They don't contain the recording, its name, the link or the text.

Details are in the [privacy policy](https://pagespool.com/privacy).

## Engine

Speech is recognised by Parakeet Ultra by Moondream, a further-trained version of NVIDIA's Parakeet TDT 0.6b v3 (both CC BY 4.0).

It runs on Pagespool's own servers. Licenses and source links are on the [open-source page](https://pagespool.com/connectors/open-source). Pagespool is not affiliated with Moondream, NVIDIA, Google, NASA or Anthropic.
