<https://trac-hacks.org/wiki/TracBackLinkPlugin> for Ubuntu 22.04.3 LTS

See also:
- <https://github.com/hilbix/tracdbftsplugin/wiki>


# Usage

```
trac-admin my-trac initenv

git submodule add https://github.com/hilbix/tracbacklinkplugin.git
( cd tracbacklinkplugin && python3 setup.py bdist_egg )

ln -s --relative tracbacklinkplugin/dist/*.egg my-trac/plugins/
```

Enable it in admin view

```
trac-admin my-trac upgrade
trac-admin my-trac wiki upgrade
trac-admin my-trac backlink sync
```

This also includes a patch for <https://trac-hacks.org/ticket/13589>
