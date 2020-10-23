# List of Content

 * [Setting up Kivy with PyCharm on Windows](https://github.com/kivy/kivy/wiki/Setting-Up-Kivy-with-various-popular-IDE's#setting-up-kivy-with-pycharm-on-windows)
 * [Setting up Kivy with PyCharm on OSX](https://github.com/kivy/kivy/wiki/Setting-Up-Kivy-with-various-popular-IDE's#setting-up-kivy-with-pycharm-on-osx)
 * [KV Lang Auto-completion and Highlighting](https://github.com/kivy/kivy/wiki/Setting-Up-Kivy-with-various-popular-IDE's#kv-lang-auto-completion-and-highlighting)
 * [Other IDE's](https://github.com/kivy/kivy/wiki/Setting-Up-Kivy-with-various-popular-IDE's#other-ides)

## Setting up Kivy with PyCharm on Windows
As of 1.9.1, Kivy now installs into your normal Python interpreter, so installation on Windows is really straightforward.
 1. [Install Kivy for Windows according to these instructions](http://kivy.org/docs/installation/installation-windows.html).
 1. Create/open your project in PyCharm

That's normally all that is required. If you have multiple Python interpreters, you may need to select the one that you installed Kivy into.
 1. File -> Settings -> Project -> Project Interpreter
 1. Click the settings symbol to the right of the project interpreter drop down and select the appropriate interpreter.

That's it. Enjoy Kivy.

## Setting up Kivy with Pycharm on OSX

We recommend installing and using [homebrew](http://brew.sh) to install Kivy. This is done using the Terminal on your Mac. The instructions here should be typed or pasted into an open terminal command prompt.  
Please note that some of these lines are long and should be copied and pasted in one go, even though the page here might show them word-wrapped.  
For installation methods other than using brew and pip, please see the instructions on the appropriate websites.

 1. Install Homebrew

  `/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

 1. Install Python 3

  `brew install python3`

   or Python 2

  `brew install python`

 1. Install Kivy (Merging with instructions from: https://kivy.org/docs/installation/installation-osx.html). Note that if you are using Python 2, replace 'pip3' below with 'pip'.

  `brew install hg sdl sdl2 sdl2_image sdl2_ttf sdl2_mixer gstreamer`  
  `pip3 install --upgrade pip`  
  `pip3 install cython`  
  `USE_OSX_FRAMEWORKS=0 pip3 install kivy`  

PyCharm should pick up your default Python interpreter, which now (hopefully) has Kivy installed in it as a module.  
You can check what modules you have installed in the settings: File -> Settings -> Project -> Project Interpreter

[Instructions for setting up older version Pycharm and Kivy can be found here.](https://github.com/kivy/kivy/wiki/Setting-up-Pycharm-on-OSX-%28older-versions%29)

## KV Lang Auto-completion and Highlighting

Xuton has kindly developed a file type extension that gives you full syntax highlighting and auto-completion for KV files.

To install:

* Download [this file](https://github.com/Zen-CODE/kivybits/blob/master/IDE/PyCharm_kv_completion.jar?raw=true) (or newer [noembryo/KV4Jetbrains](https://github.com/noembryo/KV4Jetbrains/releases)).
* On Pycharm’s main menu, click File -> Import (or Import Settings).
* Select the jar file you just downloaded and PyCharm will present a dialog with filetypes ticked. Click OK.
* Restart PyCharm for the changes to take effect.

**Vote for Kivy support in PyCharm:** https://youtrack.jetbrains.com/issue/PY-8238

# Other IDE's

* [[How to use Python Tools for Visual Studio to develop and run Kivy Applications|https://groups.google.com/forum/#!topic/kivy-users/tZTuUzUHBwc/]]
* [[kivy-eclipse-and-pydev-also-pypy|http://stackoverflow.com/questions/9768489/kivy-eclipse-and-pydev-also-pypy]]
* [[How to Set up Wing IDE for Kivy on Windows|http://www.blog.pythonlibrary.org/2013/11/18/how-to-set-up-wing-ide-for-kivy-on-windows/]]
* [[Kv language definition file for gedit|https://wiki.gnome.org/Projects/GtkSourceView/LanguageDefinitions?action=AttachFile&do=view&target=kv.lang]]
* [[Kv language definition file Kate/KDevelop|https://github.com/gbm001/kate_kv_syntax_highlight/blob/main/kv.xml]]
* In the [[eric6 IDE|http://eric-ide.python-projects.org/]] select the menu item `Plugins->Plugin Repository` and then select `Project, Kivy` and then click on `Download & Install` button.
* In [[SynWrite and CudaText|http://uvviewsoft.com]] editors, Kivy syntax lexer is available, in Addon Manager(s).
