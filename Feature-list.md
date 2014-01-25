Here is a full list of features provided by the PHPAuth Class :

* Uses prepared statements everywhere to mitigate SQL injection
* User possibilites : Login, register, activate account, resend activation email, reset password, change password, change email address, logout
* Thorough activity logging meaning all attempts at using the functions above are logged (including IP and timestamp) to check for hacking attempts, bugs in the system etc...
* Uses the hash_pbkdf2 function, with 3 different salts, resulting in extremely secure password storage
* Never sends a plaintext password, anywhere (Which is very bad practice BTW)
* Page protection (from non logged-in users) requires 5 lines of code, and that's with generous spacing
* Locks an IP out of system for 30 minutes after 5 failed attempts at any of the functions of the PHPAuth class
* No way for an attacker to "block" accounts by forcing them to be locked out
* All main functions (login, register, activate...) send back a return code ($return['code']), each one has a specific meaning so you can set custom error / success messages.
* Tracking system

