Although Atlascine was built for mapping stories in video- and audio-based media, we have developed a process for working with only text-based media (i.e. novels, interview transcripts, etc.). Atlases are dependent upon two basic files; the media (usually audio or video, .mp3 or .mp4 file) and the accompanying transcript/subtitles (.srt file). In order to work with only text-based media, we convert the text to a transcript with timestamps and generate an accompanying blank (or 'mute) audio file. We are working on simplifying this process and perhaps eventually integrating native support for  text-based media in Atlascine.

1. **Locate a digital version of the chosen text(s)**, likely in .epub or .pdf format
    * Ensure they are not copyrighted or you have permission to work with/publish them, and that there are are no digital rights management (DRM) protections on the file.

2. **Convert to text file(s)**, using one of the following methods:
    * Using [Calibre](https://calibre-ebook.com/), a free ebook management application that allows for the conversion of .epub files to .txt
    * Using [versTXTnet](https://github.com/pbriss7/versTXTnet) (or any similar text pre-processing program), a Python script that allows for the conversion of .epub and .pdf files to .txt, as well as the cleaning of these documents (see next step)
        * Note: currently only available in French, requires a basic knowledge of Python and the installation of some packages
    * Manually, by copying the content of your document to a .txt file in a basic text editor (such as Notepad on Windows or TextEdit on Mac)

3. **Remove unnecessary content from text files** (i.e. extraneous front and end matter, title pages, legal notices, table of contents, etc.), using one of the following methods:
    * Using [versTXTnet](https://github.com/pbriss7/versTXTnet), which also allows for the truncation and cleaning of .txt files, including the removal of stopwords (frequently used words without significant meaning) and other unwanted characters (punctuation, numbers, symbols, etc.)
        * Depending on your project, the removal of stopwords and punctuation is likely not recommended for Atlascine
        * Note: only allows for the identification of stopwords in English- and French-language texts
    * Manually, again by using a basic text editor and removing unnecessary content. 

***What remains at this point should be only the text you wish to see in the atlas.***

4. **Generate time-based media files**
    * Using [this Python program](https://github.com/geomedialab/generate-subtitles-and-audio-from-txt), input the cleaned .txt file and export the generated transcript (.srt) and audio (.mp3) files
        * The length of these files is calculated based on the number of words in the document, with subtitles split by sentence, and an assumed speed of three words per second (this can be changed by modifying the Python script)
        * Note: depending on the length of your text, this can generate relatively long (and therefore large) audio files

5. **Create Atlascine atlas and upload the generated audio (.mp3) and transcript (.srt) files**
    * See [this wiki page](https://github.com/geomedialab/atlascine/wiki/Creating-Content-in-Atlascine) for more details and next steps