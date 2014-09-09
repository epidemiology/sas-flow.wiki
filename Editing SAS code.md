There are massive time-saving benefits from using [Sublime Text](http://www.sublimetext.com/) to edit SAS code rather than the built-in SAS editor. `sas-flow` is build specifically for use with Sublime Text, which is a cross-platform general purpose text editing application (i.e. Notepad on steroids).

![Screen shot of Sublime Text](subl1.png)

The power of Sublime Text is best shown by example. Let's say you need to recode `'N/A'` to `' '` (missing) for a bunch of variables. Starting by copying the variable names from the first row of an Excel file, you can do the following in Sublime Text (playback is in real time):

![Animation showing multiple cursors in Sublime Text](subl_modifiers.gif)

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

You will need [this Sublime Text syntax bundle](sas.tmbundle.zip) to properly display SAS files (install by opening Sublime Text, going to Sublime Text > Preferences > Browse Packages..., and unzipping `sas.tmbundle.zip` in the folder that opens.).

If you are using a Mac, you will also need to install `sasmono.ttf` (the SAS display font) on your Mac. You can [download the font from here](http://www.sas.com/techsup/download/pc/sas9fonts.zip.txt) (remove the `.txt` extension on the file that downloads and unzip; double-click `sasmono.ttf` to install it).

### Running SAS code from Sublime Text

(This assumes you are running Windows as a guest in VirtualBox with either Mac OS or Linux as the host.)

1. First, figure out what your virtual machine is called. With SAS running, open up Terminal.app on Mac OS and run `VBoxManage list runningvms`. You should see the name of your VM in quotes followed by a [uuid](http://en.wikipedia.org/wiki/Universally_unique_identifier).

2. Then, open up Sublime Text in your host OS and go to Tools > Build System > New Build System. Replace the default with the following, replacing `YOUR VM NAME HERE` with the name of your VM, and save the file in Sublime. This sends the `F3` key to the VM, which is the SAS keyboard shortcut for running the code in an active editor window.

```json
{
  "shell_cmd": "VBoxManage controlvm \"YOUR VM NAME HERE\" keyboardputscancode 3d bd"
}
```

3. Finally, open up SAS and open `master.sas` (this assumes you have already set up and ran `bootstrap.sas`). Leave the cursor in the SAS Editor window where `master.sas` is open. It's crucial that the focus remains on this editor window for this system to work.

4. Switch back to Sublime Text and make sure the new build system you just set up is checked under Tools > Build System. Then open `analysis.sas`, add some SAS code and press `cmd-b`. This should trigger SAS to run `master.sas` in the background. You should be able to change your SAS code and run it again without needing to switch to your Windows VM.

If you are annoyed by SAS creating lots of images in the `sas/out/images` folder, you can change your build command to delete this folder every time you run the build command. Note that this is a __dangerous command__ because it uses `rm -rf` (delete everything without asking). If this is misconfigured, it could result in data loss. __Proceed at your own risk.__

Here's that scary build command:
```json
{
  "shell_cmd": "rm -rf out/images; mkdir out/images; VBoxManage controlvm \"YOUR VM NAME HERE\" keyboardputscancode 3d bd"
}
```
