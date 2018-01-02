Vox Lotus allows you to configure how words are pluralized when presented or spoken to the player. For some of the more fantastical words in Warframe, this is tough for an algorithm to do.

First of all, all configuration happens in "config.json" which should be in the directory that Vox Lotus is in. If this file is not present, then either redownload the program, or run it which will generate a blank configuration file.

The section you are interested in is "Pluralizations" at the very bottom. It's a small, fairly self explanatory section.
~~~~
  "Pluralizations": {
    "endo": "endo",
    "oxium": "oxium",
    "forma": "formae",
    "tellurium": "tellurium",
    "rubedo": "rubedo",
    "synthula": "synthulae",
    "salvage": "salvage",
    "gallium": "gallium",
    "ferrite": "ferrite",
    "fieldron": "fieldron",
    "nitain extract": "nitain extract"
  }
~~~~
On the left, place how your word would appear singular, and on the right, how it would appear plural. It's as simple as that. Now the program will stop announcing "300 Salvages on Mars"!