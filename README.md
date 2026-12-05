# Entra ID Help Desk Lab

A practice lab using Microsoft Entra ID Free with test users.

## What I did
- Created test users and security groups (IT, HR, Finance)
- Confirmed security defaults and registered Microsoft Authenticator
- Assigned the Helpdesk Administrator role and tested its limits
- Onboarded a new user and added her to the HR group
- Reset user passwords
- Managed group membership for HR
- Offboarded a user: disabled the account and confirmed group memberships were at zero
- Required a user to re-register MFA (lost phone scenario)
- Handled a department transfer and checked group membership

## Screenshots
### Setup
![Tenant](screenshots/01-tenant-overview.png)
![Users](screenshots/02-all-users.png)
![Groups](screenshots/03-all-groups.png)
![Group members](screenshots/04-group-members.png)

### Security and roles
![Security defaults](screenshots/05-security-defaults.png)
![User sign-in](screenshots/06-user-signin.png)
![MFA](screenshots/07-mfa-registered.png)
![Helpdesk role](screenshots/08-helpdesk-role.png)
![Helpdesk reset](screenshots/09-helpdesk-reset-success.png)
![Restricted action](screenshots/10-helpdesk-restricted.png)

### Support tickets
![New hire](screenshots/11-new-hire.png)
![Password reset](screenshots/12-password-reset.png)
![MFA re-registration](screenshots/13-mfa-reregister.png)
![Department transfer](screenshots/14a-department-transfer.png)
![Group membership](screenshots/14b-transfer-groups.png)
![Disabled account](screenshots/15-account-disabled.png)
![Blocked sign-in](screenshots/16-disabled-signin-fail.png)

## What I learned
A Helpdesk Administrator can reset passwords for non-admin users, but the option to create new users was unavailable. This showed me how least privilege works.