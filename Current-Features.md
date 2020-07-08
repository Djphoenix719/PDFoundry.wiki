The following is a list of features that are currently implemented in PDFoundry.

If you would like to request a new feature, please use the [issue tracker: feature request template](https://github.com/Djphoenix719/PDFoundry/issues/new?assignees=&labels=enhancement&template=feature_request.md&title=)

If you would like to report a bug, please use the [issue tracker: bug report template](https://github.com/Djphoenix719/PDFoundry/issues/new?assignees=&labels=bug&template=bug_report.md&title=%5BBUG%5D+)


***

### Version 0.3.0
INCLUDES BREAKING API CHANGES
- (0.3.0) The library is now installed with an install script. This cuts the install time down to seconds.
- (0.3.0) PDFs are now able to be cached. Subsequent loads use the cache instead of re-fetching the PDF.
- (0.3.0) PDFs can now be pre-loaded by the GM. All online players will download and cache the PDF immediately.
- (0.3.0) Each user now has a 'PDF Cache Size' configurable in the system settings.
  - (0.3.0) After exceeding the cache size, PDFs will be un-cached in inverse order of most recently accessed (oldest gets removed first).
- (0.3.0) There is now a button to 'Show to Players' (for the GM) and 'Show to GM' (for the players).
  - (0.3.0) These buttons open the PDF to the page being viewed for their respective players.
- (0.3.0) There is now [WIP documentation](https://djphoenix719.github.io/PDFoundry/classes/pdfoundryapi.html) hosted on GitHub.

***

### Version 0.2.0
- (0.2.0) PDFs are definable by creating a 'PDFoundry_PDF' item
  - (0.2.0) These items have permissions like all other items
  - (0.2.0) These items are exportable and importable like all other items
  - (0.2.0) You can right click on a valid PDF to open it
- (0.2.0) Displayed text is localized (translators needed!)
- (0.2.0) A WIP manual is displayed when a user first loads PDFoundry

***

### Version 0.1.0
- (0.1.0) PDFs are loaded from the server
- (0.1.0) PDFs can be opened to an arbitrary page
- (0.1.0) PDFs cannot be downloaded from the viewer (on purpose)
- ~~(0.1.0) PDF locations are definable by the user using a placeholder system~~
  - Removed in 0.2.0

***

Also see the [road-map](https://github.com/Djphoenix719/PDFoundry/projects/1#column-9772243) for a list of planned features