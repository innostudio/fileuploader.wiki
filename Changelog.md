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

### v1.2
- Added Popup feature. Now you can open a popup for each item (click on the thumbnail).
  - Popup preview for photo, video and audio files
  - `thumbnails.item` and `thumbnails.item2` the line was changed to `<div class="column-thumbnail">${image}<span class="fileuploader-action-popup"></span></div>`
  - added `thumbnails.popup` option
  - added `thumbnails._selectors.popup` and `thumbnails._selectors.popup_open` option
  - `item.popup.open` method is available. After calling this function, the following values are available:
  - `item.popup.html` - Popup HTML element
  - `item.popup.close()` - Popup close method
- Added Reader feature. Now you can read each type of file
  - `item.reader.read(callback)` method is now available. After calling this function, the following values are available:
  - `iteam.reader.node` - img, video and audio HTML node
  - `item.reader.src` - file reader result
  - `item.reader.duration` - video and audio duration
  - `item.reader.duration2` - video and audio formatted duration
  - `item.reader.width` - img and video width
  - `item.reader.height` - img and video height
  - `item.reader.frame` - video thumbnail
- Improved captions for multilangual templates.
  - added `captions.close`
  - added `captions.download`
  - added `captions.remove` 
- The `thumbnails.item` and `thumbnails.item2` were some words like Download and Remove replaced with `${captions.download}` and `${captions.remove}`
- Classname `fileupload-no-thumbnail` was renamed to `fileuploader-no-thumbnail`
- Item thumbnail (canvas or img) are now aligned to the center of parent
- Improved Ajax progress handling. Now the progressbar will stay to 99% until the success callback will come.
- `item.renderImage(src)` - now you can send a custom image src to render the thumbnail
- Fixed iPhone issue: "File with the name image.jpg is already selected."
- Improvements and fixes