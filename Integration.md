# Integration With A FoundryVTT System

> Note that PDFoundry is still in pre-release status. You are welcome to use it now or contribute to it's completion.

There is relatively little you must do to integrate PDFoundry with your system.

1. Import the `pdfoundry-dist` folder into your system and add a reference to `bundle.js` and `bundle.css`. You can copy paste the below lines at your convience.

```json
    "esmodules": [
        "pdfoundry-dist/bundle.js"
    ],
    "styles": [
        "pdfoundry-dist/bundle.css"
    ]
```

2. For now you must define one or more PDF Manifests and register them with PDF Foundry.
- PDF Manifests are used for defining the PDFs supported by the system and allowing the user to specify paths of individual PDF files.
- PDFs-as-items will be added in the future, at which point a PDF manifest will not be required, and users will be able to define any number of PDFs they wish, as well as open PDFs without links. See the [roadmap on the development board](https://github.com/Djphoenix719/PDFoundry/projects/1#card-40833364) for a list of planned features.

Defining a manifest is a simple JSON file. You can define multiple manifests, and each will get it's own separate settings menu (found in the settings sidebar). This may be convenient to keep things organized, or you may find it superfluous and decide to use a single manifest.

Here's a sample manifest for the core D&D 5E rule books.
```json
{
    "name": "D&D 5th Edition",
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
Note you don't specify the URL or page offset for a PDF, this is specified by the user.

3. Register the manifest(s) in the `ready` hook. You interact with PDFoundry through `ui.PDFoundry`.
```javascript
Hooks.once('ready', async function () {
    await ui.PDFoundry.register('YOUR SYSTEM NAME', 'PATH TO YOUR MANIFEST FROM DATA');
    await ui.PDFoundry.register('YOUR SYSTEM NAME', 'PATH TO ADDITIONAL MANIFEST FROM DATA');
    await ui.PDFoundry.register('YOUR SYSTEM NAME', 'PATH TO ADDITIONAL MANIFEST FROM DATA');
});
```

4. Open a PDF.
```javascript
// Open a PDF to the first page
ui.PDFoundry.open('PHB');
// Or open a PDF to a specific page
ui.PDFoundry.open('DMG', 189);

// You can also open arbitrary URLs as a PDF; These must be an absolute URL
ui.PDFoundry.openURL('https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf');
```
or

You might wish to bind an event handler to an item sheet for example, in which case you can do something like the following.





