# Make firefox pretty again

## Installation

* clone the repo
  * `git clone git@github.com:shiocd/firefox-deuglify.git`
* symlink the chrome directory into firefox profile dir, typically `~/.mozilla/firefox/*.default`
  * `cd firefox-deuglify`
  * `ln -rs chrome ~/.mozilla/firefox/*.default/`
* go to URL `about:config`
  * search for key: `toolkit.legacyUserProfileCustomizations.stylesheets`
  * if the value says *false*, double click on the same line to toggle it *true*
* restart firefox

## Before
![Before](https://github.com/user-attachments/assets/883cdd37-5c27-4c93-b071-75d4d8641698)

## After
![After](https://github.com/user-attachments/assets/7b246da6-53c1-47be-a72f-a895b74bfc5c)

