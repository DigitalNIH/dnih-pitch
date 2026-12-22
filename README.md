# digital NIH investor pitch

A password-protected static copy of the digital NIH investor page, with its data room.

Everything here is encrypted: the page, the team photos, the logos and every data-room page (the files in `d/`). The encryption is AES-256-GCM, and the key is unlocked from the password with PBKDF2-SHA256 at 600,000 iterations. Visitors see only the password screen until they enter the password. After that, the page opens without asking again in that browser tab.

The password is not stored anywhere in this repository. Don't add it to this file, to commit messages or to issues.

## Publish on GitHub Pages

1. Create a new repository on GitHub. On a free account it must be public for Pages to work. That's fine, because the files can't be read without the password.
2. Upload the contents of this folder to the repository root, including the hidden `.nojekyll` file. Either:
   - on github.com, use **Add file → Upload files** and drag everything in; or
   - from a terminal:
     ```
     git init -b main
     git add .
     git commit -m "digital NIH investor pitch"
     git remote add origin https://github.com/<you>/<repo>.git
     git push -u origin main
     ```
3. Go to **Settings → Pages**. Under "Build and deployment", choose **Deploy from a branch**, then branch **main** and folder **/ (root)**, and save.
4. After a minute or two the address appears at the top of that page, for example `https://<you>.github.io/<repo>/`.

## Good to know

- The encrypted files are public, so anyone can download them and try passwords offline. A short password can be guessed that way. A longer passphrase, such as four random words, is much safer.
- Anyone who has the password can open the page and pass the password on. To change the password, rebuild the folder with the new password and push it again. Anyone who saved a copy earlier can still open that copy with the old password.
- The page doesn't update itself. When the digital NIH page changes, rebuild the folder and push the new files.
- The page carries `noindex` and the site has a `robots.txt`, so search engines are asked not to list it.
