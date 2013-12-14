### Mono Develop

When loading certain the main solution file, Lasi.sln, users of Mono Develop may encounter an error where mono displays mangled text and does not load the solution at all. 

To remedy this, open Lasi.sln in the text editor of you choice and change the first line 
from:
Microsoft Visual Studio Solution File, Format Version 12.00
to:
Microsoft Visual Studio Solution File, Format Version 11.00

Save the file and reopen it in Mono Develop.