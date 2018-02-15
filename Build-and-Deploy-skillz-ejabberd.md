# Build a new package

There is a build job on [jenkins-ci-01](http://jenkins-ci-01.skillz.com/job/Apt_Repository/job/Package_ejabberd/) that packages this repository together with the custom skillz ejabberd modules. These are [mod_push_skillz](http://github.com/skillz/mod_push_skillz) and [mod_pottymouth](http://github.com/skillz/mod_pottymouth).

The job above runs automatically on merges to this repository, but will have to be kicked off manually for changes to either of the modules.
Source: [ejabberd.sh](https://github.com/skillz/deploy/blob/master/conf/apt-repositories/build/ejabberd.sh)

# Deploy a new version

#### Update the version number in puppet-skillz
You will need to update the [version number](https://github.com/skillz/puppet-skillz/blob/81c65f36dc95918e5e0fd0da6c445ee0943af507/hieradata/role/ejabberd.json#L5) in the [puppet-skillz repository](https://github.com/skillz/puppet-skillz) ejabberd hieradata role configuration for the branch corresponding to the environment you are deploying to.

The puppetmaster will have the updated configuration within 5 minutes, and it can be kicked manually. ejabberd instances will automatically install the new package and restart their ejabberd service within 30 minutes.

#### When deploying to Staging or Production
Before sweeping to staging, draft an email.
Before deploying to production, draft an email.

For more control over the deploy, ssh into each ejabberd server and have the puppet agent retrieve updates explicitly:
```
sudo service puppet stop # to make sure it doesn't happen automatically, run this on both servers
sudo /opt/puppetlabs/bin/puppet agent -t
sudo service puppet start # to make sure future updates are applied automatically
```
Make sure the directory of the latest ejabberd version belongs to ejabberd with `ls -l /opt`. This can be corrected with `sudo chown ejabberd:ejabberd /opt/ejabberd-$VERSION`. where $VERSION is the latest ejabberd version.