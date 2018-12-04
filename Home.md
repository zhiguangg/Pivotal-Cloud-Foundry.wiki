# Welcome to the Pivotal-Cloud-Foundry wiki!

LFS132x: Introduction to Cloud Foundry and Cloud Native Software Architecture
https://www.edx.org/course/introduction-cloud-foundry-cloud-native-linuxfoundationx-lfs132x#! 
  
  Cloud Foundry Overview. self paced course on Cloud Foundry for developers

  ##  NOTES:
  ### cf --version
  ### cf login     API endpoint> https://api.run.pivotal.io
  ### cf help restage or cf restage --help or cf help -a 
  ### cf push APP-NAME [-b BUILDPACK_NAME] [-c COMMAND] [-d DOMAIN] [-f MANIFEST_PATH] [--docker-image DOCKER_IMAGE] [-i NUM_INSTANCES] [-k DISK] [-m MEMORY] [--hostname HOST] [..]
  ### start app_url --windows, curl app_url --linux,  open app-url --MAC
  ### cf scale myApp -i 5

  ### cf push --no-start
  ### cf set-env APP-NAME special_token NQ78rGiea6cs32wU8EELKv
  ### cf start APP-NAME  or 
  ### cf restage APP-NAME (when no code change)

  # view the results of the job
  cf logs worker-app --recent 

  # delete app.
  cf delete APP-NAME  # not remove any routes
  cf delete example com --hostname web-app-random-name
  or
  cf delete APP-NAME -r 
  # after backed up any data want to preserve
  cf delete-service

  cf buildpacks
  cf push -b https://github.com/cloudfoundry-community/swift-buildpack.git  #
  or add it as a value to manifest.yml file 
  cf create-buildpack some-build-pack-name /path/to/buildpack.zup 10   #add to CF env 
  cf update-buildpack some-build-pack-name -i <new position number>   # change position 
  cf update-buildpack some-build-pack-name --lock  # prevent from update 
  cf update-buildpack some-build-pack-name --unlock # to allow update 
  cf rename-buildpack some-build-pack-name some-new-build-pack-name
  cf delete-buildpack some-build-pack-name 

  twelve factor methodology 

  HAProxy (entry point, load balancer)
    GoRouter 
    Diego Cell 

  change memory and disk resource values:
    in manifest.yml
    cf push [-m MEMORY] [-k DISK]
    cf scale APP-NAME [-m MEMORY] [-k DISK]
  change number if instances 
    in manifest.yml
    cf push -i NUM_INSTANCES
    cf scale APP-NAME -i NUM_INSTANCES
  three types of health check: port [default], process, http 
    cf push APP-NAME -u HEALTH-CHECK-TYPE -t HEALTH-CHECK-TIMEOUT         #set 
    cf set-health-check APP-NAME (process|port|http [--endpoint PATH])    #change for running processes

    # Quotas
    cf set-quota ORG ORG_QUOTA                  # affect all new spaces 
    cf set-space-quota SPACE_NAME SPACE_QUOTA   # can be overridden by setting space quotas
    cf set-org-role USERNAME ORG ROLE           # Orgs support manager, billing and auditing roles 
    cf set-space-role USERNAME ORG SPACE ROLE   # Spaces support manager, developer and auditing roles 

  Cloud Native Design Pattern:
      Service Discovery Design Pattern: datastore, service registry, microservice, client. Implementation eg. GoRouter, Consul, Etcd, Zookeeper. (Spring) Eureka and Consul.
      Configuration Server Design Pattern: datastore, service, microservice. Implementation eg. Spring Cloud Config.
      circuit Breaker Design Pattern: client call, service call, Asynchronous retry and recover thread, dashboard. Impl eg: Hystrix 

  Loggregator
    Origin Codes: API, STG (Diego Cell or Droplet execution agent), CELL, RTR (router), LGR(Loggregator), APP, SSH,

  Core Debugging Commands:
    cf logs APP-NAME
    cf logs APP-NAME --recent 
    
    cf app APP-NAME    #
    cf ssh APPNAME     # ssh to an instance of the app
    cf ssh APPNAME -i 0   #ssh to the 1st instance of the app 
    curl app.example.com -H "X-CF-APP-INSTANCE":"YOUR-APP-GUID:YOUR-INSTANCE-INDEX"    #external http request 