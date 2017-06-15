### v1.0
- Initial commit

### v1.0.0.2
- Fixed Safari issue ([#2](https://github.com/innostudio/fileuploader/issues/2))

### v1.0.0.3
- Fixed <!DOCTYPE> tag in all HTML documents
- Fixed img styles for thumbnails example

### v1.0.0.4
- Removed some commas in js script
- Added Drag&Drop feature in Chrome also for non-upload inputs

### v1.0.0.5
- Colored icon in the Drag&drop example
- Fixed validator issue for AddMore option ([#10](https://github.com/innostudio/fileuploader/issues/10))
- Fixed Clipboardpaste name issue
- Added id key for file data (id is a timestamp that can be used in the templates)
- Improved onListInput callback (now you don't need to create the list, it comes as a function property. Return the list to get the changes)
- updateFileList in Api functions (trigger file list updating)
- uploadStart in Api functions (trigger file uploading for all files synchron/asynchron)