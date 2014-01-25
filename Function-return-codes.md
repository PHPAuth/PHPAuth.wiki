Here is a list of the return codes possible for each main function, and their meaning:

## login
* 0: IP is locked out of system
* 1: Username / Password is invalid
* 2: Username / Password is incorrect
* 3: Account not activated
* 4: Login successful (Also returns $return['session_hash'] the hash for the session : You need to set the cookie)

## register
* 0: IP is locked out of system
* 1: Email / Username / Password invalid
* 2: Email already in use
* 3: Username already in use
* 4: Registration successful (Also returns $return['email'] the email address the activation was sent to)

## activate
* 0: IP is locked out of system
* 1: Activation key is invalid
* 2: Activation key is incorrect
* 3: Account is already activated
* 4: Activation key has expired
* 5: Activation successful

## requestReset
* 0: IP is locked out of system
* 1: Email is invalid
* 2: Email is incorrect
* 3: A reset request already exists (Wait 24h for it to expire)
* 4: Reset request successfully sent to email

## isResetValid
* 0: IP is locked out of system
* 1: Reset key is invalid
* 2: Reset key is incorrect
* 3: Reset key has expired
* 4: Reset key is valid (Also returns $return['uid'] the owner of reset key)

## resetPass
* 0: IP is locked out of system
* 1: Password is invalid
* 2: Reset Key is invalid / incorrect / expired
* 3: Reset key owner doesn't exist (Error that should never occur)
* 4: New password matches previous password
* 5: Password reset successfully

## resendActivation
* 0: IP is locked out of system
* 1: Email is invalid
* 2: Email is incorrect
* 3: Account is already activated
* 4: Activation request already exists (Wait 24h for it to expire)
* 5: Activation request successfully sent to email

## changePassword
* 0: IP is locked out of system
* 1: Current / New Password is invalid
* 2: UID doesn't exist (Error that should never occur)
* 3: New password matches current password
* 4: Current password is incorrect
* 5: Password successfully changed

## changeEmail
* 0: IP is locked out of system
* 1: Email / Password is invalid
* 2: UID doesn't exist (Error that should never occur)
* 3: Password is incorrect
* 4: New email address matches current email address
* 5: Email successfully changed