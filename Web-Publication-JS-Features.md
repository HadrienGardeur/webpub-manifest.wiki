In addition to the Web Publication Manifest, a standard JS library could be used across the Web whenever a Web Publication is published.

This Web Publication JS could provide several enhancements to these publications:

1. **Offline Support:** the JS would extract the list of resources in both `spine` and `resources` and precache them when the Service Worker is installed.
2. **Navigation:** in order to navigate between spine items, the JS could provide additional navigation for the publication (next, previous, ToC). We would need to find a way to balance things out between navigation embedded in the publication itself (for instance using `<nav>` in HTML) and navigation provided by the manifest. Ideally, the browser would provide APIs to customize the reading experience.
3. **Last Reading Position:** while reading a publication, it's useful to remember the last reading position. This way, the next time that the publication is opened, the JS could redirect the user to that position (or at least to the right resource at a minimum).
4. **Package the Publication:** the JS itself could also be responsible for packaging the publication and providing the package as an output.
5. **Reader Mode**: we could also trigger the browser's reader mode (if available) or mimic a reader mode (make the text comfortable to read, provide the ability to switch between different fonts, night mode and adapt the size of the font).
6. **Paginated View:** paginating content is often tricky, but it's a frequent request from both users and authors/publishers. We could either trigger this behavior using APIs exposed by the browser or by paginating the content ourselves and adding controls on top of it to navigate between pages.
7. **Add Metadata:** the manifest contains many useful metadata about the publication that could be injected directly as JSON-LD in a page. This should probably be limited to the first document in the spine.
8. **Web App Manifest:** we could also use a Service Worker to generate and serve a Web App Manifest created based on information extracted from the Web Publication Manifest.

This list is not exhaustive of course, and ideally, everything should be configurable (not all features need to be active for every publication out there) and only triggered when the browser can't/won't handle things on its own.