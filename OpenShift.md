## Quick Start

How To Setup Local OpenShift Origin (OKD) Cluster on CentOS 7

https://computingforgeeks.com/setup-openshift-origin-local-cluster-on-centos/

Foundations of OpenShift

https://www.katacoda.com/openshift/courses/introduction

### Console Command

```
oc login
oc whoami
```

### Using Dashboard

- create the project
- add to the project
  - use sample image openshiftroadshow/parksmap-katacoda:1.0.0 to create the pod

further using console command to check the status

```
$ oc project myproject
Now using project "myproject" on server "https://172.17.0.71:8443".
$ oc status
In project myproject on server https://172.17.0.71:8443

svc/parksmap-katacoda - 172.30.215.210:8080
  dc/parksmap-katacoda deploys istag/parksmap-katacoda:1.0.0
    deployment #1 deployed 38 seconds ago - 1 pod

View details with 'oc describe <resource>/<name>' or list everything with 'oc get all'.
```

### deploy application from source

this can be done through source-to-image S2I, it is a tools of openshift to produce docker image

- add to project
- select catalogs and choose the required runtime environment
- input the github source url


### select resource by label
```
$ oc get all --selector [label]=[value]
```

### deploy application from source by using command line
```
$oc new-app python:latest~https://github.com/openshift-katacoda/blog-django-py --name blog

$oc new-app https://github.com/openshift-katacoda/blog-django-py --name blog2

build source from local and update the pod

$ oc start-build blog --from-dir=. --wait
```


## Resources

minishift

https://www.okd.io/minishift/

tutorial

https://www.katacoda.com/openshift/courses/introduction

DevOps with OpenShift

https://www.openshift.com/devops-with-openshift/