If you already installed version 0.1.0, see the [upgrade guide](https://github.com/Djphoenix719/PDFoundry/wiki/Upgrade-Guide:-0.1.0-to-0.2.0)

> Note that PDFoundry is still in pre-release status. You are welcome to use it now or contribute to it's completion. Feedback on all aspects of PDFoundry is greatly appreciated through the issues page.

Sadly for a number of reasons, you must manually add PDFoundry to your system. Once Foundry VTT allows for modules to define data templates and systems to depend on modules, you will no longer be required to manually import PDFoundry.

A discussion on the need for these features for complete operation of PDFoundry can be found [here](https://github.com/Djphoenix719/PDFoundry/wiki/Why-is-manual-installation-needed%3F).

> This is a one time setup, and future updates of PDFoundry will be as simple as overwriting the `pdfoundry-dist` folder copied in step 1 **(unless otherwise noted)**.

***

There is relatively little you must do to integrate PDFoundry with your system (total time is estimated to be about 15 minutes). Most 'work' you'll do is copying and pasting!

## 1. Import the `pdfoundry-dist` folder into your system
You must also add a reference to `pdfoundry-dist/bundle.js` to your `system.json`.

You don't have to register the stylesheet since version 0.2.0, it gets injected into the page (so there's one less thing for you to worry about).

Your `system.json` file should look something like this...

```
    ...
    "esmodules": [
        ...,
        "pdfoundry-dist/bundle.js"
    ]
    ...
```
> I recommend cloning the repository locally, and creating a symbolic link to the `pdfoundry-dist` folder in your system path, so you can easily update by pulling PDFoundry then pushing your system.

## 2. Add PDFoundry's types to your `template.json`
```
{
    "Item": {
        "types": [
            ...,
            "PDFoundry_PDF"
        ],
        ...,
        "PDFoundry_PDF": {
            "url": "",
            "code": "",
            "offset": 0,
            "cache": false
        }
    }
}
```

## 3. Register your system with the API in the `setup` hook

This is how PDFoundry knows where on the file system that it will exist. Just pass it your system name. For example, if you wanted to setup PDFoundry for the [Simple Worldbuilding System](https://gitlab.com/foundrynet/worldbuilding), you would do the following.

```javascript
Hooks.once('setup', function () {
    ui.PDfoundry.registerSystem('worldbuilding');
});
```

## 4. Open a PDF with a single line of code
```javascript
// Open a PDF to the first page
ui.PDFoundry.open('EX1');
// Or open a PDF to a specific page
ui.PDFoundry.open('EX2', 189);

// You can also open arbitrary URLs as a PDF; These must be an absolute URL
ui.PDFoundry.openURL('ABSOLUTE_URL_HERE');
// As above, you can open a URL as a PDF to a specific page.
ui.PDFoundry.openURL('ABSOLUTE_URL_HERE', 32);
```
> ⚠️ **Cross domain URLs are blocked to prevent abuse.**

You might also wish to bind an event handler to an item sheet that opens a source PDF to a specified page when a button is clicked, for example. This is the primary use case of opening PDFs (users can use the items directory at will with no work on your end). You can do something like the following.

```javascript
// PDFoundry source link support
Hooks.on('renderItemSheet', (app, html) => {
    // Bind the handler to whatever you what to open the PDF
    html.find('#open-pdf').on('click', (event) => {

        // Get the value of the field that dictates what pdf to open
        const sourceVal = html.find('#source-input').val().trim();

        // If the field is empty, don't open the PDF to avoid console errors
        if (sourceVal === '') {
            return;
        }

        // Split the source field into a "book code" and "page number"
        const [pdfCode, page] = sourceVal.split(' ');

        // Call the API to open the PDF to the requested page
        ui.PDFoundry.open(pdfCode, page);
    });
});
```

### Further Reading
[User Manual](https://github.com/Djphoenix719/PDFoundry/wiki/User-Manual)