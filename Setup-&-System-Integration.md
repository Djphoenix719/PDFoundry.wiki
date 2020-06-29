> Note that PDFoundry is still in pre-release status. You are welcome to use it now or contribute to it's completion. Feedback on all aspects of PDFoundry is greatly appreciated through the issues page.

Sadly for a number of reasons, you must manually add PDFoundry to your system. Once Foundry VTT allows for modules to define data templates and systems to depend on modules, you will no longer be required to manually import PDFoundry.

A discussion on the need for these features for complete operation of PDFoundry can be found [here](https://github.com/Djphoenix719/PDFoundry/wiki/Why-is-manual-installation-needed%3F).

> This is a one time setup, and future updates of PDFoundry will be as simple as overwriting the `pdfoundry-dist` folder copied in step 1 **(unless otherwise noted)**.

***

There is relatively little you must do to integrate PDFoundry with your system (total time is estimated to be about twenty to thirty minutes).

## 1. Import the `pdfoundry-dist` folder into your system
You must also add a reference to `pdfoundry-dist/bundle.js` and `pdfoundry-dist/bundle.css` to your `system.json`.

Your `system.json` file should look something like this...

```
    ...
    "esmodules": [
        ...,
        "pdfoundry-dist/bundle.js"
    ],
    "styles": [
        ...,
        "pdfoundry-dist/bundle.css"
    ],
    ...
```
> I recommend cloning the repository locally, and creating a symbolic link to the `pdfoundry-dist` folder in your system path, so you can easily update by pulling PDFoundry then pushing your system.

## 2. Define one or more PDF Manifests and register them with PDFoundry
> PDF Manifests are used for defining the PDFs supported by the system and allowing the user to specify paths of individual PDF files. PDFs-as-entities will be added in the future, at which point a PDF manifest will not be required, and users will be able to define any number of PDFs they wish, as well as open PDFs without links. See the [roadmap on the development board](https://github.com/Djphoenix719/PDFoundry/projects/1#column-9772243) for a list of planned features.

Defining a manifest is a simple JSON file. You can define multiple manifests, and each will get it's own separate settings menu (found in the settings sidebar). This may be convenient to keep things organized, or you may find it superfluous and decide to use a single manifest.

Here's a sample manifest for the core D&D 5E rule books.
```json
{
    "name": "Core Rulebooks",
    "id": "d&d-5e-core-rulebooks",
    "pdfs": [
        { "name": "Player's Handbook", "code": "PHB" },
        { "name": "Dungeon Master's Guide", "code": "DMG" },
        { "name": "Monster Manual", "code": "MM" },
        { "name": "Volo's Guide to Monsters", "code": "VGM" },
        { "name": "Xanathar's Guide to Everything", "code": "XGE" },
        { "name": "Mordenkainen's Tome of Foes", "code": "MTF" },
    ]
}
```
The top level name field determines the name of the manifest that will be shown to the user. The top level id field is used internally to save the user settings, and you may use any UNIQUE id you want.

There are two supported fields for each PDF element.
"code" is a UNIQUE short handle used to signify to PDFoundry which PDF should be opened.
"name" is the long form name used to signify to user's the exact name of the book.

## 3. Register the manifest(s) in the `ready` hook

Note that you interact with PDFoundry through `ui.PDFoundry`. The first argument to register should be the name of the folder in the `systems` directory. For example, it is 'dnd5e' for the above manifest.

```javascript
Hooks.once('ready', async function () {
    await ui.PDFoundry.register('dnd5e', 'systems/dnd5e/5e-rulebooks.json');
    await ui.PDFoundry.register('dnd5e', 'systems/dnd5e/5e-adventures.json');
    await ui.PDFoundry.register('dnd5e', 'systems/dnd5e/5e-unearthed_arcana.json');
    await ui.PDFoundry.register('dnd5e', 'systems/dnd5e/5e-3rd-party.json');
    ...
});
```

## 4. Open a PDF with a single line of code
```javascript
// Open a PDF to the first page
ui.PDFoundry.open('PHB');
// Or open a PDF to a specific page
ui.PDFoundry.open('DMG', 189);

// You can also open arbitrary URLs as a PDF; These must be an absolute URL
ui.PDFoundry.openURL('ABSOLUTE_URL_HERE');
// As above, you can open a URL as a PDF to a specific page.
ui.PDFoundry.openURL('ABSOLUTE_URL_HERE', 32);
```
> ⚠️ **Cross domain URLs are blocked to prevent abuse.**

You might also wish to bind an event handler to an item sheet that opens a source PDF to a specified page when a button is clicked, for example. You can do something like the following.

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