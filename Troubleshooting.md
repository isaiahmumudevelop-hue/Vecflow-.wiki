
📦 Installation & NPM Errors

npm error code ETARGET or notarget

The Problem: You just published a new version (or are trying to install the latest) and NPM says it doesn't exist.
The Solution: NPM's global servers take 1 to 2 minutes to sync after a new version is published. Wait 60 seconds, then clear your cache and try again:

```bash
npm cache clean --force
npm install -g vecflow-isaiah@latest
```

EEXIST: file already exists

The Problem: You previously installed VecFlow manually (by copying the file to your bin folder), and NPM is trying to create the same shortcut.
The Solution: Remove the old file, then install via NPM:

```bash
rm $PREFIX/bin/vecflow
npm install -g vecflow-isaiah
```

---