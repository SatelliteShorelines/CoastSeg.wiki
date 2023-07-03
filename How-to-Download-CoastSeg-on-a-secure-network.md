1. See where `pip.ini` file is located|

If none of these files exist make a file C:\Users\username\pip\pip.ini 
```
(base) PS C:\Users\dbuscombe> pip config -v list
For variant 'global', will try loading 'C:\ProgramData\pip\pip.ini'
For variant 'user', will try loading 'C:\Users\username\pip\pip.ini'
For variant 'user', will try loading 'C:\Users\username\AppData\Roaming\pip\pip.ini'
For variant 'site', will try loading 'C:\Users\username\AppData\Local\miniconda3\pip.ini'
```
2. Create the `pip.ini` file

Fill the `pip.ini` file with the your information for the following fields.

```
[user]
	name = User Lastname
	email = ulastname@gmail.com
[core]
	autocrlf = true
[credential "helperselector"]
	selected = <no helper>
[http]
	sslCAInfo = C:\Users\username\Documents\DOIRootCA2.cer
[global] 
    cert = C:\Users\username\Documents\DOIRootCA2.cer

```
3. Upgrade Pip

I could then run pip command without ssl warnings, e.g. pip -v list or python -m pip install --upgrade pip