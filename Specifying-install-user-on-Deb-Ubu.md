The Sonarr v3 apt-based installation has an interactive prompt for specifying the user and group that sonarr should be run under.

If you want to use a different user other than `sonarr` and want to install the package in a non-interactive way, you can set the "answers" to the "questions" using the `debconf-set-selections` command.

And example is show below.

```bash
user="whoever"
echo "sonarr sonarr/owning_user  string ${user}" | debconf-set-selections
echo "sonarr sonarr/owning_group string ${user}" | debconf-set-selections
DEBIAN_FRONTEND=non-interactive apt-get install -yq sonarr
```
