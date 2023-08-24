<https://trac-hacks.org/wiki/TracBackLinkPlugin> for Ubuntu 22.04.3 LTS

See also:
- <https://github.com/hilbix/tracdbftsplugin/wiki>


# Usage

```
git submodule add https://github.com/hilbix/tracbacklinkplugin.git
( cd tracbacklinkplugin && python3 setup.py bdist_egg )

trac-admin my-trac initenv
ln -s tracbacklinkplugin/dist/*.egg my-trac/plugins/

trac-admin my-trac backlink
```

This also includes a patch for <https://trac-hacks.org/ticket/13589>
