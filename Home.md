# Welcome to the scripts wiki!

I will explain how each script was created and why, cause some of them might seem quite dubious.

## 1. [urlencoder](https://github.com/mimixeux/scripts/blob/main/urlencoder.py)

While solving the bountyhunter box on htb I had to url-encode the payload and while one of the payloads worked well, i had tremendous problems with the second one because of the way some key characters were url-encoded. The reason is that burp's decoder or most online tools - encode some key characters, which may disrupt the workflow of a payload in php wrappers, for instance. To solve this problem, i wrote a shitty script which takes both a file and plaintext input from a user and url-encodes it while keeping key characters intact.