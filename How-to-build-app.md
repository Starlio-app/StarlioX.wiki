1. Install [GoLang](https://golang.org/dl/). Recommended version: 1.20.2.
2. Install [go-msi](https://github.com/mh-cbon/go-msi#chocolatey) & [WiX](https://github.com/wixtoolset/wix3/releases/tag/wix3112rtm).

#### ℹ️ **Note**
> I recommend installing the go-msi through Chocolatey.

3. To bypass restrictions, allow long paths. You can view it [here](https://answers.microsoft.com/en-us/windows/forum/all/how-to-extend-file-path-characters-maximum-limit/691ea463-2e15-452b-8426-8d372003504f).
4. You need to create an .exe file
```bash
go build -ldflags "-s -H windowsgui"
```
5. Finally, you can create an .msi file
```bash
go-msi make -msi EveryNASA.msi --version <version> -s wix -l NOTICE
```
