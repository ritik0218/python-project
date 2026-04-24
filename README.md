PS C:\Users\Student\Desktop\ritik> & C:\Users\Student\AppData\Local\Programs\Python\Python311\python.exe "c:/Users/Student/Desktop/ritik/import datetime.py"
Traceback (most recent call last):
  File "c:\Users\Student\Desktop\ritik\import datetime.py", line 2, in <module>
    import speech_recognition as sr   #Google made library for speech to text
    ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
ModuleNotFoundError: No module named 'speech_recognition'
PS C:\Users\Student\Desktop\ritik> py -3.11 -m pip install pyaudio
Collecting pyaudio
  Downloading PyAudio-0.2.14-cp311-cp311-win_amd64.whl (164 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 164.1/164.1 kB 5.0 MB/s eta 0:00:00
Installing collected packages: pyaudio
Successfully installed pyaudio-0.2.14

[notice] A new release of pip available: 22.3 -> 26.0.1
[notice] To update, run: C:\Users\Student\AppData\Local\Programs\Python\Python311\python.exe -m pip install --upgrade pip
PS C:\Users\Student\Desktop\ritik> py -3.11 -m pip install SpeechRecognition
Collecting SpeechRecognition
  Downloading speechrecognition-3.16.0-py3-none-any.whl (32.9 MB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 32.9/32.9 MB 8.4 MB/s eta 0:00:00
Collecting typing-extensions
  Downloading typing_extensions-4.15.0-py3-none-any.whl (44 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 44.6/44.6 kB ? eta 0:00:00
Installing collected packages: typing-extensions, SpeechRecognition
  WARNING: The script sprc.exe is installed in 'C:\Users\Student\AppData\Local\Programs\Python\Python311\Scripts' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
Successfully installed SpeechRecognition-3.16.0 typing-extensions-4.15.0

[notice] A new release of pip available: 22.3 -> 26.0.1
[notice] To update, run: C:\Users\Student\AppData\Local\Programs\Python\Python311\python.exe -m pip install --upgrade pip
PS C:\Users\Student\Desktop\ritik> py -3.11 -m pip install pyttsx3
Collecting pyttsx3
  Downloading pyttsx3-2.99-py3-none-any.whl (32 kB)
Collecting comtypes
  Downloading comtypes-1.4.16-py3-none-any.whl (296 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 296.2/296.2 kB 9.2 MB/s eta 0:00:00
Collecting pypiwin32
  Downloading pypiwin32-223-py3-none-any.whl (1.7 kB)
Collecting pywin32
  Downloading pywin32-311-cp311-cp311-win_amd64.whl (9.5 MB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 9.5/9.5 MB 16.0 MB/s eta 0:00:00
Installing collected packages: pywin32, pypiwin32, comtypes, pyttsx3
  WARNING: The scripts pywin32_postinstall.exe and pywin32_testall.exe are installed in 'C:\Users\Student\AppData\Local\Programs\Python\Python311\Scripts' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
  WARNING: The script clear_comtypes_cache.exe is installed in 'C:\Users\Student\AppData\Local\Programs\Python\Python311\Scripts' which is not on PATH.
  Consider adding this directory to PATH or, if you prefer to suppress this warning, use --no-warn-script-location.
Successfully installed comtypes-1.4.16 pypiwin32-223 pyttsx3-2.99 pywin32-311

[notice] A new release of pip available: 22.3 -> 26.0.1
[notice] To update, run: C:\Users\Student\AppData\Local\Programs\Python\Python311\python.exe -m pip install --upgrade pip
PS C:\Users\Student\Desktop\ritik> 
