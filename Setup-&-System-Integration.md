> Note that PDFoundry is still in pre-release status. You are welcome to use it now or contribute to it's completion. Feedback on all aspects of PDFoundry is greatly appreciated through the issues page.

Sadly for a number of reasons, you must manually add PDFoundry to your system. Once Foundry VTT allows for modules to define data templates and systems to depend on modules, you will no longer be required to manually import PDFoundry.

A discussion on the need for these features for complete operation of PDFoundry can be found [here](https://github.com/Djphoenix719/PDFoundry/wiki/Why-is-manual-installation-needed%3F).

Maintaining manual install instructions has become cumbersome; if for some reason you cannot use the install script fill out a [issue report](https://github.com/Djphoenix719/PDFoundry/issues/new?assignees=&labels=bug&template=bug_report.md&title=%5BBUG%5D+).

***

Installing PDFoundry is _incredibly_ easy (a few seconds if not a few minutes). The only thing you require is NodeJS installed on your computer (you probably already have it!).

Copy the `pdfoundry-dist` folder into your root system folder (the one that contains `system.json` and `template.json`), then navigate to your root system directory in command prompt, bash, or an equivalent. Run the following install script via NodeJS.

```
node pdfoundry-dist\scripts\install.js
```

That's it.

> **When a new version is released, simply repeat the above steps.**

### Further Reading
[User Manual](https://github.com/Djphoenix719/PDFoundry/wiki/User-Manual)

[API Documentation](https://djphoenix719.github.io/PDFoundry/classes/pdfoundryapi.html) (for things like source links on item sheets)