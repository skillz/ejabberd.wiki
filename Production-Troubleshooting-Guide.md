## Don't panic

### See what the logs are saying
  * `sudo tail -fn 1000 /opt/ejabberd-0.3.8/var/log/ejabberd/ejabberd.log`
  * `sudo tail -fn 1000 /opt/ejabberd-0.3.8/var/log/ejabberd/crash.log`
  * `sudo tail -fn 1000 /opt/ejabberd-0.3.8/var/log/ejabberd/error.log`

### See if ejabberd is running
  * Login as the ejabberd user: `sudo su - ejabberd`
  * Check the status of ejabberd: `./sbin/ejabberdctl status`
  * If its not running then start it: `./sbin/ejabberdctl start`

### Turn on debug logging
  * Change the `loglevel` value to 5 in `/opt/ejabberd/etc/ejabberd/ejabberd.yml`
  * `cd /opt/ejabberd`
  * sudo `./sbin/ejabberdctl reload_config`

### Hard reset and restore messages (not safe)
  * `sudo /etc/init.d/ejabberd force-reload` - Reloads it.
  * TODO figure out how to load messages from mod_mam