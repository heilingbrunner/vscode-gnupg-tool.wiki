This command deletes the selected public key from the key store. Public keys can only be deleted, when the secret key is deleted.

Used GnuPG command:

`gpg --homedir <path> --batch --yes --delete-keys <fingerprint>`

Example:

Step 1: Open command palette, select `Delete Public Key`

![](https://github.com/heilingbrunner/vscode-gnupg-tool/wiki/images/Command-Palette-1.png)

Step 2: Select the public key

![](https://github.com/heilingbrunner/vscode-gnupg-tool/wiki/images/Delete-Public-Key-1.png)