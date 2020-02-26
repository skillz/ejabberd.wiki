# Build a new package

There is a build job on [jenkins-ci-01](http://jenkins-ci-01.skillz.com/job/Apt_Repository/job/Package_ejabberd/) that packages this repository together with the custom skillz ejabberd modules. These are [mod_push_skillz](http://github.com/skillz/mod_push_skillz) and [mod_pottymouth](http://github.com/skillz/mod_pottymouth).

The job above runs automatically on merges to this repository, but will have to be kicked off manually for changes to either of the modules.
Source: [ejabberd.sh](https://github.com/skillz/deploy/blob/master/conf/apt-repositories/build/ejabberd.sh)

## Deploy A New Version
The following steps apply for each environment:

* Select a build number from the builds list found in the [jenkins job](http://jenkins-ci-01.skillz.com/job/Apt_Repository/job/Package_ejabberd/).
* Go to the [puppet-skillz](https://github.com/skillz/puppet-skillz) repo.
* Checkout the environment specific branch (eg. `qa`, `staging` or `production`).
* Update the build number in the `hieradata/role/ejabberd.json` file, line 5.
  * See [here](https://github.com/skillz/puppet-skillz/blob/qa/hieradata/role/ejabberd.json) for the `qa` example.
* The puppetmaster will have the updated configuration within 5 minutes.
  * Someone with access to the highlands-puppetmaster-ca instance can also make this happen faster by running `sudo /opt/puppetlabs/puppet/bin/r10k deploy environment -p`
* Ejabberd instances could automatically install the new package and restart their ejabberd service within 30 minutes if not manually kicked.
* **In practice, this often does not work.**
    * See [here](https://github.com/skillz/ejabberd/wiki/Build-and-Deploy-Skillz-Ejabberd#failure-to-stop-the-previous-ejabberd-version) on how to do so.
* **If you're unsure if a new version was successfully deployed:**
  * `ls -lrt /opt` should show the `ejabberd` directory correctly symlinked to the build you're trying to deploy.

## Production Deploy Process
* We aim for no down time between the servers.  If things don't go smoothly below the general outline for what you should do is
  1) Bring 1 server down.
  2) Update and bring up.
  3) Recluster.
  4) Check for re-clustering success
  5) Repeat for the other servers.
  6) Puppet _should_ be doing this, but it does not always go smoothly. 

Additionally, it may happen that chat bar may disappear for less than a minute (usually seconds). It appears that it takes CAS time to connect to ejabberd. 
 
**OTHERWISE:**

* Check for thumbs up from QA on the previous week's staging email.
* Get management approval
  * In the [production channel](https://skillz.slack.com/messages/C03N1A87R) @ mention `@prod-approve` for approval
* Send email to `prod-deploy` list
  * Subject: `[dev] [prod-deploy] Ejabberd Production Deploy`
  * Content: `Included in today’s deploy: ...`
* Announce in channel that you're starting the deploy proccess on deploying.
* Check the [sql folder](https://github.com/skillz/ejabberd/tree/master/sql) to see any migrations that have not been run!
* See the [Deploy A New Version](#Deploy-A-New-Version) section for deployment steps
* Open two (or more) ssh windows to each ejabberd box.
* Tail the logs
  * `sudo su - ejabberd`
  * `tail -Fn 1000 var/log/ejabberd/ejabberd.log`
  * `tail -Fn 1000 var/log/ejabberd/error.log`
  * `tail -Fn 1000 var/log/ejabberd/crash.log`
  * NOTICE: There is no `/` prepended to `var/`, as it is a local directory to the `/opt/ejabberd` dir.
* Run `./sbin/ejabberdctl list_cluster` and make sure they're properly clustered
  * If there is only one node in the cluster, go to the other box, copy the node name and run:
    * `./sbin/ejabberdctl join_cluster <node_name_you_copied>`
  * They should be properly clustered now!
* Run `./sbin/ejabberdctl muc_online_rooms global` and make sure the game wide rooms are successfully created.
  * If not, you may have to register the CAS user, so it can successfully connect.
  * `./sbin/ejabberdctl register skillz-cas chat.skillz.com <password>`
  * Get the password from [this file](https://github.com/skillz/chat-administration-service/blob/development/application/src/main/resources/application.yml#L88)
* Sanity test by chatting.
* If everything looks good go SAVE THE BUILD.
  * Go to the build number in Jenkins and click the blue `Keep this build forever` button on the right!!
* Draft a new [release](https://github.com/skillz/ejabberd/releases)
  * Get the Tag Version using `echo "Prod-deploy-$(date +%Y%m%d-%H%M%S)"`
  * Make sure you include all high level changes that were made in the description!  Also write the build number associated to the build here.
* Check [MONITAUR](https://console.aws.amazon.com/cloudwatch/home?region=us-east-1#metricsV2:graph=~();search=skye;namespace=ejabberd;dimensions=Per-Instance%20Metrics), the great monitoring program that reports to cloudwatch.
  * Pay _very_ close attention to number of running erlang processes.  This will determine if we are reaching our capacity of MUC rooms.

## Staging Sweep Process
* Get a list of changes starting from the last change from the previous prod deploy email.
  * Use this to get the list: `git log --branches --reverse | grep '\[#.*(\#'`
* Send email to `qa`, `exec`, `eng-mgmt`, `beam`, & `team-ts` with the estimated deploy date: 
  * Subject: [ejabberd] [staging-deploy] Sweep Ejabberd targeting a Prod Deploy on 2017-05-02. (The date is normally the NEXT TUESDAY)
  * Content: `We're deploying the following changes to staging: ...`
  * Include the changes determined from the git command.
* Check the [sql folder](https://github.com/skillz/ejabberd/tree/master/sql) to see any migrations that have not been run!
* See the [Deploy A New Version](#Deploy-A-New-Version) section for deployment steps
* Post in the #staging channel to announce that a new build is going out.
* Work with the team leads to assign staging testing tasks (this can be coordinated in #staging) 
* Read the above [Production Deploy Process](#Production-Deploy-Process) for issues/monitoring.

### Manually Invoking Puppet
For more control over the deploy, ssh into each ejabberd server and have the puppet agent retrieve updates explicitly:
```
sudo service puppet stop # to make sure it doesn't happen automatically, run this on both servers
sudo /opt/puppetlabs/bin/puppet agent -t
sudo service puppet start # to make sure future updates are applied automatically
```
Make sure the directory of the latest ejabberd version belongs to ejabberd with `ls -l /opt`. This can be corrected with `sudo chown ejabberd:ejabberd /opt/ejabberd-$VERSION`. where $VERSION is the latest ejabberd version.

### Other Obvserved Puppet Deploy Issues
#### SSL Failures pulling configuration from puppet master
Have a devops person log in to the highlands-puppetmaster-ca instance and run
```
puppet cert list -a | grep skye-ejabberd | awk '{gsub(/"/, "", $2); print $2}' | xargs /opt/puppetlabs/bin/puppet cert clean
```
Remove the local puppet SSL configuration on each ejabberd instance
```
sudo rm -rf /etc/puppetlabs/puppet/ssl
```
If this SSL failure was the same we have observed in the past, you should now be able to run the puppet agent again.
```
sudo /opt/puppetlabs/puppet/bin/puppet agent -t
```

#### Failure to cluster properly ( consul registration problem )
- Check that ejabberd is running successfully in at least one instance
- Join that cluster with ejabberdctl join_cluster
```
sudo su - ejabberd
sbin/ejabberdctl join_cluster ejabberd@islay-ejabberd-i-01fe2180a624e0970.islay
```
The join_cluster command above is using `islay-ejabberd-i-01fe2180a624e0970.islay` as an example. You would replace this with the hostname of another ejabberd instance successfully running in your environment.

#### Failure to run the full puppet apply, ejabberd does not register cas
- Find credentials for skillz-cas in puppet-skillz ( https://github.com/skillz/puppet-skillz/blob/0cd5da4b19e418fed42099ae1f0a12af0b8c5478/hieradata/role/ejabberd.json#L29 )
- Register the skillz-cas user, please note that you will need to specify the correct password for the current environment, as well as the correct conference hostname.
```
sudo su - ejabberd
sbin/ejabberdctl register skillz-cas chat.qa.skillz.com password
```

#### Failure to stop the previous ejabberd version
- Stop the ejabberd service, run the puppet apply again
```
sudo service ejabberd stop
sudo /opt/puppetlabs/puppet/bin/puppet agent -t
```

#### CAS fails to reconnect
- Go to CAS and restart it
https://github.com/skillz/skillz-micro/wiki/Starting-Services
