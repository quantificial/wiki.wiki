## Pipeline in Jenkins

### Basic Setup - Manage Jenkins after login to the administrative page

* Configure System
  * Publish over SSH
    * add SSH Severs
* Global Tool Configuration
  * JDK installation
  * Ant installation
  * Maven installation
* Plugin Manager
  * install the required plugin


### Jenkins Project Setup

* Configuration, either from New Item or Existing Items
* General
  * Project Name
  * set discard old builds
* Source Code Management
  * add the svn repository
* Build Triggers
  * all unchecked
* Build Environment
  * Set build environment, such as ant etc..
* Build
  * Set build, such as ant
* Post-build Actions
  * SSH Publishers
    * set the transfer set
      * source files, such as target\application.tar
      * remove prefix, target\
      * remote directory
      * exec command (for deployment)


## Resources

Jenkins and Ansible 30 Days

https://ithelp.ithome.com.tw/articles/10193903

Setup CI CD Pipeline

https://dzone.com/articles/learn-how-to-setup-a-cicd-pipeline-from-scratch

https://github.com/prasanjit-/devops_pipeline_demo

Jenkins Simple Job By Using Maven

https://medium.com/@samtsai15/udemy%E7%AD%86%E8%A8%98-%E6%8C%81%E7%BA%8C%E6%95%B4%E5%90%88-ci-%E5%B7%A5%E5%85%B7-jenkins-6-%E8%87%AA%E5%8B%95%E5%8C%96%E7%B7%A8%E8%AD%AF-maven-71bfde504ecb