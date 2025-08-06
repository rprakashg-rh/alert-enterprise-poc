# Alert Enterprise POC

## Loading container images from tar
In this section we will use the tar files for alert enterprise container images to load the container images into Openshift's internal container registry


Load images into podman first using commands below

```sh
# load agent container
podman load -i ~/ae/aeagent_Build_12.1M2.Cloud.505.63.oc.tar
# load flyway container
podman load -i ~/ae/flyway_Build_12.1M2.Cloud.505.63.oc.tar
```

Tag the images without the docker.io 

```sh
podman tag docker.io/library/aeagentoc aeagentoc
podman tag docker.io/library/aeflywayoc aeflywayoc
```

Get the Openshift Container Registry Route into a variable

```sh
REGISTRY=$(oc get route default-route -n openshift-image-registry --template='{{ .spec.host }}')
```

Login to Openshift internal container registry from podman

```sh
podman login --username=<user> --password=$(oc whoami -t) --tls-verify=false ${REGISTRY}
```

Tag the images with Openshift Registry 

```sh
podman tag aeagentoc:latest ${REGISTRY}/alert-enterprise-poc/aeagentoc:latest

podman tag aeflywayoc:latest ${REGISTRY}/alert-enterprise-poc/aeflywayoc:latest
```

Push the images to Openshift internal registry

```sh
podman push ${REGISTRY}/alert-enterprise-poc/aeagentoc:latest
podman push ${REGISTRY}/alert-enterprise-poc/aeflywayoc:latest
```
