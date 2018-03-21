# Browser Integration
uGet Integration extension replaces the default download manager with uGet Download Manager. All you need to do is simply clicking on download links. You can also right click on links and download with uGet even if the extension is temporarily disabled.
![uGet interrupting download](https://github.com/ugetdm/uget-integrator/raw/document/screenshots/interrupt_downloads.gif)

# Skip uGet
If you prefer to download something in the browser itself, you can disable interruption by pressing <kbd>CTRL</kbd>+<kbd>Shift</kbd>+<kbd>U</kbd> or by disabling the extension using its popup dialog.
![Pause uGet extension](https://github.com/ugetdm/uget-integrator/raw/document/screenshots/pause_extension.gif)

# Download Youtube Videos
Right-click on a Youtube page and select `uGet Integration` --> `Download media with uGet`
![Pause uGet extension](https://github.com/ugetdm/uget-integrator/raw/document/screenshots/download_youtube.gif)

**Disclaimer:**
uGet respects the YouTube Policies so depending on the individual settings of a video it may not be possible to download video from YouTube. The vast majority of videos will be available for use in uGet. The reason this was done instead of using something youtube-dl is that this method allows uGet for Android to also download YouTube videos as well as not have to worry about the ever-changing APIs of YouTube that consistently breaks alternative methods of downloading.

# Filter URLs
uGet extension allows you to filter downloads based on file size, file type, and keywords.

For example, you can skip `ISO` files as shown below:
![Skip filetypes](https://github.com/ugetdm/uget-integrator/raw/document/screenshots/skip_file_type.gif)

Also, you can skip URLs containing a specific keyword:
![Skip URLs with keywords](https://github.com/ugetdm/uget-integrator/raw/document/screenshots/skip_keywords.gif)

# Batch Download
Sometimes, you may need to download more than one files from a web page. uGet handles the batch download and lets you filter URLs based on their host or file type.
![Pause uGet extension](https://github.com/ugetdm/uget-integrator/raw/document/screenshots/download_all_links.gif)

# Download Videos (Experimental)
Please note that this feature is still under development. Therefore it may not support famous video hosting services.
To check whether uGet can download media(audio/video) from a page, right click on the page and see whether `Download media with uGet` option is active. If it is active, go ahead and download. If there are more than one media, uGet will treat them as a batch download.
![Skip filetypes](https://github.com/ugetdm/uget-integrator/raw/document/screenshots/download_video.gif)