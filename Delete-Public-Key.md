This command deletes the selected public key from the key store. Public keys can only be deleted, when the secret key is deleted.

Used GnuPG command:

`gpg --homedir <path> --batch --yes --delete-keys <fingerprint>`