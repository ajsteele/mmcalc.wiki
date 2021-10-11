====== Configuration (config.py) ======

Some hard-coded configuration settings are stored in `config.py` in the main MμCalc directory.

===== unicode =====

The only one a user is likely to want to change is `unicode` a Boolean which, when set to `unicode = True` (case-sensitive) will allow display of non-ASCII characters on supported systems (eg μ in MμCalc, Å for ångströms, //etc//). If this is causing problems, set the value to `unicode = False` instead.