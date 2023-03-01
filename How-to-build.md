
- Install [GoLang](https://golang.org/dl/). Recommended version: 1.19.1


- First make a build. If you want to create a build without a console window, then remove `-ldflags "-H windowsgui"` from the command

```shell
go build -ldflags "-s -H windowsgui"
```

- Create a build of the installation package

```shell
go-msi make -msi EveryNasa.msi --version <version> -s wix
```

- Done