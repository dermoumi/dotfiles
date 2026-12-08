# rbw (Arch workstation)

rbw is the Bitwarden client and SSH agent. The workstation variant installs it
and enables `rbw-agent.service` with lingering, so it unlocks at boot from a
TPM-sealed master password. Log in and seal the password once per machine:

```bash
rbw config set base_url https://vault.home.dermoumi.com
rbw config set email <vaultwarden email>
rbw login && rbw sync

systemd-ask-password -n "Bitwarden master password:" \
  | systemd-creds --user encrypt --with-key=host+tpm2 --name=rbw-master - ~/.config/rbw/master.cred
chmod 600 ~/.config/rbw/master.cred
systemctl --user restart rbw-agent
rbw unlocked && ssh-add -l
```

If `rbw login` keeps rejecting the password, check `rbw config show`: a wrong
`base_url` or `email` fails the same way. `rbw purge` clears the local cache.
After a master password change, re-run the `systemd-creds` step.
