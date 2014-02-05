Let's say you want to create a new project called `cancer` using `sas-flow`. Here's what to do:

1. [Download](https://github.com/masnick/sas-flow/archive/master.zip) the `sas-flow` template and unzip. Rename the unzipped folder `cancer` and move it to an appropriate place on your computer.
2. Open Sublime Text and go to Project \> Add Folder To Project. Navigate to and select the `cancer` folder you just moved. You should have a window that looks like this:

  > subl1.png

3. Open `cancer/sas/bootstrap-example.sas` and modify the paths to reflect the absolute path to the `cancer` folder on your computer (e.g. \```c:\work\projects\cancer\```). Save this file as``cancer/sas/bootstrap.sas\`.

  If you are running SAS in a virtual machine, you'll need to share the `cancer` folder with your VM and use the path to the shared folder here. I would use `\\VBOXSRV\cancer\` on my VirtualBox VM.
4. Open `cancer/sas/bootstrap.sas` in SAS and run the entire file. (You have to do this once every time you re-launch SAS to load in the default paths.)
5. Open `cancer/sas/master.sas` in SAS. Running this file in SAS will run all the code in the project.
6. Open `cancer/sas/cleaning.sas` or `cancer/sas/analysis.sas` in Sublime Text. Write your code here, then hit _Run_ in SAS. The SAS log and output files will be saved in `cancer/sasout/` and can also be opened in Sublime Text.

  You can also open the `.html` file in `cancer/sasout/` in your web browser, which may be easier to read than the plaintext SAS output.
