# ansible-role-user

## Deployment notes

Passwordless sudo now requires `grant_passwordless_sudo: true`. Disabling it does not remove existing sudoers entries. Review existing grants manually. Set create_user to false for a pre-provisioned account.
