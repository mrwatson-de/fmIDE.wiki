Welcome to the fmIDE wiki!

This is where fmIDE will be documented.

- [fmIDE: 'What is?'](#fmide-what-is)
- [Installation](#fmide-installation)
- [Setting up fmIDE for your database naming conventions](#fmide-setup)
- [Calling fmIDE](#calling-fmide)
- [fmIDE Actions](#fmIDE-actions)



# fmIDE: 'What is?'

**fmIDE is a FileMaker Integrated Development Environment**

**fmIDE is a tool** to integrate your FileMaker database more closely with your FileMaker development tools.

**fmIDE is an extension of the FileMaker development environment** (Script Workspace, Layout Workspace and all the various editing dialogs), which allows you to activate.

**fmIDE is an API** between your FileMaker database, the FileMaker development environment and external FileMaker tools & documentation.

**fmIDE runs fmIDE-actions** to help automate your daily workflows through the development process and boost your productivity.

**fmIDE integrates with your analysis tools** to make finding the right element in your database as simple as a click or a key-press!

**fmIDE builds on top of FileMaker** development steps (Open Manage…, etc.) **and the MBS Plugin** developer extras to provide a richer development environment.

**fmIDE is a FileMaker script module.**


[TO DO]

# fmIDE Installation

1. Download the fmIDE demo file
2. Copy the fmIDE Module script folder
3. Paste it into each of your FileMaker files

# fmIDE Setup

- Grant [Full Access] users permission to run fmpurls:
  - Go to File > Manage > Manage Security
  - Press [Advanced Settings…]
  - Navigate to the [Extended Privileges] panel
  - Double click the fmurlscript entry
  - Select [X] On for the [Full Access] Privilege Set

Note: In fm19.5.2 or greater, due to the heightened security measures, you will also have to allow fmpurls from that source, when the first fmpurl is received from an external tool/page.

[TO DO]

# Calling fmIDE

[TO DO]

You can call the fmIDE script

- directly
- by name
- by fmp-url

Here are some exmaple fmpurls.

Maybe you have already seen fmpurls to run scripts?

  - [RUN the script "Find Rabbits" in "FileA"](fmp19://$/FileA?script=Find%20Rabbits)
    - fmp19://$/FileA?script=Find%20Rabbits
  - [RUN the script "Open URL" in "FileA"](fmp19://$/FileA?script=Open%20URL)
    - fmp19://$/FileA?script=Open%20URL

With fmIDE you can EDIT scripts
  - [EDIT the script "Find Rabbits" in "FileA"](fmp19://$/FileA?script=fmIDE&$script_name=Find%20Rabbits)
    - fmp19://$/FileA?script=fmIDE&$script_name=Find%20Rabbits
  - [EDIT the script "Open URL" in "FileA"](fmp19://$/FileA?script=fmIDE&$script_name=Open%20URL&$script_step_number=3)
    - fmp19://$/FileA?script=fmIDE&$script_name=Open%20URL&$script_step_number=3

# fmIDE Actions

fmIDE runs fmIDE-actions

[TO DO]

See the [fmIDE Action Script Reference](fmIDE Action Script Reference)