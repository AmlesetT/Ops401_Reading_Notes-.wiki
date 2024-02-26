Welcome to the Ops401_Reading_Notes- wiki!

Topic: Read Class 36 (XSS with w3af, DVWA)

This topic is important because understanding how these vulnerabilities may be exploited can help identify ways to protect against them.

Cross-site scripting:

(1) Explain how a cross-site scripting attack works in non-technical terms.
> During traveling, you are a tourist who has just landed at an airport in a new city. You leave the airport after hailing a yellow car with the words "taxi" written on it. Upon entering the vehicle, you realize nothing about this seems official and now you are taken to a completely different destination than anticipated. Cross-site scripting exploits the vulnerability of web sites and/or applications where users frequent under the disguise of the website or application to carry out malicious tasks.

(2) What are the three types of XSS attacks?
> The 3 types of XSS attacks include: (1) "Reflected XSS: where the malicious script comes from the current HTTP request" (2) "Stored XSS: where the malicious script comes from the website's database" (3) "DOM-based XSS: where the vulnerability exists in client-side code rather than server-side code" (from Cross-site scripting).

(3) If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?
> If an attacker successfully exploits a XSS vulnerability, they could carry out malicious attacks/activities, access any data available to the user, inject malicious payloads/trojans into the website/application, impersonate the website, etc.

(4) What are some security controls that can be implemented to prevent XSS attacks?
> Some security controls that can be implemented to prevent XSS attacks include: filter user input on arrival, encode data on output, the use of appropriate response headers, use content security policy, as well as using Burp Suite's web vulnerability scanner to scan for potential XSS attacks (from Cross-site scripting).


Source Title: Cross-site scripting
Source Link: https://portswigger.net/web-security/cross-site-scripting 

## Things I want to know more about
Is it possible to include safeguards during the software development stages for potential vulnerabilities such as XSS scripting?
Would exposing a XSS vulnerability to a company be a technique used to show your value to them as a potential employee?
Are there any potential legal implications or consequences for companies that fail to adequately protect against XSS vulnerabilities and suffer a security attack or breach as a result?