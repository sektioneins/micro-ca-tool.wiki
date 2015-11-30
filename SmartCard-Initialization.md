## First, a few useful facts

* The Nitrokey Pro, Crypto Stick and similar OpenPGP-Card hardware comes with three key slots for signing - encryption and authentication - with public/private key pair and optional certificate each.
* A public RSA key can be derived from the private key. When writing a private key to a smart card, the corresponding public key will be available automatically.
* On-card key generation with Nitrokey Pro takes approx. 4 minutes for RSA/4096 and 30 seconds for RSA/2048.
* RSA public/private key pairs are interchangeable between SSH, GnuPG and X.509. This also means, that the same key pair can be used for all three methods.

## Key sizes?

The card is programmed for a specific key size for each slot. This can be changed easily:
```
gpg2 --card-edit
admin
generate
... answer questions about key sizes, then interrupt <Ctrl-C>
```

If you want to use GnuPG and generate all keys on card without backup, just continue the process without interrupting. Note: The "Make off-card backup of encryption key" option creates a backup file for the first key only, not the other two keys.

## Backup needed?

You have two options:
* **Option 1:** Key backup may come in handy, e.g. for email encryption, otherwise encrypted emails will be lost if the hardware token is unavailable/broken/lost. **Keys should be generated off-card** and copied onto the card later. Key material should be kept offline and stored securely on encrypted storage.
* **Option 2:** No backup is needed, e.g. for SSH, VPN or Website-Login. If the hardware token happend to be unavailable, you can always regenerate a new key and reconfigure your servers. In this case, **keys should be generated on-card**.

## Copy GPG key to card
tbd.

## Generate all keys on card by creating a new GnuPG key
tbd.

## Generate some keys on card
tbd.

## Create CSR with card and store certificate on card
tbd.

## Troubleshooting

### OSX: Card is unavailable/not working/busy/...

It is very likely, that `scdaemon` is blocking card access. It is safe to try
```
killall -9 scdaemon
```
The daemon will be restarted automatically by gpg-agent on demand.

