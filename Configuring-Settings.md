Vox Lotus has numerous settings that it keeps track of that affect its behavior. For now, most of these can be set within the program itself, but there are one or two hidden settings that only appear in the configuration file, and who knows - there might be more in the future, so let's go over how to access and tweak them.

First of all, all configuration happens in "config.json" which should be in the directory that Vox Lotus is in. If this file is not present, then either redownload the program, or run it which will generate a blank configuration file.

The section you are looking for is, sure enough, "Settings". It is at the very top of the config file:
~~~~
  "Settings":
  {
    "PopUpInGame": "Unchecked",
    "PopUpOutOfGame": "Checked",
    "SpeakInGame": "Checked",
    "SpeakOutOfGame": "Checked",
    "WarningTimeAllowed": true,
    "WarningTimeAmount": 10.0,
    "DailyResets": "Checked",
    "MissionResets": "Checked",
    "CetusDayNotifications": "Checked",
    "CetusNightNotifications": "Checked",
    "EarthDayNotifications": "Unchecked",
    "EarthNightNotifications": "Unchecked",
    "CreditsInterest": 2,
    "CreditsAmount": 12500.0,
    "CreditsTediousTag": "Credits",
    "EndoInterest": 2,
    "EndoAmount": 150.0,
    "EndoTediousTag": "Endo",
    "CustomSearch": "Comma separated reward names - supports exact names, wildcards, and regular expressions."
  },
~~~~
Most of these are self explanatory. For now, the warning time settings are not available in the program. Turn these settings off if you don't want warnings ten minutes prior to a timer changing over, or adjust them if you want warnings 30 minutes ahead of time instead, for example.