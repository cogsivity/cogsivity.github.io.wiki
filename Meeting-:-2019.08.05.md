Agenda:

First project is small. Uses nodejs, docker, Amazon ECS, REST, MySQL. No GUI.

I have a github repo ready; please do not commit directly to master. Create branches and use pull requests. I will approve and merge pull requests.

Future projects will have a GUI and I need to decide between VUE.js and React. I welcome suggestions.

Need input files. These are confidential files.

Note: Supposedly there can be duplicates records in these files. I'll help find out if each record has a unique identifier or what.

Also, this application won't do any "intelligent" analysis of the records; for example, it won't calculate rates for calls, and it won't match up phone numbers to subscriber names, etc. It will essentially just parse the files and either return JSON or store them in a database. The only exception will be the detection of duplicate records. Note that there can also occasionally be errors in these files. For example, a call duration might be incorrect and claim a caller was on the phone for dozens of hours when in fact the call was only a few minutes. Again, we won't detect that here. The only errors we will catch are records that are mangled and cannot be parsed.


