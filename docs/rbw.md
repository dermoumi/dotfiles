# rbw (Arch and macOS workstations)

rbw is the Bitwarden client and SSH agent. The workstation variant installs the
[rbw-ng](https://github.com/TimotheFCN/rbw-ng) fork as `/usr/local/bin/rbw`.

If `rbw login` keeps rejecting the password, check `rbw config show`: a wrong
`base_url` or `email` fails the same way. `rbw purge` clears the local cache.

To upgrade, set `rbw_ng_version` and `rbw_ng_sha256` in
`ansible/roles/desktop/defaults/main.yml` from the release's `.sha256` files,
then re-run `./setup.sh workstation`.

## Arch

The role enables `rbw-unlock.service` with lingering, so it unlocks at boot from a
TPM-sealed master password. Log in and seal the password once per machine:

```bash
rbw config set base_url https://vault.home.dermoumi.com
rbw config set email <vaultwarden email>
rbw login && rbw sync

systemd-ask-password -n "Bitwarden master password:" \
  | systemd-creds --user encrypt --with-key=host+tpm2 --name=rbw-master - ~/.config/rbw/master.cred
chmod 600 ~/.config/rbw/master.cred
systemctl --user restart rbw-unlock
rbw unlocked && ssh-add -l
```

After a master password change, re-run the `systemd-creds` step.

Don't run `rbw ssh-agent install`: it adds a second service, which doesn't
unlock at boot.

## macOS

Log in once, then re-run setup: it installs rbw's launchd service and points
`SSH_AUTH_SOCK` at it. Until then, the Bitwarden app's agent stays in use.

```bash
rbw config set base_url https://vault.home.dermoumi.com
rbw config set email <vaultwarden email>
rbw login && rbw sync
./setup.sh workstation
```

In a new terminal, `rbw ssh-agent status` and `ssh-add -l` should show rbw's
agent and the vault's keys. Then turn off the SSH agent in the Bitwarden app.

Run setup from the Mac's own desktop, not over SSH: launchd needs the graphical
session. If the service step failed, log out and back in to load it.

Touch ID unlocks the vault, but each reboot or upgrade asks for the master
password once. `rbw config set ssh_confirm true` also asks before each signature.
