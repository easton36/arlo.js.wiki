## Constructor
### constructor(config)
 - `config` - An object containing your arlo account information.
   - `username` - Your Arlo username. Usually your account Email.
   - `password` - Your Arlo account password.
   - `twoFactorType` - What type of two factor authentication your Arlo account uses. Set to either `SMS` or `EMAIL`. Set to `false` if your account does not have 2FA. 

## Methods

### login()
This function will prompt you to enter your 2FA code in the terminal.

### logout()
