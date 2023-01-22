using command line utility that access Bluetooth cause permission prompt:

<img width="253" alt="image" src="https://user-images.githubusercontent.com/59230/213904488-756a06c3-bb1f-432e-8a4d-15ab52ddbeef.png">

which is made on behalf of app that launches the utility, in this case Terminal.

While this works for user, it becomes hard for Continuous Integration worker process.

On the CI the dialog will appear on behalf of the parent process, for example NodeJS. And since there are multiple workers each of them will need permissions granted separately because GitHub action workers use each own NodeJS installation.