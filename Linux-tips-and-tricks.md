### How to run scripts on startup?
Depending on what sort of scripts you need to run.. For services and the like, you should use upstart. But for a user script, these should be launched as session scripts by the gnome! Have a look under `System > Preferences > Startup Applications`.

On a side note if you need some scripts to be run on terminal login you can add them to the `.bash_login` file in your home directory.

For 14.04 and older
A simple command (one which doesn't need to remain running) could use an `Upstart job` like:

```
> start on startup
> task
> exec /path/to/command
```

Save this in a `.conf` file in `/etc/init` (if you need it to run as root when the system boots up), or in  `~/.config/upstart` (if you need it to run as your user when you log in).

Reference to https://askubuntu.com/questions/814/how-to-run-scripts-on-start-up

### How to easily add an SSH fingerprint to your known_hosts file in Linux

```
> ssh-keygen -R [hostname]
> ssh-keygen -R [ip_address]
> ssh-keygen -R [hostname],[ip_address]
> ssh-keyscan -H [hostname],[ip_address] >> ~/.ssh/known_hosts
> ssh-keyscan -H [ip_address] >> ~/.ssh/known_hosts
> ssh-keyscan -H [hostname] >> ~/.ssh/known_hosts
```
For example with Windows,

```
> ssh-keyscan -H [ip_address] >> [path to your username]\.ssh\known_hosts
```

References at https://www.techrepublic.com/article/how-to-easily-add-an-ssh-fingerprint-to-your-knownhosts-file-in-linux/

### Make docker pull/push with maximum threads

```
> sudo touch /etc/docker/daemon.json
> sudo nano /etc/docker/daemon.json
{
  "debug": true,
  "max-concurrent-downloads": 3,
  "max-concurrent-uploads": 5
}
```

Reference at https://github.com/moby/moby/blob/v1.12.3/docs/reference/commandline/dockerd.md#linux-configuration-file and https://docs.docker.com/config/daemon/#configure-the-docker-daemon

### Got `exec user process caused "no such file or directory"`

Normally, it happens in Windows OS, but run Linux `bash shell`

```
> git config --global core.eol lf
> git config --global core.autocrlf input
> find . -type f -print0 | xargs -0 dos2unix
```