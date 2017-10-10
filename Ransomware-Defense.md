Ransomware takes over your machine and encrypts many or most files that are likely to be valuable to you.  It is said that ransomware can also reach into your backup solutions (Time Machine for example) and encrypt those files too.

If you deploy a Subsyncit solution, you can use it as part of a defense against ransomware, if you follow a few rules.

**Rule 1**: Set the Subversion Server up with a user ID that has a long password, and keep that password on paper somewhere rather than as a credential on your regular desktop/laptop (The Ransomware software cannot discover it), this includes perhaps **NOT** having PKI access to the backup machine over SSH.

**Rule 2**: Set up a Subversion accounts (not a system account) to allow users to update content within Subversion using Subsyncit.

The malware can easily encrypt the contents of your valuable files, and Subsyncit itself may well start to synchronize that with the Subversion server.

At some point you discover your machine has been compromised and your files encrypted. If you don't want to pay the ransom, you completely reformat the machine and install all applications afresh. To get your files back, you can do a regular Subversion checkout of the revision before the ransomware encryption began.

TODO - how to reconnect the Subsyncit again. 

