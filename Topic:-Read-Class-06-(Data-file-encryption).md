Welcome to the Ops401_Reading_Notes- wiki!

Topic: Read Class 06 (Data file encryption)

This topic matters because transferring sensitive or private data is essential to the functionality and operations for many companies and organizations. Moreover, doing so safely and securely, to maintain confidentiality and integrity of the data.

Applying The CIA Triad To Your Enterprise File Transfer & What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?:

(1) You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?
> If I were responsible for the company's file server, I would require 2-factor authentication to preserve the confidentiality element of the CIA triad, as well as hash functions to ensure the integrity element of the CIA triad, and lastly establishing a failover server to provide the availability element of the CIA triad.

(2) Explain how hashing verifies data integrity using non-technical terms.
> Hashing verifies data integrity to ensure that the data sent is the exact same as the data received. If anyone were to intercept that data then it would show the recipient of the data. In other words, when playing telephone with 3 people (A, B, C). Hashing would ensure that the message sent from person A to person C is the exact same match and person B did not have access/intercept that message.

(3) How is hashing and encryption different?
> Hashing checks to see whether or not a file or piece of data has been tampered or altered in any way in order to ensure integrity. Whereas encryption purposefully scrambles the data unreadable prior to being sent or while being sent, and is later decrypted on the receiver's side in order to preserve confidentiality. Additionally, hashing does not require keys, whereas encryption requires keys for encrypting and decrypting the data. Lastly, hashing cannot be undone once it has been set, whereas encryption can be reversed, or rather decrypted to its original form.


Source Title: Applying The CIA Triad To Your Enterprise File Transfer & What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?
Source Link: https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet  &  https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/ 

## Things I want to know more about
Are hashing or encryption techniques more commonly used by spies (or in the intelligence industry)?