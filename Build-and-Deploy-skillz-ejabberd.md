# Build a new package

Ideally we want jenkins to do this automatically on merge commits in this repository or any of the skillz ejabberd modules. Until then follow these instructions:

#### ssh onto jenkins-ci-01
You will need a user account with sudo privileges. Add the following to your ssh config:
```
Host highlands
  HostName login.highlands.skillz.com
Host jenkins-ci-01
  ProxyCommand ssh -q highlands nc -q0 10.13.9.89 22
```

ssh in, become the jenkins user, and find a directory with no spaces in its path(known issue with the build script):
```
ssh jenkins-ci-01
sudo su - jenkins
mkdir -p /tmp/ejabberd-build
cd /tmp/ejabberd-build
```


#### Run ejabberd build script
You can [download the script in your browser](https://github.com/skillz/deploy/blob/master/conf/apt-repositories/build/ejabberd.sh) and drop it into a file on jenkins-ci-01, or:

```
git clone git@github.com:skillz/deploy.git
```
The following script will generate a debian package for ejabberd and upload it to the skillz private apt repository. Because of its temporary state, you **MUST** change the version number on line 4. Use the next available minor version number.
```
bash deploy/conf/apt-repositories/build/ejabberd.sh
```


# Deploy a new version

#### Update the version number in puppet-skillz
You will need to update the [version number](https://github.com/skillz/puppet-skillz/blob/81c65f36dc95918e5e0fd0da6c445ee0943af507/hieradata/role/ejabberd.json#L5) in the [puppet-skillz repository](https://github.com/skillz/puppet-skillz) ejabberd hieradata role configuration for the branch corresponding to the environment you are deploying to.


The puppetmaster for each environment will have the updated configuration within 5 minutes. ejabberd instances will automatically install the new package and restart their ejabberd service.


#### When deploying to Staging or Production
Before sweeping to staging, draft an email.
Before deploying to production, draft an email.

For more control over the deploy, ssh into each ejabberd server and have the puppet agent retrieve updates explicitly:
```
sudo /opt/puppetlabs/bin/puppet agent -t
```
Make sure the directory of the latest ejabberd version belongs to ejabberd with `ls -l /opt`. This can be corrected with `sudo chown ejabberd:ejabberd /opt/ejabberd-$VERSION`. where $VERSION is the latest ejabberd version.