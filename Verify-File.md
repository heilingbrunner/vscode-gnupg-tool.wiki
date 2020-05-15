This command verifies a file. The verifying result will be displayed.

Used GnuPG command:

`gpg --homedir <path> --batch --yes --verify <filename>`

Example 1:

__Detach-Sign__:

- Select the signature file: `Message.txt.sig`
- Right click file, select `Verify File`
- Document: `Message.txt`. This file must be present !
- Verifying result will be displayed

![](https://github.com/heilingbrunner/vscode-gnupg-tool/wiki/images/Verify-Detach-sign-1.png)

Example 2:

__Clear-Sign__:

- Signature file: `Message.txt.asc`
- Right click file, select `Verify File`
- Verifying result will be displayed

![](https://github.com/heilingbrunner/vscode-gnupg-tool/wiki/images/Verify-Clear-sign-1.png)
