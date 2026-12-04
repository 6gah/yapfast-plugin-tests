# yapfast plugin tests

unofficial test builds of [yapfast](https://github.com/yapfast/yapfast) with the plugin system turned on. they are not yapfast releases and the yapfast team doesn't support them, so please don't report their problems to yapfast.

each build is a yapfast nightly plus the plugin system's branch, with the plugins i ported from vencord, equicord and betterdiscord ready to install from settings, plugins. the version ends in `.plugins-test.N`, for example `0.5.0-nightly.20261128.22.plugins-test.7`.

this repo holds no code, only the [releases](https://github.com/6gah/yapfast-plugin-tests/releases). every release has a windows installer and zip and a linux appimage when there is one, with `SHA256SUMS.txt` and its minisign signature `SHA256SUMS.txt.minisig`.

## updates

from test 7 on, a test build looks for new test builds here, never for yapfast's own releases, and yapfast's own builds never pick these up. turn on settings, about, check for updates, or press check now. the appimage and the copy the windows installer put in place update themselves after the signature checks out; an unzipped folder can't, get the new zip from the release page.

## problems

report bugs at **[hurt.bio/yapfast-plugins/report](https://hurt.bio/yapfast-plugins/report)** and follow what got fixed on the **[board](https://hurt.bio/yapfast-plugins/bugs)**. the form picks the build for you from the version line, takes screenshots and your yapfast.log, and highlights anything private in the log (tokens, emails and your pc username are removed automatically) so you can edit it before sending. only i see the files, and they are deleted 30 days after the report is closed.

what helps:

1. the version line from settings, about (copy version button)
2. which plugin, what you did, what you expected and what happened
3. a screenshot if it looks wrong, with private chats cropped out
4. if it crashed or froze, yapfast.log from the data folder

[issues](https://github.com/6gah/yapfast-plugin-tests/issues) still work if you prefer github.
