# My-TryHackMe-Journey
Welcome to my cybersecurity portfolio! 
This repository tracks my hands-on training in Security Operations Center (SOC) fundamentals. I am currently completing the **SOC Level 1 Path** on [TryHackMe](https://tryhackme.com) to build practical skills in threat detection, log analysis, and incident response.
So, I began to document my lessons from the Phishing Analysis Room, please bear with me.

In this room, I explored the anatomy of an email - I never knew that emails are segmented into three elements; the username(which identifies the specific user mailbox), the "@" symbol(which separates the username from the domain), and the domain name(which is responsible for receiving the message).
The Email Delivery System - speaking of the several protocols that work together to deliver emails; the Simple Mail Transfer Protocol(SMTP) sends the emails, the Post Office Protocol(POP3) downloads emails to device, and the Internet Message Access Protocol(IMAP) syncs emails across devices.

I understood Email Headers(which contains metadata about the message, such as sender and servers involved in delivery) and Email Body(which are either sent as text only or formatted HTML).

One practical exercise I did was examining the source of email body working with a Virtual Machine - 
I used a PDF converter or CyberChef to decode the base64 string of an email txt's source attachment. 

I developed the technical skills needed to investigate suspicious emails by extracting and analyzing both the header and body source code on ThunderBird in a Virtiual Machine. 

I learnt the different types of Phishing and the anatomy of a Phishing Email which was an eye opener because now I know what to look out for when I receive an unsolicited email, urgent emails, spoofed email addresses etc.

Also, I learnt how to defang hyperlinks or attachments which is a safe analysis practice.

Finally, I examined common phishing techniques and applied my knowledge to analyze real-world examples, identifying attacker's intent.



