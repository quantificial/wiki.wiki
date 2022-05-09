## Azure Cloud

### Pipeline

Stages > Jobs > Steps > Tasks

You can define many tasks to archive your objective, such as copy file, deploy to app container

```yaml
trigger:
- master

pool:
  vmImage: ubuntu-latest

stages:
- stage: Build
  jobs:
  - job: prebuild
    steps:
    - script: echo Building!
  - job: build
    steps:
    - script: echo "hello world !"
    - task: Maven@3
      inputs:
        mavenPomFile: 'pom.xml'
        mavenOptions: '-Xmx3072m'
        javaHomeOption: 'JDKVersion'
        jdkVersionOption: '1.8'
        jdkArchitectureOption: 'x64'
        publishJUnitResults: true
        testResultsFiles: '**/surefire-reports/TEST-*.xml'
        goals: 'package'
    - bash: ls -R $(System.DefaultWorkingDirectory)
    - task: CopyFiles@2
      inputs:
        SourceFolder: '$(System.DefaultWorkingDirectory)'
        Contents: '**'
        TargetFolder: '$(Build.ArtifactStagingDirectory)'
    - bash: ls -R $(Build.ArtifactStagingDirectory)
    - task: PublishBuildArtifacts@1
      inputs:
        PathtoPublish: '$(Build.ArtifactStagingDirectory)'
        ArtifactName: 'drop'
        publishLocation: 'Container'
- stage: Test
  jobs:
  - job: TestOnWindows
    steps:
    - script: echo Testing on Windows!
  - job: TestOnLinux
    steps:
    - script: echo Testing on Linux!
- stage: Deploy
  jobs:
  - job: Deploy
    steps:
    - script: echo Deploying the code!
    - bash: echo $(MyName)
```

### APIM
In APIM, to define Product and APIs

one for external

one for internal

and each Product/APIs contain many operations.

Regarding to eSmart, for the internal API call, it is required to group all the modules APIs into one Product which only allowed for internal call.

For external Call, AADBC and Open ID should be required.

### Resources

Site to Site Connection 

https://docs.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-howto-site-to-site-resource-manager-portal

Express Route Circuit 

https://docs.microsoft.com/en-us/azure/expressroute/expressroute-circuit-peerings

API Management with virtual network 

https://docs.microsoft.com/en-us/azure/api-management/api-management-using-with-vnet

Azure API Management by using Azure Automation 

https://docs.microsoft.com/en-us/azure/api-management/automation-manage-api-management

Azure API Management deployed to Internal Virtual Network 

https://docs.microsoft.com/en-us/azure/api-management/api-management-using-with-internal-vnet

Azure Point to Site VPN 

https://dotblogs.com.tw/jamesfu/2015/05/25/pointtosite

Create a Site to Site connection in Azure portal 

https://docs.microsoft.com/zh-tw/azure/vpn-gateway/vpn-gateway-howto-site-to-site-resource-manager-portal
