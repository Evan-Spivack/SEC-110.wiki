# What is web security?
We defined it as "the practice of protecting websites, web applications, and web services from cyber threats."

# CIA Triad in Web Security
## Confidentiality
Preventing unauthorized or unwanted access with encryption, access controls, and authentication
## Integrity
Ensuring data is accurate, consistent, and untampered with with checksums, digital signatures, version control, and access logs.
## Availability

# OWASP Top 10 (Open Web Application Security Project)
An industry-standard list of the most critical web app security risks. It's updated regularly to reflect current threats and the current threat landscape. It's less one-sided than other lists as the info is given from people all over the world.
## Current list as of 10/28/2025 (starting with 1)
* Broken access control
* Cryptographic fails
* 2021 injections
* Insecure design
* 2021 security misconfig

# Injection Attacks
## SQL
SQL injections (SQLi) is when attackers insert malicious SQL code into the input fields. This allows the attacker to hack the website and gain information about every account on the website. If not secured against SQLi attacks the website would dump the data the attacker wants all at once, making it an easy method for getting data.
## Commands
Command injections are one of the most common, where the attacker puts the executable code into the input fields and it then runs over a server. This also dumps a lot of information at once.

# Cross Site Request Forgery (CSRF)
CSRF is where the attacker basically traps an input field on a trusted site to get the information whenever a user logs in to their account. This could be someone trapping a bank log in input field to get the usernames and passwords of other users.

# Securing Websites
* Request Filtering
* Allow/Deny lists
* CSRF Token Implementation
* Input Validation and Sanitation

# Certificate Authorities (CA)
Third party companies that test and certify websites to make sure the site is in fact secure. These certificates have to be renewed after a specified amount of time by the same company, and information about them can be seen by client side users of websites.