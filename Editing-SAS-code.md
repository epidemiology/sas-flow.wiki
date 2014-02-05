There are massive time-saving benefits from using [Sublime Text](http://www.sublimetext.com/) to edit SAS code rather than the built-in SAS editor. `sas-flow` is build specifically for use with Sublime Text, which is a cross-platform general purpose text editing application (i.e. Notepad on steroids).

The power of Sublime Text is best shown by example. Let's say you need to recode `'N/A'` to `' '` (missing) for a bunch of variables. Starting by copying the variable names from the first row of an Excel file, you can do the following in Sublime Text (playback is in real time):

> GIF here

Extrapolating from this simple example, it should be apparent how much time Sublime Text could save you. Specifically, Sublime Text offers the following advantages over the SAS editor:

- Multiline cursor (seen above).
- Tabs for opening multiple files at once and a sidebar for navigating a project folder.
- Advanced find and replace functionality with [regular expression](https://en.wikipedia.org/wiki/Regular_expression) support.
- Automatic reloading of changed files.

A potential disadvantage of Sublime Text is that you cannot select and run a block of code as you can in the SAS editor. However, this is an [anti-pattern](https://en.wikipedia.org/wiki/Anti-pattern): it requires repetitive text selection and mouse usage that is inefficient. `sas-flow` provides an alternative way to selectively run code through splitting up analysis SAS code into multiple files and running them individually.

(It is possible to open `sas-flow` analysis SAS code directly in SAS and select-and-run in the SAS editor is usually done. This is useful for experimentation but is discouraged for serious coding in favor of Sublime Text.)

New Sublime Text users should watch [this free screencast series](http://net.tutsplus.com/articles/news/perfect-workflow-in-sublime-text-free-course/), especially the following lessons:

- [Installation and base settings](https://tutsplus.com/lesson/installation-and-base-settings/)
- [Multiple cursors and incremental search](https://tutsplus.com/lesson/multiple-cursors-and-incremental-search/)
- [Split windows](https://tutsplus.com/lesson/configuring-and-mastering-split-windows/)
- [Folder and file creation](https://tutsplus.com/lesson/lightning-fast-folder-and-file-creation/)
- If you are already familiar with regular expressions, the [regular expressions](https://tutsplus.com/lesson/regular-expressions-in-sublime/) screencast may be helpful.

You will need [this Sublime Text syntax bundle](TODO) to properly display SAS files ([see instructions](TODO)). If you are using a Mac, you will also need to install `sasmono.ttf` (the SAS display font) on your Mac. You can [download the font from here](http://www.sas.com/techsup/download/pc/sas9fonts.zip.txt) (remove the `.txt` extension on the file that downloads and unzip; double-click `sasmono.ttf` to install it).
