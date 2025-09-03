Audio Recognition System using Speech Recognition
=================================================

This project is a Python-based audio recognition system that transcribes spoken words from an audio file into text. It uses the SpeechRecognition library to perform the speech-to-text conversion.

Description
-----------

The system is built within a Jupyter Notebook. It takes the path to an audio file as input from the user. To ensure compatibility, the script first converts the provided audio file into the WAV format using ffmpeg. It then utilizes Google's Speech Recognition service through the SpeechRecognition library to process the audio and generate a text transcription, which is then printed as the output.

Features
--------

*   **Speech-to-Text Conversion:** Transcribes speech from an audio file into text.
    
*   **Google Speech Recognition:** Leverages the power of Google's speech recognition engine for accurate transcription.
    
*   **Audio File Compatibility:** Uses ffmpeg to convert various audio formats to WAV for processing.
    
*   **User-Friendly:** Prompts the user for the audio file path for easy interaction.
    

Requirements
------------

The following libraries and tools are required to run this project:

*   Python 3
    
*   SpeechRecognition
    
*   pydub
    
*   ffmpeg-python
    
*   ffmpeg
    

Installation
------------

1.  Bashgit clone https://github.com/your-username/Audio\_Recognition\_system\_using\_Speech\_Recognition.git
    
2.  Bashpip install SpeechRecognition pydub ffmpeg-python
    
3.  Bashsudo apt-get updatesudo apt-get install ffmpeg
    

Usage
-----

1.  Open the code.ipynb file in a Jupyter Notebook environment.
    
2.  Run the code cells.
    
3.  When prompted, enter the full path to your audio file.
    
4.  The script will process the audio and print the final transcription.
    

Example
-------

**Input:**

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   Paste your audio path here-> /content/VID_20250901_184658.wav   `

**Output:**

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   Final Transcription (Audio): hello this is for the project that I'm making and it's quite difficult to find a man talking to himself with audio also   `