Welcome to the openshift-elasticsearch-cartridge wiki!

## Dev notes
* [Elasticsearch 5.2.2 Cartridge (Dev notes)](https://github.com/AhmadFCheema/openshift-elasticsearch-cartridge/wiki/Elasticsearch-5.2.2-Cartridge-(Dev-notes))
* [Elasticsearch 5.3.2 Cartridge (Dev notes)](https://github.com/AhmadFCheema/openshift-elasticsearch-cartridge/wiki/Elasticsearch-5.3.2-Cartridge-(Dev-notes))

## Implementation on MediaWiki
* [Elasticsearch](https://www.elastic.co/products/elasticsearch) - [Download](https://www.elastic.co/downloads/elasticsearch) ([Past releases](https://www.elastic.co/downloads/past-releases))
* [MediaWiki](https://www.mediawiki.org/wiki/MediaWiki) versions and their [compatible](https://www.mediawiki.org/wiki/Extension:CirrusSearch#Dependencies) Elasticsearch versions, (work through an implementation employing [Extension:CirrusSearch](https://www.mediawiki.org/wiki/Extension:CirrusSearch) and [Extension:Elastica](https://www.mediawiki.org/wiki/Extension:Elastica)):
  * [MediaWiki 1.27](https://www.mediawiki.org/wiki/MediaWiki_1.27) - Required Elasticsearch 1.x
  * [MediaWiki 1.28](https://www.mediawiki.org/wiki/MediaWiki_1.28) - Required Elasticsearch 2.x
  * [MediaWiki 1.29](https://www.mediawiki.org/wiki/MediaWiki_1.29) - Required Elasticsearch 5.x

## OpenShift

### Cartridges

* **[Elasticsearch 5.2.2](https://github.com/AhmadFCheema/openshift-elasticsearch-cartridge/tree/elasticsearch-5.2.2)**
* **[Elasticsearch 5.3.2](https://github.com/AhmadFCheema/openshift-elasticsearch-cartridge)**


* [Elasticsearch 1.5.0](https://github.com/ajagnanan/openshift-elasticsearch) (with Kibana dashboard at the frontend)
	* Didn't know how to connect the Elasticsearch part of the installation with MediaWiki.
* [Elasticsearch 1.7.1](https://github.com/rbrower3/openshift-elasticsearch-cartridge)
	* Tested to be working. The original search index was created on MediaWiki v1.27 and the search updates seem to have been working fine even when upgraded to MediaWiki v1.28.
* [Elasticsearch 2.3.3](https://github.com/normnorm/openshift-elasticsearch) (with password authentication through Nginx at the frontend)
	* There doesn't appear to be any native way to send password authentication through the MediaWiki setup. Otherwise the setup appears to be working.
	* Password protection can be removed by removing the following lines from */nginx.conf.erb* file:
```bash
auth_basic "closed api";
auth_basic_user_file <%= ENV['OPENSHIFT_REPO_DIR'] %>htpasswd;
```

  * Note that commenting out these lines through syntax "<!--" will cause deployment of the application in OpenShift to fail with the following error thrown out: *[emerg] 409837#0: unknown directive "<!--" in .../app-root/runtime/repo/nginx.conf:6*
  <!--  -->
  * Remove the now superfluous */htpasswd* file too.
  * This cartridge runs a number of processes (1 *bash*, 2 *logshifter*, 1 *haproxy*, 1 *ruby*, 3 *nginx*) additional to Elasticsearch (*Java*).
  * After use in a small sized test Wiki (700+ pages with most being templates) and creation of indices, its disk usage was 75 MB.
* [Elasticsearch 2.3.3 cartridge](https://raw.githubusercontent.com/rbrower3/openshift-elasticsearch-cartridge/v2.3.3/metadata/manifest.yml) ([rbower](https://github.com/rbrower3) employing [@unsalted](https://github.com/unsalted)'s [modifications](https://github.com/rbrower3/openshift-elasticsearch-cartridge/compare/master...unsalted:master)). ~~Did not test it.~~
* [Elasticsearch 5.2.2](https://github.com/alexlopes/openshift-elasticsearch-cartridge) - Doesn't work.
* [Elasticsearch StatefulSet Data Pod Openshift](https://github.com/jcperezamin/elasticsearch5openshift) - Don't know how to make use of this, or whether it is even possible for my use-case or not.

### OpenShift DIY app

The following is the relevant information noted down while attempting to deploy Elasticsearch on OpenShift through OpenShift's DIY app. The DIY app was abandoned because it didn't allow app scaling. This is only recorded for archival purposes and possible benefit to readers. The steps below might be incomplete and at times not self-explanatory.
* Create a DIY app on OpenShift.
* SSH into the created app.
* `nano app-root/data/elasticsearch/config/elasticsearch.yml`,insert the following at the end,
```yml
  cluster.name: elasticsearch-${OPENSHIFT_APP_UUID}
  node.name: ${OPENSHIFT_GEAR_UUID}
  path.data: ${OPENSHIFT_DATA_DIR}elasticsearch/data
  # path.work: ${OPENSHIFT_TMP_DIR}elasticsearch
  path.logs: ${OPENSHIFT_DIY_LOG_DIR}elasticsearch_logs
  network.host: ${OPENSHIFT_DIY_IP}
  # transport.tcp.port: 3306
  http.port: ${OPENSHIFT_DIY_PORT}
  # discovery.zen.ping.multicast.enabled: false
  discovery.zen.ping.unicast.hosts: []
```
* `nano app-root/runtime/repo/.openshift/action_hooks/start`
```bash
  #!/bin/bash
  # The logic to start up your application should be put in this
  # script. The application will work only if it binds to
  # $OPENSHIFT_DIY_IP:8080
  nohup $OPENSHIFT_DATA_DIR/elasticsearch/bin/elasticsearch > $OPENSHIFT_DIY_LOG_DIR/server.log 2>&1 &
```
* `nano app-root/runtime/repo/.openshift/action_hooks/stop`
```bash
#!/bin/bash
source $OPENSHIFT_CARTRIDGE_SDK_BASH
# The logic to stop your application should be put in this script.
if [ -z "$(ps -ef | grep elasticsearch | grep -v grep)" ]
  then
    client_result "Application is already stopped"
  else
    kill `ps -ef | grep elasticsearch | grep -v grep | awk '{ print $2 }'` > /dev/null 2>&1
fi
```
* Run command, `$OPENSHIFT_DATA_DIR/elasticsearch/bin/elasticsearch -f` and check whether Elasticsearch runs or not.
* Relevant information and files,
  * *$OPENSHIFT_DATA_DIR* = *app-root/data/*
  * *$OPENSHIFT_REPO_DIR* = *app-root/runtime/repo/diy/*
  * Log file: *app-root/data/elasticsearch/logs/elasticsearch.log*
  * `nano $OPENSHIFT_DATA_DIR/elasticsearch/bin/elasticsearch.in.sh`
  * `nano $OPENSHIFT_DATA_DIR/elasticsearch/config/jvm.options`

* Common commands run during testing,
  ```bash
  cd $OPENSHIFT_DATA_DIR
  wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.3.2.tar.gz
  tar xf elasticsearch-5.3.2.tar.gz; rm elasticsearch-5.3.2.tar.gz; mv elasticsearch-5.3.2/ elasticsearch
  cd elasticsearch

  cd ~
  nano app-root/data/elasticsearch/config/elasticsearch.yml
  nano app-root/data/elasticsearch/config/jvm.options
  export JAVA_HOME=/etc/alternatives/java_sdk_1.8.0; export PATH=$JAVA_HOME/bin:$PATH
  $OPENSHIFT_DATA_DIR/elasticsearch/bin/elasticsearch -f
  ```

#### Errors

* By default the DIY application will have a [ruby server running on it](https://blog.openshift.com/how-to-run-apache-tomcat-8-on-openshift/).
	* Either change the port (had set `2406` which appeared to be working fine) or stop the server (`rhc app stop -a <APPNAME>`).
	* Can [check which process is using a port](https://stackoverflow.com/questions/25742913/java-net-bindexception-address-already-in-use-jvm-bind-null80) with command `lsof -i:80`, and then kill the process (`kill PID_NUMBER`) using the port.
* For [JDK 8 support at DIY cartridge in OpenShift](https://stackoverflow.com/questions/23894323/jdk-8-support-at-diy-cartridge-in-openshift), use the following command,
```bash
export JAVA_HOME=/etc/alternatives/java_sdk_1.8.0; export PATH=$JAVA_HOME/bin:$PATH
```
* Error: *Failed to execute: 'control start'* - Could be due to a [syntax mistake](https://stackoverflow.com/questions/31343987/openshift-failed-to-execute-control-start-on-node-application).
* Error: *bash: .../app-root/runtime/repo//diy/elasticsearch/bin/elasticsearch: Permission denied*
	* Had to change from using the *$OPENSHIFT_REPO_DIR* to *$OPENSHIFT_DATA_DIR*.

##### Elasticsearch 5.x related

* [Limiting JVM heap size](https://www.elastic.co/guide/en/elasticsearch/reference/current/heap-size.html) (error only occurred for the Elasticsearch 5.x versions)
	* Error: *closed by remote host.* - probably a resources used more than maximum allowed issue ([1](https://github.com/Athou/commafeed/issues/637)), ([2](https://stackoverflow.com/questions/32722634/openshift-connection-to-closed-by-remote-host))
		* `nano app-root/data/elasticsearch/config/jvm.options`
		* Change -Xms2g to ~~-Xms256m~~Xms306m & -Xmx2g to ~~-Xmx256m~~Xmx306m. *306m* was used because when [unsalted's branch](https://github.com/rbrower3/openshift-elasticsearch-cartridge/compare/master...v2.3.3) method for calculating half gear memory was tried, the *306m* value was given.
* Warning: *... seccomp unavailable...* - [seccomp](https://en.wikipedia.org/wiki/Seccomp) does not appear to be absolutely necessary
* Warning: *max file descriptors [16384] for elasticsearch process is too low, increase to at least [65536]*
* Warning: *max number of threads [350] for user [59775d822d5271aa8700006d] is too low, increase to at least [2048]*
* Warning: *max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]*
* Warning: *system call filters failed to install...* - [System call filter check](https://www.elastic.co/guide/en/elasticsearch/reference/current/system-call-filter-check.html) (Security risk), don't know how to resolve this for the present use-case.

### Relevant OpenShift CLI commands

```bash
# To clone the repository locally, use the SSH URL located on an application's console page on OpenShift, under the heading Source Code.
git clone <SOURCE_CODE_SSH_URL>
git remote set-url origin <SOURCE_CODE_SSH_URL>
git push --set-upstream origin master
git add .
git commit -am "Some message"
git push
# To SSH into an application
ssh <SSH_URL>
# Git push to OpenShift without automatically deploying the application
rhc app-configure <APP-NAME> --no-auto-deploy
# To manually deploy the application again
rhc deploy <GIT_COMMIT_ID>
# To get commit ID
git rev-parse HEAD
# To make application auto-deploy again
rhc app-configure <APP-NAME> --auto-deploy
# Check disk usage for gears
rhc app show <APP-NAME> --gears quota
# To see all gears and their SSH URLs
rhc app show <APP-NAME> --gears
# To see what directories and files are taking up the most space, in SSH
du -h * | sort -rh | head -50
# To see inode quota, in SSH
quota -s
# Clean up the application’s logs, tmp directories, and tidy up the git repo
rhc app-tidy <APP-NAME>
# To download a file from OpenShift
rhc scp <APP-NAME> download . <FILE_ABSOLUTE_PATH>
# File path can be obtained by running the pwd command through SSH
# To delete app: rhc app-delete <APP-NAME>
rhc app-delete <APP-NAME> --confirm
```

### References

* [How To Set Up Elasticsearch 2.3 on Openshift](https://medium.com/@happymacaron/how-to-set-up-elasticsearch-on-openshift-405d0460c818)
	* Tested to be running. Had to change from using *$OPENSHIFT_REPO_DIR* to *$OPENSHIFT_DATA_DIR*. Was getting *Permission denied* error on trying to run *elasticsearch* file when placed in *$OPENSHIFT_REPO_DIR*. *.openshift/action_hooks/start* code had to be changed accordingly.
* [Searching with ElasticSearch on OpenShift](https://blog.openshift.com/searching-with-elasticsearch-on-openshift/)
* [How to Install Elasticsearch on OpenShift](http://developer-should-know.com/post/76421950944/how-to-install-elasticsearch-on-openshift) ([Elasticsearch 0.90.11](https://www.elastic.co/downloads/past-releases/elasticsearch-0-90-1))
	* Originally, didn't understand where to use the values, *ES_MIN_MEM=384m ES_MAX_MEM=384m*; maybe explained [here](https://www.elastic.co/guide/en/elasticsearch/guide/current/heap-sizing.html#heap-sizing).
	* `ES_JAVA_OPTS="-Xms512m -Xmx512m" $OPENSHIFT_DATA_DIR/elasticsearch/bin/elasticsearch`
* [Getting Started with ElasticSearch on OpenShift](https://www.youtube.com/watch?v=BOUgqRpO6bU) ([Elasticsearch 0.19.2](https://www.elastic.co/downloads/past-releases/elasticsearch-0-19-2))
	* Tested to be running. Had to change a few configurations possibly because of changes in the [*Do-It-Yourself*](https://openshift.redhat.com/app/console/application_type/cart!diy-0.1) cartridge over the years.
	* The default value for variable *$OPENSHIFT_DATA_DIR* has changed. Changed *${OPENSHIFT_INTERNAL_IP}* to *${OPENSHIFT_DIY_IP}* and *${OPENSHIFT_INTERNAL _PORT}* to *${OPENSHIFT_DIY_PORT}*.
* [Making a secure elasticsearch on openshift with data from MySQL](https://charlieharvey.org.uk/page/elasticsearch_on_openshift_with_data_from_mysql)
	* Makes use of a plugin *elasticsearch-jetty*,  for authorization, but it doesn't appear that there is some way to send authorization information through MediaWiki.