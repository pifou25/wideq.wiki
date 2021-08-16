# Welcome to the wideq wiki!

Please note, this lib is actually for lgthinq v1 API only. see https://github.com/tinkerborg/thinq2-python for thinq2 API devices.

Also check this fork: https://github.com/tinkerborg/wideq/tree/api2 (branch api2) and https://github.com/ollo69/wideq/tree/ha-smartthinq-sensor (branch ha-smartthinq-sensor)

And, Homebridge plugin: https://github.com/NorDroN/homebridge-wideq

and also, JS port of wideq lib https://github.com/NorDroN/wideq-js

And now, Domoticz LgThinq plugin, for V2 LG API only: https://github.com/majki09/domoticz_lg_thinq_plugin using this wideq version: https://github.com/no2chem/wideq

## Generated Documentation

see https://pifou25.github.io/wideq/ for auto generated pdoc !

Here is how-to generate pdoc3 auto-generated doc:

`pip3 install pdoc3`

and

`pdoc --html wideq`

see https://pdoc3.github.io/pdoc/

## sync with upstreeam

see https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/syncing-a-fork

merge upstream/master into my local docs branch:

```
git fetch upstream
git checkout docs
git merge upstream/master
```
then generate doc again, commit and push.