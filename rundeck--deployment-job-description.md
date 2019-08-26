 -a : ACTION, where ACTION is one of:"
      deploy:    Starts full deployment of the components. This incudes installing, stopping, activating and then starting the components"
      restart:   Bounces the components"
      rollback: Rollbacks the components to their previous version"
      install: Only installs the components"
      activate:  Only activates the components"
      start:  Only starts the components"
      stop:  Only stops the components"
      copy:  Only propagates the binaries from builds area to IRDuatapps in case of UAT deployment "
      copy_prod:  Only propagates the binaries from IRDuatapps to IRDapps in case of prod deployment"


----------------
**workflow command**

/apps/IRDuatrun/rsu/ldn/uat/ignite-deploy/app -v ${option.version} -a ${option.action} -e ${option.env} -s ${option.stream}