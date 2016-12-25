# JDownloader

You need to activate the **Event Scripter** extension and add the following two scripts:

### Cain after download finished (without extraction)
**Trigger:** A Download stopped

```javascript
var notArchive = link.getArchive() == null;
var packageFinished = link.getPackage().isFinished();

var folder = link.getPackage().getDownloadFolder();
var name = link.getPackage().getName();

if (notArchive && packageFinished) {
    callAsync(function(exitCode, stdOut, errOut) {}, "cain", "run", "--path", folder);
}
```

### Cain after extaction
**Trigger:** Archive extraction finished

```javascript
var packageFinished = archive.getDownloadLinks()[0].getPackage().isFinished();

var folder = archive.getDownloadLinks()[0].getPackage().getDownloadFolder();
var name = archive.getDownloadLinks()[0].getPackage().getName();

if (packageFinished) {
    callAsync(function(exitCode, stdOut, errOut) {}, "cain", "run", "--path", folder);
}
```

Should look like this afterwards:
![Img](https://files.atrox.me/selif/cain-jd.png)

# Your favorite client seems to be missing?
If your client is missing, please open a [issue](https://github.com/Atrox/cain/issues).