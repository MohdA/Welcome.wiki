#!/bin/bash
function usage {
    echo "Usage: $0 -v <VERSION> -a <ACTION> -e <ENV> -s <STREAM NAME>"
    echo " "
  echo " "
  echo "        -v : VERSION, version needs to be specified. Eg 38.0.0  "
  echo " "
  echo "        -a : ACTION, where ACTION is one of:"
  echo "             deploy:    Starts full deployment of the components. This incudes installing, stopping, activating and then starting the components"
  echo "             restart:   Bounces the components"
  echo "             rollback: Rollbacks the components to their previous version"
  echo "             install: Only installs the components"
  echo "             activate:  Only activates the components"
  echo "             start:  Only starts the components"
  echo "             stop:  Only stops the components"
  echo "             copy:  Only propagates the binaries from builds area to IRDuatapps in case of UAT. Propagates the binaries from IRDuatapps to IRDapps in case of prod deployment "
  echo " "
  echo "        -e : ENV, The environment on which the component deployment is to be triggered"
  echo "        For example : ldn.uat14c , mnh.uat2quant , ldn.uat19a "
  echo " "
  echo "        -s : stream-name/project-name for which deployment is intended"
  echo "            bonds / core / ibo / ptf / rates "
  echo " "
  echo "        -h : Help option"
  echo " "
  echo "Examples:"
    echo "        $0 -v 38.0.0 -a restart -e ldn.uat16a -s core"
    echo "        $0 -v 37.0.1 -a deploy -e mnh.tst1uat -s core"
    echo "        $0 -v 38.0.0 -a install -e ldn.uat14c -s rates"
    echo "        $0 -v 38.0.0 -a stop -e ldn.uat19a -s bonds"
  exit -1
}

function resolve_stream {

case "$stream" in
  core) PROJECT_NAME="ignite-platform" ;;
  rates) PROJECT_NAME="rates-trade-processing" ;;
  bonds) PROJECT_NAME="bonds-trade-processing" ;;
  ptf) PROJECT_NAME="ignite-pre-trade" ;;
  ibo) PROJECT_NAME="batch-orchestrator" ;;
  infra) PROJECT_NAME="platform-infrastructure" ;;
  etp) PROJECT_NAME="equity-trade-processing" ;;
  ss) PROJECT_NAME="subscription-service" ;;
  repo) PROJECT_NAME="repo-trade-processing" ;;
  itr2) PROJECT_NAME="itr2" ;;
  swap) PROJECT_NAME="ird-swap-services" ;;
  snap) PROJECT_NAME="ignite-snapshot-service" ;;
  pnl) PROJECT_NAME="pnl-service" ;;
  itrViewAdmin) PROJECT_NAME="itr-view-admin" ;;
  *) echo "ERROR : Provide a valid stream"
     exit 1 ;;
esac
}

function execute_propagation_script {

if [[ $env == "prod" ]] || [[ $env == "prl" ]]; then
  /apps/IRDtools/script/rsu_pull_artefact.sh -u rsupadm -a "$FILE_NAME" -h "lonrs10850" -x
else
  /apps/IRDtools/script/rsu_deploy.sh -u rsuuadm -s "/apps/IRDrsudbld/ignite/builds/$PROJECT_NAME/$version/$FILE_NAME-deploy.tar.gz" -h "lonrs08052"
fi

sleep 10
}

function deriveAppHome {
        APP_HOME=""
        thisScript=$0
        [[ -h ${thisScript} ]] && thisScript=$(dirname $0)/$(readlink $0)
        cd $(dirname ${thisScript})/..
        APP_HOME=$(pwd)
        cd - > /dev/null
        if [[ $(basename ${APP_HOME}) != "ignite-deploy" ]]; then
                echo "ERROR : Invalid Application Root! please run from the activated application root"
                exit 1
    fi
}

function setEnv {
        deriveAppHome

        case $env in
        prod)  env_for_config="prod"
          ;;
        uat*)  env_for_config="uat"
          ;;
        tst*)  env_for_config="uat"
          ;;
        dev*)  env_for_config="uat"
          ;;
        prl)  env_for_config="prl"
          ;;
        *) echo "ERROR: $env is not supported for deployment"
        exit 1
          ;;
        esac


        if [[ -f ${APP_HOME}/etc/config/ignite-deploy.default.cfg ]]; then
                        source $APP_HOME/etc/config/ignite-deploy.default.cfg
        else
                echo "WARN: $APP_HOME/etc/config/ignite-deploy.default.cfg not found."
        fi

        if [[ -f ${APP_HOME}/etc/config/ignite-deploy.ldn.${env_for_config}.cfg ]]; then
                source $APP_HOME/etc/config/ignite-deploy.ldn.${env_for_config}.cfg
        else
                echo "ERROR: $APP_HOME/etc/config/ignite-deploy.ldn.${env_for_config}.cfg not found."
                exit 1
        fi

        if [[ -f ${APP_HOME}/overrides/config/ignite-deploy.overrides.cfg ]]; then
                        source $APP_HOME/overrides/config/ignite-deploy.overrides.cfg
        fi
}

while getopts ":a:e:v:s:h" option
do
 case "${option}"
 in
 a) action=${OPTARG};;
 e) envstr=${OPTARG};;
 v) version=${OPTARG};;
 s) stream=${OPTARG};;
 h) usage;;
 \?) usage;;
 *) usage;;

 esac
done

if [[ $action == "" ]]; then
  echo "ERROR: Provide action to be performed "
  usage
fi

if [[ $envstr == "" ]]; then
  echo "ERROR: Provide environment where the deployment is targetted"
  usage
else
  site=${envstr%.*}
  env=`echo ${envstr##*.} | tr [[:upper:]] [[:lower:]]`
fi

if [[ $version == "" ]]; then
  echo "ERROR: Provide deployment version"
  usage
fi

if [[ $stream == "" ]]; then
  echo "ERROR: Provide stream or project name for which deployment is intended"
  usage
fi

setEnv

resolve_stream

FILE_NAME=$PROJECT_NAME-deployment-$version

DEPLOYMENT_DIR=${DEPLOYMENT_APPS}/$FILE_NAME

if [[ ! -d "$DEPLOYMENT_DIR" ]]; then

  execute_propagation_script

fi

if [[ -d "$DEPLOYMENT_DIR" ]]; then
  cd $DEPLOYMENT_DIR
else
  echo "ERROR: Deployment directory ( $DEPLOYMENT_DIR ) not found even after propagation."
  exit 1
fi

BASE_DIR=$(pwd)

echo "Setting Deployment Log to $ANSIBLE_LOG_DIR"
export DEPLOYMENT_LOG_DIR=$ANSIBLE_LOG_DIR
export LOG_SUFFIX="$action-$stream-$version-$env"
export LOG_FOLDER_VERSION="$stream-$version-$env"

mkdir -p $ANSIBLE_LOG_DIR/${LOG_FOLDER_VERSION}

echo "Setting ANSIBLE_HOME to ${APP_HOME}/ansible"
export ANSIBLE_HOME=${APP_HOME}/ansible
export PATH=${PATH-""}:${ANSIBLE_HOME}/bin
export PATH=${PYTHON_HOME}/bin:${PATH-""}
export PYTHONPATH=${PYTHON_HOME}/lib
export PYTHONPATH=${PYTHONPATH-""}:${ANSIBLE_HOME}/lib
export PYTHONPATH=${PYTHONPATH-""}:${APP_HOME}/opt/lib/site-packages

echo "  Invoking scripts having version $version from ($DEPLOYMENT_DIR). "
ansible-playbook ${action}.yaml -i inventories/${envstr}  -e "ansible_python_interpreter=${PYTHON_HOME}/bin/python" -v
mv $DEPLOYMENT_LOG_DIR/$LOG_FOLDER_VERSION/ansible.log $DEPLOYMENT_LOG_DIR/$LOG_FOLDER_VERSION/$LOG_SUFFIX$(date +"%d-%m-%Y-%H:%M:%S").log