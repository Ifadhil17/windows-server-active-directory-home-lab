# Account Lockout Policy

## Objective
Configure an Active Directory account lockout policy to protect domain accounts against repeated incorrect password attempts.

## Lab Environment
- Windows Server 2022
- Windows 11 client
- Active Directory domain: `company.local`

## Policy Configuration
Configured the Default Domain Policy with the following settings:

- Account lockout threshold: 5 invalid attempts
- Account lockout duration: 15 minutes
- Reset account lockout counter after: 15 minutes

## Testing
- Signed in to the Windows 11 client using a domain account.
- Entered an incorrect password repeatedly.
- Confirmed the account became locked in Active Directory Users and Computers.
- Unlocked the account through Active Directory.
- Successfully signed in again.

## Skills Demonstrated
- Group Policy Management
- Account security configuration
- Active Directory user management
- Account lockout troubleshooting
- Password authentication testing

## Outcome
Successfully configured and tested an account lockout policy to help protect domain accounts from repeated incorrect password attempts.
