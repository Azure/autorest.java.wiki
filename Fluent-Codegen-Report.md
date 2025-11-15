Generated at 2025-11-15T19:10:10.547022

## Success (129)
<details>
<summary>RP count: 129</summary>

- EnterpriseKnowledgeGraph
- agricultureplatform
- apicenter
- appcomplianceautomation
- applicationinsights
- appplatform
- authorization
- automanage
- automation
- azuredatatransfer
- azureintegrationspaces
- azurestackhci
- batch
- billingbenefits
- carbon
- cloudhealth
- codesigning
- communication
- communitytraining
- compute
- computeschedule
- confidentialledger
- confluent
- connectedcache
- connectedvmware
- contosowidgetmanager
- dashboard
- databasefleetmanager
- databasewatcher
- datadog
- datalake-analytics
- dell
- devcenter
- deviceregistry
- deviceupdate
- devopsinfrastructure
- durabletask
- dynatrace
- edgemarketplace
- edgezones
- elastic
- eventgrid
- ews
- fist
- fluidrelay
- frontdoor
- github-network
- graphservicesprod
- hdinsight
- healthbot
- healthdataaiservices
- hybridaks
- hybridconnectivity
- hybridkubernetes
- hybridnetwork
- impact
- informatica
- iotoperationsdataprocessor
- iotoperationsmq
- iotoperationsorchestrator
- kubernetesruntime
- liftrarize
- liftrastronomer
- liftrhyperexecute
- liftrmongodb
- liftrneon
- liftrpinecone
- liftrqumulo
- liftrweightsandbiases
- managednetworkfabric
- manufacturingplatform
- mariadb
- marketplacecatalog
- migrate
- mission
- mobilenetwork
- mysqldiscovery
- networkcloud
- newrelic
- nginx
- oep
- offazurespringboot
- onlineexperimentation
- oracle
- orbital
- orbitalplanetarycomputer
- paloaltonetworks
- playwrighttesting
- policyinsights
- portal
- portalservices
- postgresql
- providerhub
- purestorage
- purview
- quantum
- recommendationsservice
- relationships
- reservations
- resources
- riskiq
- scom
- scvmm
- search
- security
- securityinsights
- servicelinker
- solutions
- sovereign
- sphere
- splitio
- sql
- standbypool
- storage
- storageactions
- storagediscovery
- storagemover
- streamanalytics
- subscription
- synapse
- syntex
- terraform
- testbase
- timeseriesinsights
- verifiedid
- vi
- voiceservices
- windowsesu
- workloads
</details>

## Failure at Codegen (0)

## Failure at Build (10)
- awsconnector
- azurearcdata
- cognitiveservices
- iotoperations
- keyvault
- kubernetesconfiguration
- machinelearningservices
- monitor
- network
- resourcegraph

## Logs
<details>
<summary>awsconnector</summary>

**stdout**
```
[INFO] Scanning for projects...
[INFO] 
[INFO] ----< com.azure.resourcemanager:azure-resourcemanager-awsconnector >----
[INFO] Building Microsoft Azure SDK for awsconnector Management 1.0.0-beta.1
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ azure-resourcemanager-awsconnector ---
[INFO] Copying 3 resources from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ azure-resourcemanager-awsconnector ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 2171 source files with javac [debug release 11 module-path] to target/classes
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-awsconnector/src/main/java/com/azure/resourcemanager/awsconnector/implementation/MicrosoftAwsConnectorImpl.java: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-awsconnector/src/main/java/com/azure/resourcemanager/awsconnector/implementation/MicrosoftAwsConnectorImpl.java uses or overrides a deprecated API.
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-awsconnector/src/main/java/com/azure/resourcemanager/awsconnector/implementation/MicrosoftAwsConnectorImpl.java: Recompile with -Xlint:deprecation for details.
[INFO] 
[INFO] --- build-helper:3.0.0:add-test-source (add-test-source) @ azure-resourcemanager-awsconnector ---
[INFO] Test Source directory: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-awsconnector/src/samples added.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ azure-resourcemanager-awsconnector ---
[INFO] skip non existing resourceDirectory /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-awsconnector/src/test/resources
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ azure-resourcemanager-awsconnector ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 1613 source files with javac [debug release 11 module-path] to target/test-classes
[INFO] 
[INFO] --- surefire:3.2.5:test (default-test) @ azure-resourcemanager-awsconnector ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ApplicationVersionLifecycleConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.299 s -- in com.azure.resourcemanager.awsconnector.generated.ApplicationVersionLifecycleConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfosListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.696 s -- in com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfosListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IpamOperatingRegionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.IpamOperatingRegionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OriginCustomHeaderTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.OriginCustomHeaderTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SageMakerNotebookInstanceSummaryTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.SageMakerNotebookInstanceSummaryTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcrImageDetailsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.042 s -- in com.azure.resourcemanager.awsconnector.generated.EcrImageDetailsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2ListenerListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2ListenerListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MetricTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.MetricTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EventBridgeConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.EventBridgeConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DeleteMarkerReplicationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.DeleteMarkerReplicationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.029 s -- in com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ResourceRecordSetFailoverEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.ResourceRecordSetFailoverEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CpuOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.CpuOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EstablishedMultiRegionAccessPointPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.EstablishedMultiRegionAccessPointPolicyTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StorageClassAnalysisTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.StorageClassAnalysisTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.GraphQLApiTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.GraphQLApiTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ResourceRecordSetRegionEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.ResourceRecordSetRegionEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcrImageDetailListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.awsconnector.generated.EcrImageDetailListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DynamoDBContinuousBackupsDescriptionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.DynamoDBContinuousBackupsDescriptionPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.FilterGroupTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.FilterGroupTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CertificateAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.CertificateAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkEnvironmentListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkEnvironmentListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcrRepositoryTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.EcrRepositoryTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LastRunErrorStatusCodeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.LastRunErrorStatusCodeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamGroupsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in com.azure.resourcemanager.awsconnector.generated.IamGroupsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsSsmInstanceInformationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.awsconnector.generated.AwsSsmInstanceInformationPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NetworkInterfaceCountRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.NetworkInterfaceCountRequestTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MetricStatTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.MetricStatTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EfsMountTargetListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.EfsMountTargetListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsDaxClusterPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.awsconnector.generated.AwsDaxClusterPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EfsMountTargetsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.EfsMountTargetsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.JobStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.JobStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ReferenceSetsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.ReferenceSetsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DynamoDBTableTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.DynamoDBTableTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SummaryStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SummaryStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TaskDefinitionPlacementConstraintTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.TaskDefinitionPlacementConstraintTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2RouteTableTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2RouteTableTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.FirewallPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.awsconnector.generated.FirewallPolicyTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProjectFileSystemLocationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ProjectFileSystemLocationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2ListenerTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2ListenerTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DestinationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.DestinationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProjectSourceVersionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.ProjectSourceVersionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFiltersListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.020 s -- in com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFiltersListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EfsMountTargetsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.EfsMountTargetsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ClusterStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ClusterStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ServiceRegistryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ServiceRegistryTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.VpcConfigAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.VpcConfigAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MutualAuthenticationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.MutualAuthenticationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DaxClustersGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.DaxClustersGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OffPeakWindowOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.OffPeakWindowOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AmdSevSnpSpecificationEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AmdSevSnpSpecificationEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RedshiftClusterParameterGroupTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.RedshiftClusterParameterGroupTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EfsFileSystemTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.EfsFileSystemTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ObjectLockRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.ObjectLockRuleTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SseDescriptionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.SseDescriptionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LifecyclePolicyAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.LifecyclePolicyAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProcessorFeatureTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.ProcessorFeatureTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProcessorFeatureAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ProcessorFeatureAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsDbSnapshotAttributesResultsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.awsconnector.generated.RdsDbSnapshotAttributesResultsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ArchitectureValuesEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.ArchitectureValuesEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsRdsDBSnapshotAttributesResultPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AwsRdsDBSnapshotAttributesResultPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2VolumeTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2VolumeTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OperationPreferencesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.OperationPreferencesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CapacityReservationPreferenceEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.CapacityReservationPreferenceEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFilterTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFilterTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstancesDistributionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.InstancesDistributionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ImageStateEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ImageStateEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CloudFormationStackSetTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.CloudFormationStackSetTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ScalingConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.ScalingConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RenewalEligibilityEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.RenewalEligibilityEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.KubernetesNetworkConfigResponseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.KubernetesNetworkConfigResponseTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmParametersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.019 s -- in com.azure.resourcemanager.awsconnector.generated.SsmParametersListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ReplicationTimeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.ReplicationTimeTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.GeoProximityLocationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.GeoProximityLocationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecorderInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecorderInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceCollectionTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceCollectionTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.VpcTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.VpcTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PrivateDnsNameOptionsResponseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.PrivateDnsNameOptionsResponseTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LambdaAuthorizerConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.LambdaAuthorizerConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NetworkBandwidthGbpsRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.NetworkBandwidthGbpsRequestTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InputFormatOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.InputFormatOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ContinuousBackupsStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.ContinuousBackupsStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.UserPausedDetailsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.UserPausedDetailsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Route53HostedZoneTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.Route53HostedZoneTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessControlPolicyListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessControlPolicyListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamGroupsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.awsconnector.generated.IamGroupsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcsClusterTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.EcsClusterTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.VpcDerivedInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.VpcDerivedInfoTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PlatformTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.PlatformTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SseStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SseStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.BackupPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.BackupPolicyTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributeListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributeListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StatefulEngineOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.StatefulEngineOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.VpcConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.VpcConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MacieAllowListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.MacieAllowListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ContainerDependencyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.ContainerDependencyTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DeviceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.DeviceTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.WafWebAclSummariesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.056 s -- in com.azure.resourcemanager.awsconnector.generated.WafWebAclSummariesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MemoryMiBRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.MemoryMiBRequestTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AliasTargetTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AliasTargetTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CorsConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.CorsConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SageMakerAppListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.awsconnector.generated.SageMakerAppListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsIamMfaDevicePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.AwsIamMfaDevicePropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AcmCertificateSummaryTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AcmCertificateSummaryTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TcpFlagFieldTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.TcpFlagFieldTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OriginGroupMemberTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.OriginGroupMemberTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ReplicationTimeValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ReplicationTimeValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MaximumExecutionFrequencyEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.MaximumExecutionFrequencyEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StatusTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.StatusTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RecorderStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.RecorderStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MethodSettingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.MethodSettingTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ApiGatewayStageListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.ApiGatewayStageListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.GeoRestrictionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.GeoRestrictionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsLogStreamListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.LogsLogStreamListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NetworkInterfaceStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.NetworkInterfaceStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DataResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.DataResourceTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AttributeDefinitionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AttributeDefinitionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ActionDefinitionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ActionDefinitionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RecordingModeOverrideTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RecordingModeOverrideTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummaryListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummaryListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AuthenticationTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.AuthenticationTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DeadLetterConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.DeadLetterConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ActionDefinitionAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ActionDefinitionAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceAttachmentEnaSrdUdpSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceAttachmentEnaSrdUdpSpecificationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.FilterTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.FilterTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceIpv6PrefixTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceIpv6PrefixTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OptionSettingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.OptionSettingTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.HostVolumePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.HostVolumePropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DeploymentAlarmsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.DeploymentAlarmsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2NetworkAclTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2NetworkAclTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamMfaDeviceTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IamMfaDeviceTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MonitoringTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.MonitoringTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LoadBalancerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LoadBalancerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticGpuAssociationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticGpuAssociationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TransitionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.TransitionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DomainEndpointOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.DomainEndpointOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ServiceSoftwareOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.awsconnector.generated.ServiceSoftwareOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2VpcListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2VpcListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.032 s -- in com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TargetHealthTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.TargetHealthTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EnclaveOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.EnclaveOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ScanStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ScanStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2VpcTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2VpcTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DataExportTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.DataExportTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ClusterStateChangeReasonCodeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ClusterStateChangeReasonCodeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ZoneAwarenessConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ZoneAwarenessConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LinuxParametersTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.LinuxParametersTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CapacityReservationSpecificationResponseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.CapacityReservationSpecificationResponseTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProposedMultiRegionAccessPointPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ProposedMultiRegionAccessPointPolicyTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogPublishingOptionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LogPublishingOptionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DefaultActionEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.DefaultActionEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsS3AccessPointPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.AwsS3AccessPointPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RecordingFrequencyEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.RecordingFrequencyEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EnhancedMetricsConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.EnhancedMetricsConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.FilterAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.FilterAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TargetDescriptionAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.TargetDescriptionAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SubscriptionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.SubscriptionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummariesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummariesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.WafWebAclSummariesCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.WafWebAclSummariesCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CloudTrailTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.CloudTrailTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EventCodeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.EventCodeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamGroupPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.IamGroupPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TotalLocalStorageGBRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.TotalLocalStorageGBRequestTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DaxClusterListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.DaxClusterListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PortMappingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.PortMappingTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RepoUpgradeOnBootEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.RepoUpgradeOnBootEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AddOnTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.AddOnTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ModifyingPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ModifyingPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AutoTuneOptionsOutputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.AutoTuneOptionsOutputTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsS3ControlMultiRegionAccessPointPolicyDocumentPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AwsS3ControlMultiRegionAccessPointPolicyDocumentPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.GroupIdentifierTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.GroupIdentifierTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.GrantTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.GrantTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LocationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LocationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MaxCountRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.MaxCountRuleTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2InstanceStatusTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2InstanceStatusTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummariesCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummariesCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ResourceSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.ResourceSpecTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.GraphQLApiIntrospectionConfigEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.GraphQLApiIntrospectionConfigEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AccessRulesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.AccessRulesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OperationDisplayTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.OperationDisplayTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CompliantSummaryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.CompliantSummaryTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OffPeakWindowTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.OffPeakWindowTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NetworkFirewallRuleGroupTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.NetworkFirewallRuleGroupTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmParameterInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SsmParameterInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmParametersCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.SsmParametersCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StatefulRuleGroupReferenceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.StatefulRuleGroupReferenceTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessPointsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessPointsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsIamGroupPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsIamGroupPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.HostEntryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.HostEntryTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DimensionAutoGenerated3Tests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.DimensionAutoGenerated3Tests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ApiGatewayRestApiTagsUpdateTests
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.010 s <<< FAILURE! -- in com.azure.resourcemanager.awsconnector.generated.ApiGatewayRestApiTagsUpdateTests
[ERROR] com.azure.resourcemanager.awsconnector.generated.ApiGatewayRestApiTagsUpdateTests.testDeserialize -- Time elapsed: 0.005 s <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <fakeTokenPlaceholder> but was: <eo>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at com.azure.resourcemanager.awsconnector@1.0.0-beta.1/com.azure.resourcemanager.awsconnector.generated.ApiGatewayRestApiTagsUpdateTests.testDeserialize(ApiGatewayRestApiTagsUpdateTests.java:19)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamInstanceProfilesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.awsconnector.generated.IamInstanceProfilesListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CfnKubernetesAuditLogsConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.CfnKubernetesAuditLogsConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PortTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.PortTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PointInTimeRecoveryStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PointInTimeRecoveryStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.VCpuCountRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.VCpuCountRequestTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ResolverLevelMetricsBehaviorEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ResolverLevelMetricsBehaviorEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DeploymentStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.DeploymentStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PingStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.PingStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProjectArtifactsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.ProjectArtifactsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LifecyclePolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LifecyclePolicyTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DeviceTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.DeviceTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessPointTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessPointTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.BatchReportModeTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.BatchReportModeTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SourceAuthTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.SourceAuthTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AcceleratorTotalMemoryMiBRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AcceleratorTotalMemoryMiBRequestTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SoftwareUpdateOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SoftwareUpdateOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApiInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApiInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EventSelectorTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.EventSelectorTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PrivateIpAddressSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.PrivateIpAddressSpecificationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ipv6PrefixSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Ipv6PrefixSpecificationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.HostedZoneConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.HostedZoneConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProductCodeValuesEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ProductCodeValuesEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessControlPolicyTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessControlPolicyTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EphemeralStorageAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.EphemeralStorageAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummaryTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummaryTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IpamTierEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IpamTierEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamInstanceProfilesCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.IamInstanceProfilesCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OwnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.OwnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessControlPoliciesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessControlPoliciesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsElasticLoadBalancingv2TargetHealthDescriptionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsElasticLoadBalancingv2TargetHealthDescriptionPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AccessLogSettingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AccessLogSettingTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFilterPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFilterPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplatesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplatesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DimensionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.DimensionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessPointListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessPointListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ResourceRequirementTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ResourceRequirementTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3BucketDefinitionForJobTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.S3BucketDefinitionForJobTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DBSnapshotAttributeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.DBSnapshotAttributeTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CfnFeatureAdditionalConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CfnFeatureAdditionalConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InferenceAcceleratorTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.InferenceAcceleratorTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.UpdateConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.UpdateConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LoggingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LoggingTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EfsMountTargetsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.EfsMountTargetsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StorageTierEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.StorageTierEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2SecurityGroupTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2SecurityGroupTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DimensionAutoGenerated2Tests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.DimensionAutoGenerated2Tests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SnapshotOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.SnapshotOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamGroupTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IamGroupTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AuthTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AuthTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OidcTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.OidcTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SeveritySummaryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SeveritySummaryTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ComplianceStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ComplianceStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticInferenceAcceleratorAssociationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticInferenceAcceleratorAssociationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceMaintenanceOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceMaintenanceOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EnvironmentTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.EnvironmentTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DaxClustersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.awsconnector.generated.DaxClustersListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.WindowStartTimeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.WindowStartTimeTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsSnsSubscriptionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsSnsSubscriptionPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DBInstanceRoleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.DBInstanceRoleTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NodeToNodeEncryptionOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.NodeToNodeEncryptionOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsWafWebAclSummaryPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsWafWebAclSummaryPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MatchAttributesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.MatchAttributesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcrImageDetailInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.EcrImageDetailInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2ListenersGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2ListenersGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DynamoDBContinuousBackupsDescriptionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.DynamoDBContinuousBackupsDescriptionInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MixedInstancesPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.MixedInstancesPolicyTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LoggingAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.LoggingAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsDBSnapshotAttributesResultPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.RdsDBSnapshotAttributesResultPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceMetadataTagsStateEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceMetadataTagsStateEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsLogGroupTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LogsLogGroupTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.WebhookBuildTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.WebhookBuildTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.UserIdGroupPairTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.UserIdGroupPairTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceMetadataProtocolStateEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceMetadataProtocolStateEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NetworkConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.NetworkConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmParameterTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SsmParameterTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProjectVisibilityTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ProjectVisibilityTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ArchiveRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ArchiveRuleTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EnvironmentTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.EnvironmentTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OperationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.OperationInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ComplianceSeverityEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ComplianceSeverityEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ArtifactNamespaceEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ArtifactNamespaceEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsEc2AccountAttributePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsEc2AccountAttributePropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DomainProcessingStatusTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.DomainProcessingStatusTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamInstanceProfilesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.IamInstanceProfilesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OperationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.OperationsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AccessAnalyzerListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.awsconnector.generated.AccessAnalyzerListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3BucketPoliciesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.S3BucketPoliciesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFilterInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFilterInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LightsailBucketTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LightsailBucketTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RuntimeManagementConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.RuntimeManagementConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ClusterIssueCodeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ClusterIssueCodeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2RouteTableListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2RouteTableListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.UlimitTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.UlimitTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessControlPoliciesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessControlPoliciesListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.FirelensConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.FirelensConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DatabaseMigrationServiceReplicationInstanceTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.DatabaseMigrationServiceReplicationInstanceTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AvailabilityZoneTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AvailabilityZoneTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CustomOriginConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.CustomOriginConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.BucketOwnerAccessEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.BucketOwnerAccessEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PublicAccessBlockConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.PublicAccessBlockConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DataSourceLevelMetricsBehaviorEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.DataSourceLevelMetricsBehaviorEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TargetGroupTupleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.TargetGroupTupleTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.HeaderTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.HeaderTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamMfaDevicesCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.IamMfaDevicesCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OperationLevelMetricsConfigEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.OperationLevelMetricsConfigEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.VpcConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.VpcConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CoordinatesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CoordinatesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CertificateStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.CertificateStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsMetricFiltersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in com.azure.resourcemanager.awsconnector.generated.LogsMetricFiltersListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CfnMalwareProtectionConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.CfnMalwareProtectionConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2KeyPairTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2KeyPairTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecordersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecordersListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsMetricFilterTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LogsMetricFilterTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NoncurrentVersionTransitionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.NoncurrentVersionTransitionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3BucketPoliciesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.S3BucketPoliciesListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RecordingStrategyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RecordingStrategyTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsRoute53DomainsDomainSummaryPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AwsRoute53DomainsDomainSummaryPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceBootModeValuesEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceBootModeValuesEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsLogStreamTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LogsLogStreamTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DynamoDbContinuousBackupsDescriptionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.DynamoDbContinuousBackupsDescriptionsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecordersCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecordersCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamGroupInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IamGroupInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.VersioningConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.VersioningConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ForwardConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ForwardConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DaxClusterPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.DaxClusterPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2LoadBalancerTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2LoadBalancerTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SnapshotStateEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SnapshotStateEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsIamAccessKeyLastUsedPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.AwsIamAccessKeyLastUsedPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AddressTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.AddressTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.KmsAliasTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.KmsAliasTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.VolumeFromTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.VolumeFromTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsIamInstanceProfilePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsIamInstanceProfilePropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PlacementConstraintTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.PlacementConstraintTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsCodeBuildSourceCredentialsInfoPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsCodeBuildSourceCredentialsInfoPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.FileSystemConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.FileSystemConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApiListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApiListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsDBInstanceTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RdsDBInstanceTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LaunchTemplateOverridesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LaunchTemplateOverridesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceNetworkInterfaceAssociationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceNetworkInterfaceAssociationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsDbSnapshotAttributesResultsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.RdsDbSnapshotAttributesResultsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ResourceRecordTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ResourceRecordTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsEventSubscriptionTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RdsEventSubscriptionTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ChangeProgressDetailsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.ChangeProgressDetailsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EmrClusterTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.EmrClusterTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributesListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PublicAccessBlockConfigurationAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.PublicAccessBlockConfigurationAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ImageScanningConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ImageScanningConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributeTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributeTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceRoleTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceRoleTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsMetricFiltersCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.awsconnector.generated.LogsMetricFiltersCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamServerCertificateTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.IamServerCertificateTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NotebookInstanceStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.NotebookInstanceStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ServiceConnectClientAliasTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.ServiceConnectClientAliasTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ServerTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ServerTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcrImageDetailTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.EcrImageDetailTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceStatusSummaryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceStatusSummaryTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SamlIdpTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SamlIdpTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3BucketPolicyPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.S3BucketPolicyPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsDbSnapshotAttributesResultsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.RdsDbSnapshotAttributesResultsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.WafWebAclSummariesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.WafWebAclSummariesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SubnetMappingAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SubnetMappingAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.WafWebAclSummaryPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.WafWebAclSummaryPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplatesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplatesListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OriginGroupMembersTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.OriginGroupMembersTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.HypervisorTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.HypervisorTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ApplicationResourceLifecycleConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ApplicationResourceLifecycleConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceIpv6AddressTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceIpv6AddressTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ComputeTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.ComputeTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TargetDescriptionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.TargetDescriptionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProjectSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.ProjectSourceTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PlacementGroupConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.PlacementGroupConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFiltersGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFiltersGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceAttachmentEnaSrdSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceAttachmentEnaSrdSpecificationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ScaleDownBehaviorEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ScaleDownBehaviorEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SqsQueueTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SqsQueueTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MacieAllowListTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.MacieAllowListTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RedshiftClusterParameterGroupListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.awsconnector.generated.RedshiftClusterParameterGroupListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.GitSubmodulesConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.GitSubmodulesConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.FieldLogLevelEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.FieldLogLevelEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsDBClusterTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.RdsDBClusterTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RecordingGroupTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.RecordingGroupTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SourceSelectionCriteriaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.SourceSelectionCriteriaTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2SecurityGroupListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2SecurityGroupListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplatePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplatePropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LambdaFunctionAssociationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LambdaFunctionAssociationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Cfns3LogsConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Cfns3LogsConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsLogStreamsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.awsconnector.generated.LogsLogStreamsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3BucketPolicyTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.S3BucketPolicyTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AnomalyDetectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AnomalyDetectionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StatelessRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.StatelessRuleTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AccessAnalyzerTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AccessAnalyzerTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ViewerCertificateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.ViewerCertificateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ClusterSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.ClusterSettingsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ObjectLockConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ObjectLockConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcsClusterListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.EcsClusterListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AuthenticateCognitoConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AuthenticateCognitoConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ExportSourceTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ExportSourceTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamPasswordPolicyTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IamPasswordPolicyTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2ListenersCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2ListenersCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StatusTypeEnumValueAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.StatusTypeEnumValueAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessPointInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessPointInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TargetGroupStickinessConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.TargetGroupStickinessConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsConfigStatusTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.LogsConfigStatusTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DomainTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.DomainTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProvisionedThroughputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ProvisionedThroughputTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsEventSubscriptionListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.RdsEventSubscriptionListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CapacityReservationTargetResponseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CapacityReservationTargetResponseTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ResourceTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ResourceTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.WafWebAclSummaryListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.WafWebAclSummaryListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ArtifactsTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ArtifactsTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamRoleTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IamRoleTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplateListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplateListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsSsmResourceComplianceSummaryItemPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsSsmResourceComplianceSummaryItemPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigServiceDeliveryChannelTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigServiceDeliveryChannelTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CustomActionAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CustomActionAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamInstanceProfileAutoGeneratedInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IamInstanceProfileAutoGeneratedInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InventoryConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.InventoryConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CloudFrontDistributionTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.CloudFrontDistributionTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.VpcConfigResponseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.VpcConfigResponseTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcsServiceTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.EcsServiceTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LaunchTemplateSpecificationAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LaunchTemplateSpecificationAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DeploymentTargetsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.DeploymentTargetsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsLogStreamsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.LogsLogStreamsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.WafWebAclSummaryTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.WafWebAclSummaryTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EfsMountTargetsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.EfsMountTargetsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsMetricFiltersListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.LogsMetricFiltersListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LoggingConfigAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LoggingConfigAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ClusterStateEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ClusterStateEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CustomActionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.CustomActionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TenancyEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.TenancyEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DynamoDbContinuousBackupsDescriptionsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.DynamoDbContinuousBackupsDescriptionsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceMaintenancePolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceMaintenancePolicyTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AccessControlTranslationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AccessControlTranslationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EbsOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.EbsOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamVirtualMfaDeviceTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IamVirtualMfaDeviceTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LogsConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DaxClustersListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.awsconnector.generated.DaxClustersListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecorderTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecorderTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ArtifactPackagingEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ArtifactPackagingEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceBlockDeviceMappingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceBlockDeviceMappingTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplatesCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplatesCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EbsInstanceBlockDeviceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.EbsInstanceBlockDeviceTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.KernelCapabilitiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.KernelCapabilitiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsLogStreamsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.LogsLogStreamsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ReplicationPendingModifiedValuesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ReplicationPendingModifiedValuesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LegacyS3OriginTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LegacyS3OriginTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TimeToLiveSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.TimeToLiveSpecificationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.GuardDutyDetectorListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.GuardDutyDetectorListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2VpcEndpointTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplateInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplateInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ScalingConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ScalingConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ImageScanStatusTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ImageScanStatusTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApisListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApisListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DaxClusterTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.DaxClusterTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ReplicationSubnetGroupTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ReplicationSubnetGroupTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.EndpointTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NetworkFirewallRuleGroupListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.NetworkFirewallRuleGroupListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessControlPolicyInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessControlPolicyInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IpRangeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IpRangeTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RestrictionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RestrictionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2NetworkAclListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2NetworkAclListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProxyConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ProxyConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ActionConditionModelPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ActionConditionModelPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3KeyFilterTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.S3KeyFilterTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AccelerateConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.AccelerateConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceNetworkInterfaceAttachmentTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceNetworkInterfaceAttachmentTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApisListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApisListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ImageConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ImageConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.KeyAlgorithmEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.KeyAlgorithmEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NetworkFirewallListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.NetworkFirewallListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2AddressListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2AddressListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceIpv4PrefixTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceIpv4PrefixTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EksNodegroupTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.EksNodegroupTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummariesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummariesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OrganizationsAccountListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.OrganizationsAccountListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MetricDataQueryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.MetricDataQueryTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3BucketPolicyListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.S3BucketPolicyListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LightsailInstanceTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LightsailInstanceTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.GranteeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.GranteeTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NotificationConfigurationAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.NotificationConfigurationAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DBClusterRoleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.DBClusterRoleTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StatefulRuleGroupOverrideTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.StatefulRuleGroupOverrideTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.WebhookFilterTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.WebhookFilterTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessPointsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessPointsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.BatchRestrictionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.BatchRestrictionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsDBSnapshotAttributesResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RdsDBSnapshotAttributesResultInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsConfigServiceConfigurationRecorderPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsConfigServiceConfigurationRecorderPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecorderListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecorderListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcrImageDetailsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.EcrImageDetailsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.GuardDutyDetectorTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.GuardDutyDetectorTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.WebhookFilterTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.WebhookFilterTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InsightSelectorTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.InsightSelectorTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SecretsManagerSecretTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SecretsManagerSecretTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceMetadataEndpointStateEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceMetadataEndpointStateEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EndpointAutoGenerated2Tests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.EndpointAutoGenerated2Tests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsLogStreamPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LogsLogStreamPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ContributorInsightsSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ContributorInsightsSpecificationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CfnScanEc2InstanceWithFindingsConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CfnScanEc2InstanceWithFindingsConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CloudWatchLogsConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CloudWatchLogsConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InitiatedByEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.InitiatedByEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DaxClustersCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.DaxClustersCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ResourcePolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ResourcePolicyTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcrImageDetailsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.EcrImageDetailsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CsvTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CsvTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsMetricFilterListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.LogsMetricFilterListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SnapStartResponseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.SnapStartResponseTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.HealthCheckTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.HealthCheckTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamMfaDeviceListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.IamMfaDeviceListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.GraphQLApiVisibilityEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.GraphQLApiVisibilityEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2SnapshotTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2SnapshotTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.BuildStatusConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.BuildStatusConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessControlPolicyPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessControlPolicyPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StatelessRulesAndCustomActionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.StatelessRulesAndCustomActionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.BootModeValuesEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.BootModeValuesEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogSetupTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LogSetupTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ServerlessV2ScalingConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.ServerlessV2ScalingConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CredentialProviderTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.CredentialProviderTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsExportTaskTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RdsExportTaskTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PartitionedPrefixTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PartitionedPrefixTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DaxClusterInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.DaxClusterInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplatesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplatesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Macie2JobSummaryTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.Macie2JobSummaryTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ColdStorageOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.ColdStorageOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CertificateDetailsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.CertificateDetailsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamGroupsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.IamGroupsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SubnetTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SubnetTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DeploymentControllerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.DeploymentControllerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfosGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfosGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.FunctionAssociationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.FunctionAssociationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OwnershipControlsRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.OwnershipControlsRuleTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ExclusionByResourceTypesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ExclusionByResourceTypesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TracingConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.TracingConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EnvironmentVariableTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.EnvironmentVariableTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LegacyCustomOriginTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LegacyCustomOriginTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.VirtualizationTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.VirtualizationTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PolicyTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2IpamListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2IpamListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IpPermissionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.IpPermissionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LaunchTemplateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.LaunchTemplateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.UnusedAccessConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.UnusedAccessConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OriginAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.OriginAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfosListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfosListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.HibernationOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.HibernationOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ipv6RangeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Ipv6RangeTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamAccessKeyMetadataTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IamAccessKeyMetadataTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamInstanceProfilesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.IamInstanceProfilesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DockerVolumeConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.DockerVolumeConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SnsTopicTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.SnsTopicTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3OriginConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.S3OriginConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummariesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummariesListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OpenSearchPartitionInstanceTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.OpenSearchPartitionInstanceTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AutoTuneStateEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.AutoTuneStateEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SubnetMappingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SubnetMappingTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IdentityTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DeploymentCircuitBreakerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.DeploymentCircuitBreakerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsLambdaFunctionCodeLocationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsLambdaFunctionCodeLocationPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AuthenticationModeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AuthenticationModeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ApplicationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ApplicationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsDbSnapshotAttributesResultsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.RdsDbSnapshotAttributesResultsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AdvancedEventSelectorTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.AdvancedEventSelectorTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AutoScalingGroupListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.019 s -- in com.azure.resourcemanager.awsconnector.generated.AutoScalingGroupListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RuntimePlatformTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RuntimePlatformTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CloudFormationStackListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 s -- in com.azure.resourcemanager.awsconnector.generated.CloudFormationStackListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CloudWatchAlarmListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.awsconnector.generated.CloudWatchAlarmListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PolicyAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.PolicyAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TargetHealthStateEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.TargetHealthStateEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributePropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsS3BucketPolicyPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsS3BucketPolicyPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NotificationConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.NotificationConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PermissionEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PermissionEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AccountAttributeValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AccountAttributeValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NetworkFirewallPolicyTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.NetworkFirewallPolicyTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfosCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfosCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessPointsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessPointsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CanarySettingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CanarySettingTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CloudFormationStackTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.CloudFormationStackTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RRTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.RRTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SystemControlTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SystemControlTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.FieldToMatchTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.FieldToMatchTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SnapStartTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.SnapStartTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NoncurrentVersionExpirationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.NoncurrentVersionExpirationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConnectionTrackingSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.ConnectionTrackingSpecificationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmParameterPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SsmParameterPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstancePrivateIpAddressTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.InstancePrivateIpAddressTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfoTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfoTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3BucketTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.S3BucketTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigChangeStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigChangeStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NetworkFirewallTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.NetworkFirewallTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EfsMountTargetPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.EfsMountTargetPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ImageScanFindingsSummaryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.ImageScanFindingsSummaryTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmParameterListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SsmParameterListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2AddressTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2AddressTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsEcrImageDetailPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AwsEcrImageDetailPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CfnFeatureConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.CfnFeatureConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamMfaDeviceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IamMfaDeviceInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CfnDataSourceConfigurationsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.CfnDataSourceConfigurationsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PointInTimeRecoverySpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.PointInTimeRecoverySpecificationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IamAccessKeyLastUsedListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsOrganizationsOrganizationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsOrganizationsOrganizationPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CloudWatchAlarmTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.CloudWatchAlarmTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsElasticBeanstalkApplicationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AwsElasticBeanstalkApplicationPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OperationListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.OperationListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PortSetTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PortSetTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StatusNameEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.StatusNameEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NonCompliantSummaryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.NonCompliantSummaryTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkEnvironmentTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkEnvironmentTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ControlPlanePlacementResponseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ControlPlanePlacementResponseTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PublishMetricActionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.PublishMetricActionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProjectBuildBatchConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.ProjectBuildBatchConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EndpointAutoGenerated3Tests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.EndpointAutoGenerated3Tests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AnomalyResultEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AnomalyResultEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LogConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceIpv6AddressAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceIpv6AddressAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsDBSnapshotAttributesResultTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.RdsDBSnapshotAttributesResultTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SourceTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SourceTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CodeBuildProjectTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CodeBuildProjectTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceRequirementsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceRequirementsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmParametersListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.SsmParametersListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessPointsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessPointsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LaunchTemplateSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LaunchTemplateSpecificationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LambdaFunctionTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LambdaFunctionTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LabelNameConditionModelPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LabelNameConditionModelPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProjectFleetTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ProjectFleetTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StreamSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.StreamSpecificationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EfsMountTargetTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.EfsMountTargetTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PlatformValuesEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.PlatformValuesEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ImagePullCredentialsTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ImagePullCredentialsTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsMetricFilterInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.LogsMetricFilterInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CertificateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.CertificateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2ListenersListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2ListenersListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DynamoDBContinuousBackupsDescriptionListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.DynamoDBContinuousBackupsDescriptionListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PropertyValueTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PropertyValueTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.FilterRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.FilterRuleTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ServiceConnectTlsCertificateAuthorityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ServiceConnectTlsCertificateAuthorityTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ClusterConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ClusterConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CloudFormationStackSetListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.CloudFormationStackSetListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TargetObjectKeyFormatTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.TargetObjectKeyFormatTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AdvancedFieldSelectorTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AdvancedFieldSelectorTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SourceConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SourceConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MaxAgeRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.MaxAgeRuleTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TmpfsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.TmpfsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EnvironmentVariableTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.EnvironmentVariableTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsLogStreamInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LogsLogStreamInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SecretTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SecretTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2LoadBalancerListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2LoadBalancerListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2VpcPeeringConnectionListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2VpcPeeringConnectionListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DestinationOptionsModelPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.DestinationOptionsModelPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SourceAuthTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SourceAuthTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SecurityGroupMembershipTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SecurityGroupMembershipTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StopEc2InstanceOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.StopEc2InstanceOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.UserPoolConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.UserPoolConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2SubnetTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2SubnetTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2TargetGroupTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2TargetGroupTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsSsmParameterPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsSsmParameterPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AcceleratorCountRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AcceleratorCountRequestTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PlacementGroupStrategyEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PlacementGroupStrategyEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.HttpTokensStateEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.HttpTokensStateEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AbortIncompleteMultipartUploadTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AbortIncompleteMultipartUploadTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RuleDefinitionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RuleDefinitionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ipv4PrefixSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Ipv4PrefixSpecificationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RedshiftClusterTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.RedshiftClusterTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsWafv2LoggingConfigurationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsWafv2LoggingConfigurationPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceStateNameEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceStateNameEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AutoScalingGroupTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AutoScalingGroupTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2VpcPeeringConnectionTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2VpcPeeringConnectionTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2ImageTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2ImageTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFilterListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFilterListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFiltersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFiltersListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SimpleCriterionKeyForJobEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SimpleCriterionKeyForJobEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceStatusDetailsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceStatusDetailsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AuthorizationConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AuthorizationConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcsServiceListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.029 s -- in com.azure.resourcemanager.awsconnector.generated.EcsServiceListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DynamoDbContinuousBackupsDescriptionsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.DynamoDbContinuousBackupsDescriptionsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfoListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfoListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2ListenersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingV2ListenersListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamInstanceProfilePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IamInstanceProfilePropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.Wafv2LoggingConfigurationsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.KinesisStreamSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.KinesisStreamSpecificationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.JobComparatorEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.JobComparatorEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecorderPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecorderPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.HardwareTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.HardwareTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2NetworkInterfaceListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2NetworkInterfaceListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsVpcConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsVpcConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ParameterAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.ParameterAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IpAddressTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IpAddressTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CookiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.CookiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkApplicationListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.HostnameTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.HostnameTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.SsmResourceComplianceSummaryItemsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2IpamTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2IpamTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcrImageDetailsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.EcrImageDetailsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CacheTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.CacheTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamInstanceProfileListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IamInstanceProfileListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2FlowLogTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2FlowLogTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessControlPoliciesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessControlPoliciesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TierAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.TierAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TpmSupportValuesEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.TpmSupportValuesEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RedirectAllRequestsToTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RedirectAllRequestsToTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3LogsConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.S3LogsConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessControlPoliciesCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessControlPoliciesCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TlsSecurityPolicyEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.TlsSecurityPolicyEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsIamPolicyVersionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsIamPolicyVersionPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TieringTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.TieringTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.JobTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.JobTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ComplianceExecutionSummaryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ComplianceExecutionSummaryTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IpSetTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.IpSetTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MitigationInEffectEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.MitigationInEffectEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsS3AccessControlPolicyPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.AwsS3AccessControlPolicyPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OutpostConfigResponseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.OutpostConfigResponseTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TimeoutConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.TimeoutConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3BucketPoliciesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.S3BucketPoliciesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PointInTimeRecoveryDescriptionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PointInTimeRecoveryDescriptionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.WafWebAclSummariesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.WafWebAclSummariesListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfoPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfoPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.VolumeTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.VolumeTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.WafWebAclSummaryInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.WafWebAclSummaryInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsMetricFiltersGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LogsMetricFiltersGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsAppSyncGraphqlApiPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsAppSyncGraphqlApiPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CorsRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.CorsRuleTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IpamStateEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.IpamStateEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StatusCodesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.StatusCodesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ServiceConnectDefaultsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ServiceConnectDefaultsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IpSetReferenceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IpSetReferenceTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecordersListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecordersListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummaryInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummaryInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DiskTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.DiskTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributeInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributeInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProjectBadgeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ProjectBadgeTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SecretsManagerResourcePolicyTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SecretsManagerResourcePolicyTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcrImageDetailPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.EcrImageDetailPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SingleHeaderModelPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SingleHeaderModelPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2NetworkInterfaceTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2NetworkInterfaceTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3BucketPolicyInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.S3BucketPolicyInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamInstanceProfileTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IamInstanceProfileTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.S3ControlMultiRegionAccessPointPolicyDocumentsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecordersGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecordersGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RecordingStrategyTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RecordingStrategyTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AutoDeploymentTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AutoDeploymentTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.KeyValuePairTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.KeyValuePairTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PlacementStrategyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PlacementStrategyTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CidrRoutingConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CidrRoutingConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EnvironmentFileTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.EnvironmentFileTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MonthlyTransferTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.MonthlyTransferTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CognitoUserPoolConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.CognitoUserPoolConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AutoSnapshotAddOnTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AutoSnapshotAddOnTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamMfaDevicesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IamMfaDevicesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AttachmentStatusEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.AttachmentStatusEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcsTaskDefinitionListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.033 s -- in com.azure.resourcemanager.awsconnector.generated.EcsTaskDefinitionListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsLogsLogStreamPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsLogsLogStreamPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NetworkFirewallPolicyListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.NetworkFirewallPolicyListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.QueryLoggingConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.QueryLoggingConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsLogsSubscriptionFilterPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsLogsSubscriptionFilterPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SageMakerAppTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SageMakerAppTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConditionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ConditionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MonitoringStateEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.awsconnector.generated.MonitoringStateEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ReplicaModificationsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.ReplicaModificationsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AccessConfigResponseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AccessConfigResponseTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Route53ResourceRecordSetTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.Route53ResourceRecordSetTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.LambdaFunctionCodeLocationsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ClusterEndpointEncryptionTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ClusterEndpointEncryptionTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApiPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApiPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionsCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.SnsSubscriptionsCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigurationOptionSettingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigurationOptionSettingTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EndpointConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.EndpointConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OpenSearchDomainStatusTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.OpenSearchDomainStatusTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DynamoDBContinuousBackupsDescriptionTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.DynamoDBContinuousBackupsDescriptionTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ImageTypeValuesEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ImageTypeValuesEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamMfaDevicePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IamMfaDevicePropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.FileSystemProtectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.FileSystemProtectionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Route53HostedZoneListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.Route53HostedZoneListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SsmInstanceInformationListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MetricsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.MetricsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CloudFrontDistributionListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.awsconnector.generated.CloudFrontDistributionListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CapacityProviderStrategyItemTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CapacityProviderStrategyItemTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CfnKubernetesConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CfnKubernetesConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApisCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApisCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DefaultRetentionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.DefaultRetentionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsEfsMountTargetPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.AwsEfsMountTargetPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3AccessPointPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.S3AccessPointPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LifecycleHookSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LifecycleHookSpecificationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApisGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApisGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2SubnetListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2SubnetListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EphemeralStorageTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.EphemeralStorageTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.KmsKeyTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.KmsKeyTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsDBSnapshotAttributesResultListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RdsDBSnapshotAttributesResultListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PlacementTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PlacementTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NetworkingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.NetworkingTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsLogStreamsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LogsLogStreamsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RdsDBSnapshotTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.RdsDBSnapshotTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ReadEndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ReadEndpointTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RecordingModeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RecordingModeTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RuleVariablesModelTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RuleVariablesModelTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigSnapshotDeliveryPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigSnapshotDeliveryPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.NodeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.NodeTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.awsconnector.generated.IamPolicyVersionsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RulesSourceListTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.awsconnector.generated.RulesSourceListTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2FlowLogListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2FlowLogListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SseKmsEncryptedObjectsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SseKmsEncryptedObjectsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceAutoRecoveryStateEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceAutoRecoveryStateEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamGroupsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.IamGroupsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ImdsSupportValuesEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ImdsSupportValuesEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.TypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsDynamoDBContinuousBackupsDescriptionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsDynamoDBContinuousBackupsDescriptionPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ParameterGroupStatusTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.ParameterGroupStatusTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MetricsCollectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.MetricsCollectionTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CognitoOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CognitoOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticLoadBalancingv2TargetHealthDescriptionsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.VpcSecurityGroupMembershipTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.VpcSecurityGroupMembershipTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceNetworkInterfaceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceNetworkInterfaceTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamRoleListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.IamRoleListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamMfaDevicesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.IamMfaDevicesListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ProjectCacheTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ProjectCacheTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.RuleVariablesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.RuleVariablesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ActiveModelTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ActiveModelTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApiTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AppSyncGraphqlApiTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MountPointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.MountPointTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SseTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.SseTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceMetadataOptionsStateEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceMetadataOptionsStateEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AdditionalAuthenticationProviderTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AdditionalAuthenticationProviderTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OrganizationsAccountTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.OrganizationsAccountTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummaryPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.Route53DomainsDomainSummaryPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFiltersCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LogsSubscriptionFiltersCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StatefulRuleOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.StatefulRuleOptionsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EcsTaskDefinitionTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.EcsTaskDefinitionTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamInstanceProfileTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IamInstanceProfileTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ApiGatewayStageTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ApiGatewayStageTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IpFamilyEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IpFamilyEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributesCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.Ec2AccountAttributesCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PublishMetricActionAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PublishMetricActionAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DynamoDbContinuousBackupsDescriptionsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.DynamoDbContinuousBackupsDescriptionsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecorderStatusTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ConfigServiceConfigurationRecorderStatusTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LoggingConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.LoggingConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsElasticBeanstalkConfigurationTemplatePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsElasticBeanstalkConfigurationTemplatePropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.MemoryGiBPerVCpuRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.MemoryGiBPerVCpuRequestTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.OrganizationsOrganizationsListMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.DeploymentConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.DeploymentConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.BaselineEbsBandwidthMbpsRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.BaselineEbsBandwidthMbpsRequestTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LoggingFilterModelPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LoggingFilterModelPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamVirtualMfaDeviceListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.IamVirtualMfaDeviceListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfoInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.CodeBuildSourceCredentialsInfoInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PrefixListIdTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PrefixListIdTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EfsMountTargetInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.EfsMountTargetInnerTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LightsailBucketListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.awsconnector.generated.LightsailBucketListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ConnectionTrackingSpecificationResponseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ConnectionTrackingSpecificationResponseTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplateTagsUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.ElasticBeanstalkConfigurationTemplateTagsUpdateTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamMfaDevicesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.IamMfaDevicesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.CertificateTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.CertificateTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PrivateDnsNameOptionsOnLaunchModelPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PrivateDnsNameOptionsOnLaunchModelPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.SsmParametersGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.SsmParametersGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.IamGroupListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.IamGroupListResultTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.FileSystemTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.FileSystemTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.ClusterTimelineTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.ClusterTimelineTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceLifecycleTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceLifecycleTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.AwsEc2VpcEndpointPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.AwsEc2VpcEndpointPropertiesTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.EndpointAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.EndpointAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OpenSearchWarmPartitionInstanceTypeEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.OpenSearchWarmPartitionInstanceTypeEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OpenIdConnectConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.OpenIdConnectConfigTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.S3BucketPoliciesCreateOrReplaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.awsconnector.generated.S3BucketPoliciesCreateOrReplaceMockTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.PortRangeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.PortRangeTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.StatelessRuleGroupReferenceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.StatelessRuleGroupReferenceTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.InstanceAggregatedAssociationOverviewTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.InstanceAggregatedAssociationOverviewTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.TargetHealthReasonEnumValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.TargetHealthReasonEnumValueTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OwnershipControlsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.awsconnector.generated.OwnershipControlsTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.LicenseConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.awsconnector.generated.LicenseConfigurationTests
[INFO] Running com.azure.resourcemanager.awsconnector.generated.OriginShieldTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.awsconnector.generated.OriginShieldTests
[INFO] 
[INFO] Results:
[INFO] 
[ERROR] Failures: 
[ERROR]   ApiGatewayRestApiTagsUpdateTests.testDeserialize:19 expected: <fakeTokenPlaceholder> but was: <eo>
[INFO] 
[ERROR] Tests run: 1743, Failures: 1, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  31.358 s
[INFO] Finished at: 2025-11-15T18:11:27Z
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.2.5:test (default-test) on project azure-resourcemanager-awsconnector: There are test failures.
[ERROR] 
[ERROR] Please refer to /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-awsconnector/target/surefire-reports for the individual test results.
[ERROR] Please refer to dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.
[ERROR] -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

```
**stderr**
```
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.

```
</details>

<details>
<summary>azurearcdata</summary>

**stdout**
```
[INFO] Scanning for projects...
[INFO] 
[INFO] ----< com.azure.resourcemanager:azure-resourcemanager-azurearcdata >----
[INFO] Building Microsoft Azure SDK for AzureArcData Management 1.0.0-beta.1
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ azure-resourcemanager-azurearcdata ---
[INFO] Copying 3 resources from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ azure-resourcemanager-azurearcdata ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 294 source files with javac [debug release 11 module-path] to target/classes
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-azurearcdata/src/main/java/com/azure/resourcemanager/azurearcdata/implementation/AzureArcDataManagementClientImpl.java: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-azurearcdata/src/main/java/com/azure/resourcemanager/azurearcdata/implementation/AzureArcDataManagementClientImpl.java uses or overrides a deprecated API.
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-azurearcdata/src/main/java/com/azure/resourcemanager/azurearcdata/implementation/AzureArcDataManagementClientImpl.java: Recompile with -Xlint:deprecation for details.
[INFO] 
[INFO] --- build-helper:3.0.0:add-test-source (add-test-source) @ azure-resourcemanager-azurearcdata ---
[INFO] Test Source directory: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-azurearcdata/src/samples added.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ azure-resourcemanager-azurearcdata ---
[INFO] skip non existing resourceDirectory /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-azurearcdata/src/test/resources
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ azure-resourcemanager-azurearcdata ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 223 source files with javac [debug release 11 module-path] to target/test-classes
[INFO] 
[INFO] --- surefire:3.2.5:test (default-test) @ azure-resourcemanager-azurearcdata ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.K8SSchedulingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.294 s -- in com.azure.resourcemanager.azurearcdata.generated.K8SSchedulingTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsAddDatabasesWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.280 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsAddDatabasesWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsRemoveDatabasesWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsRemoveDatabasesWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.FailoverGroupsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.036 s -- in com.azure.resourcemanager.azurearcdata.generated.FailoverGroupsDeleteMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.DistributedAvailabilityGroupCreateUpdateAvailabilityGroupCertificateConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.DistributedAvailabilityGroupCreateUpdateAvailabilityGroupCertificateConfigurationTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.BackgroundJobTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.azurearcdata.generated.BackgroundJobTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceRunMigrationAssessmentResponseInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceRunMigrationAssessmentResponseInnerTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.PostgresInstanceSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.azurearcdata.generated.PostgresInstanceSkuTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerLicensePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerLicensePropertiesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlVirtualMachineTargetSkuCategoryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlVirtualMachineTargetSkuCategoryTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsCreateAvailabilityGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsCreateAvailabilityGroupMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsCreateDistributedAvailabilityGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsCreateDistributedAvailabilityGroupMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.FailoverGroupListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.azurearcdata.generated.FailoverGroupListResultTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlVirtualMachineTargetSkuVirtualMachineSizeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlVirtualMachineTargetSkuVirtualMachineSizeTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerLicensesDeleteByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerLicensesDeleteByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabaseResourcePropertiesDatabaseOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabaseResourcePropertiesDatabaseOptionsTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.CronTriggerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.CronTriggerTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryConnectorStatusTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryConnectorStatusTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerLicenseUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerLicenseUpdateTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstancesGetJobsStatusWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstancesGetJobsStatusWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceJobsStatusRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceJobsStatusRequestTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceTelemetryColumnTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceTelemetryColumnTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlAvailabilityGroupIpV4AddressesAndMasksPropertiesItemTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlAvailabilityGroupIpV4AddressesAndMasksPropertiesItemTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.FailoverMiLinkResourceIdTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.FailoverMiLinkResourceIdTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.BackupPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.BackupPolicyTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.MonitoringTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.azurearcdata.generated.MonitoringTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerLicensesCreateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerLicensesCreateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceBpaResponseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceBpaResponseTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicenseUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicenseUpdateTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlDatabaseTargetSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlDatabaseTargetSkuTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceManagedInstanceLinkAssessmentTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceManagedInstanceLinkAssessmentTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.DistributedAvailabilityGroupCreateUpdateConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.DistributedAvailabilityGroupCreateUpdateConfigurationTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.OperationDisplayTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.OperationDisplayTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.AuthenticationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.AuthenticationTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.FailoverClusterTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.azurearcdata.generated.FailoverClusterTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.DatabasesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.DatabasesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlDatabaseTargetSkuCategoryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlDatabaseTargetSkuCategoryTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabasesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabasesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerLicensesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerLicensesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstancesRunManagedInstanceLinkAssessmentMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstancesRunManagedInstanceLinkAssessmentMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerLicensesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerLicensesListMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicensesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicensesListMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.AvailabilityGroupStateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.AvailabilityGroupStateTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlManagedInstancesDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlManagedInstancesDeleteMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ServerAssessmentsItemTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.ServerAssessmentsItemTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceJobsStatusResponseInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceJobsStatusResponseInnerTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsFailoverWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsFailoverWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.AvailabilityGroupInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.AvailabilityGroupInfoTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupResourceInnerTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.MiLinkCreateUpdateConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.MiLinkCreateUpdateConfigurationTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicenseListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicenseListResultTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.BestPracticesAssessmentTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.BestPracticesAssessmentTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.OperationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.azurearcdata.generated.OperationInnerTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.FailoverGroupsCreateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in com.azure.resourcemanager.azurearcdata.generated.FailoverGroupsCreateMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.OperationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.azurearcdata.generated.OperationsListMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.DistributedAvailabilityGroupCreateUpdateAvailabilityGroupConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.DistributedAvailabilityGroupCreateUpdateAvailabilityGroupConfigurationTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceJobStatusTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceJobStatusTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryConnectorsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryConnectorsDeleteMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ServerAssessmentsPropertiesItemsItemTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.ServerAssessmentsPropertiesItemsItemTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceTelemetryResponseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceTelemetryResponseTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.DataControllersDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.DataControllersDeleteMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.019 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsListMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.AvailabilityGroupRetrievalFiltersTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.AvailabilityGroupRetrievalFiltersTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlAvailabilityGroupReplicaResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlAvailabilityGroupReplicaResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsFailoverMiLinkMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsFailoverMiLinkMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsMonthlyCostTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsMonthlyCostTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.AvailabilityGroupCreateUpdateReplicaConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.AvailabilityGroupCreateUpdateReplicaConfigurationTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.DatabaseAssessmentsItemTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.DatabaseAssessmentsItemTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicensesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicensesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SequencerActionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.azurearcdata.generated.SequencerActionTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicenseInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicenseInnerTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlManagedInstanceUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlManagedInstanceUpdateTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceRunBestPracticesAssessmentResponseInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceRunBestPracticesAssessmentResponseInnerTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabaseResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabaseResourceInnerTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ExtendedLocationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.ExtendedLocationTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstancesGetAllAvailabilityGroupsMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstancesGetAllAvailabilityGroupsMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsCreateManagedInstanceLinkMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsCreateManagedInstanceLinkMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.K8SSchedulingOptionsTests
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.015 s <<< FAILURE! -- in com.azure.resourcemanager.azurearcdata.generated.K8SSchedulingOptionsTests
[ERROR] com.azure.resourcemanager.azurearcdata.generated.K8SSchedulingOptionsTests.testDeserialize -- Time elapsed: 0.010 s <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <fakeTokenPlaceholder> but was: <bonqvpkvlrxnjeas>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at com.azure.resourcemanager.azurearcdata@1.0.0-beta.1/com.azure.resourcemanager.azurearcdata.generated.K8SSchedulingOptionsTests.testDeserialize(K8SSchedulingOptionsTests.java:21)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceTelemetryRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceTelemetryRequestTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryConnectorDnsDetailsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryConnectorDnsDetailsTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.UploadWatermarkTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.UploadWatermarkTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlManagedInstanceSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlManagedInstanceSkuTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlManagedInstanceTargetSkuCategoryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlManagedInstanceTargetSkuCategoryTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceManagedInstanceLinkAssessmentResponseInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceManagedInstanceLinkAssessmentResponseInnerTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.CommonSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.CommonSkuTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabaseUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabaseUpdateTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupUpdateTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.K8SResourceRequirementsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.azurearcdata.generated.K8SResourceRequirementsTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ImpactedObjectsSuitabilitySummaryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.ImpactedObjectsSuitabilitySummaryTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.CostTypeValuesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.CostTypeValuesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabasesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.028 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabasesListMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicensesDeleteByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicensesDeleteByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.K8SActiveDirectoryConnectorTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.K8SActiveDirectoryConnectorTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicenseUpdatePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicenseUpdatePropertiesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryDomainControllersTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryDomainControllersTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.FailoverGroupsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.FailoverGroupsListMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ImpactedObjectsInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.ImpactedObjectsInfoTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerLicenseUpdatePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerLicenseUpdatePropertiesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.MigrationAssessmentSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.MigrationAssessmentSettingsTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.FailoverGroupSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.FailoverGroupSpecTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsDetailViewWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsDetailViewWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ArcSqlServerAvailabilityGroupListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.ArcSqlServerAvailabilityGroupListResultTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ScheduleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.ScheduleTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ClientConnectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.ClientConnectionTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.OperationListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.OperationListResultTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlManagedInstanceTargetSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlManagedInstanceTargetSkuTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstancesDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstancesDeleteMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabaseResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabaseResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.AvailabilityGroupCreateUpdateConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.AvailabilityGroupCreateUpdateConfigurationTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlVirtualMachineTargetSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationResultsAzureSqlVirtualMachineTargetSkuTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.HostIpAddressInformationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.HostIpAddressInformationTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlAvailabilityGroupStaticIpListenerPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlAvailabilityGroupStaticIpListenerPropertiesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryConnectorSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryConnectorSpecTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupResourcePropertiesReplicasTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupResourcePropertiesReplicasTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstancesRunBestPracticesAssessmentWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstancesRunBestPracticesAssessmentWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupResourcePropertiesDatabasesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupResourcePropertiesDatabasesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.EntraAuthenticationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.EntraAuthenticationTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryConnectorDomainDetailsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryConnectorDomainDetailsTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceManagedInstanceLinkAssessmentRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceManagedInstanceLinkAssessmentRequestTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicensePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicensePropertiesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.FailoverGroupsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.FailoverGroupsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabaseResourcePropertiesBackupInformationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabaseResourcePropertiesBackupInformationTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.K8SNetworkSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.K8SNetworkSettingsTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabasesCreateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerDatabasesCreateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerLicenseListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerLicenseListResultTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicensesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicensesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerLicensesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerLicensesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.K8SSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.K8SSettingsTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.DiskSizesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.DiskSizesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlAvailabilityGroupDatabaseReplicaResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlAvailabilityGroupDatabaseReplicaResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstancesRunMigrationAssessmentWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstancesRunMigrationAssessmentWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.DbmEndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.azurearcdata.generated.DbmEndpointTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ManagedInstanceLinkCreateUpdateConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.ManagedInstanceLinkCreateUpdateConfigurationTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsForceFailoverAllowDataLossWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsForceFailoverAllowDataLossWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryDomainControllerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.ActiveDirectoryDomainControllerTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationSummaryTargetSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationSummaryTargetSkuTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicensesCreateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerEsuLicensesCreateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.AvailabilityGroupConfigureTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.AvailabilityGroupConfigureTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.FailoverGroupResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.FailoverGroupResourceInnerTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsCreateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerAvailabilityGroupsCreateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.PostgresInstancesDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.azurearcdata.generated.PostgresInstancesDeleteMockTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.FailoverGroupPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.FailoverGroupPropertiesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerLicenseInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerLicenseInnerTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceBpaColumnTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.azurearcdata.generated.SqlServerInstanceBpaColumnTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.ArcSqlServerDatabaseListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.ArcSqlServerDatabaseListResultTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.CostOptionSelectedValuesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.CostOptionSelectedValuesTests
[INFO] Running com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationSummaryTargetSkuCategoryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.azurearcdata.generated.SkuRecommendationSummaryTargetSkuCategoryTests
[INFO] 
[INFO] Results:
[INFO] 
[ERROR] Failures: 
[ERROR]   K8SSchedulingOptionsTests.testDeserialize:21 expected: <fakeTokenPlaceholder> but was: <bonqvpkvlrxnjeas>
[INFO] 
[ERROR] Tests run: 258, Failures: 1, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  9.979 s
[INFO] Finished at: 2025-11-15T18:12:00Z
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.2.5:test (default-test) on project azure-resourcemanager-azurearcdata: There are test failures.
[ERROR] 
[ERROR] Please refer to /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-azurearcdata/target/surefire-reports for the individual test results.
[ERROR] Please refer to dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.
[ERROR] -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

```
**stderr**
```
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.

```
</details>

<details>
<summary>azuredependencymap</summary>

**stdout**
```
AutoRest code generation utility [cli version: 3.7.2; node: v20.19.5]
(C) 2018 Microsoft Corporation.
https://aka.ms/autorest
info    | AutoRest core version selected from configuration: 3.9.7.
info    |    Loading AutoRest core      '/home/runner/.autorest/@autorestcore@3.9.7/nodemodules/@autorest/core/dist' (3.9.7)
info    |    Loading local AutoRest extension '@autorest/java' (/home/runner/work/autorest.java/autorest.java)
info    |    Loading local AutoRest extension '@autorest/java.fluent' (/home/runner/work/autorest.java/autorest.java/fluentgen)
info    |    Loading AutoRest extension '@autorest/modelerfour' (4.26.2->4.26.2)
error   | [Exception] No input files provided.

Use --help to get help information or see https://aka.ms/autorest/cli for additional documentation
error   |   Error: [Exception] No input files provided.

Use --help to get help information or see https://aka.ms/autorest/cli for additional documentation
error   | Autorest completed with an error. If you think the error message is unclear, or is a bug, please declare an issues at https://github.com/Azure/autorest/issues with the error message you are seeing.

```
**stderr**
```

```
</details>

<details>
<summary>cognitiveservices</summary>

**stdout**
```
[INFO] Scanning for projects...
[INFO] 
[INFO] --< com.azure.resourcemanager:azure-resourcemanager-cognitiveservices >--
[INFO] Building Microsoft Azure SDK for CognitiveServices Management 1.0.0-beta.1
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ azure-resourcemanager-cognitiveservices ---
[INFO] Copying 3 resources from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ azure-resourcemanager-cognitiveservices ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 534 source files with javac [debug release 11 module-path] to target/classes
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-cognitiveservices/src/main/java/com/azure/resourcemanager/cognitiveservices/implementation/CognitiveServicesManagementClientImpl.java: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-cognitiveservices/src/main/java/com/azure/resourcemanager/cognitiveservices/implementation/CognitiveServicesManagementClientImpl.java uses or overrides a deprecated API.
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-cognitiveservices/src/main/java/com/azure/resourcemanager/cognitiveservices/implementation/CognitiveServicesManagementClientImpl.java: Recompile with -Xlint:deprecation for details.
[INFO] 
[INFO] --- build-helper:3.0.0:add-test-source (add-test-source) @ azure-resourcemanager-cognitiveservices ---
[INFO] Test Source directory: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-cognitiveservices/src/samples added.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ azure-resourcemanager-cognitiveservices ---
[INFO] skip non existing resourceDirectory /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-cognitiveservices/src/test/resources
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ azure-resourcemanager-cognitiveservices ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 398 source files with javac [debug release 11 module-path] to target/test-classes
[INFO] 
[INFO] --- surefire:3.2.5:test (default-test) @ azure-resourcemanager-cognitiveservices ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectCapabilityHostsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.594 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectCapabilityHostsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AccountCapabilityHostsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.057 s -- in com.azure.resourcemanager.cognitiveservices.generated.AccountCapabilityHostsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiContentFiltersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.028 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiContentFiltersListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.UserOwnedAmlWorkspaceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.cognitiveservices.generated.UserOwnedAmlWorkspaceTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.SkuChangeInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.cognitiveservices.generated.SkuChangeInfoTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentTiersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentTiersListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.IpRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.cognitiveservices.generated.IpRuleTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PatchResourceTagsAndSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.cognitiveservices.generated.PatchResourceTagsAndSkuTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AzureEntityResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.AzureEntityResourceTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.031 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectsListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ConnectionPersonalAccessTokenTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.ConnectionPersonalAccessTokenTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlockListItemsResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlockListItemsResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiPoliciesCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiPoliciesCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectCapabilityHostInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectCapabilityHostInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiPolicyPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiPolicyPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PrivateLinkServiceConnectionStateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.PrivateLinkServiceConnectionStateTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterAccessRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterAccessRuleTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentProtocolVersionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentProtocolVersionTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.QuotaTierListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.cognitiveservices.generated.QuotaTierListResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.MultiRegionSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.MultiRegionSettingsTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.019 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AccountCapabilityHostsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.AccountCapabilityHostsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.DomainAvailabilityInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.DomainAvailabilityInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ConnectionPropertiesV2Tests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.cognitiveservices.generated.ConnectionPropertiesV2Tests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterAccessRulePropertiesSubscriptionsItemTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterAccessRulePropertiesSubscriptionsItemTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansListAssociationsMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansListAssociationsMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RequestMatchPatternTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.RequestMatchPatternTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CapabilityHostInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.CapabilityHostInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiTopicConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiTopicConfigTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.OutboundRuleBasicResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.OutboundRuleBasicResourceInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectListResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProvisioningIssueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProvisioningIssueTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AccountsListUsagesWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.cognitiveservices.generated.AccountsListUsagesWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkInjectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkInjectionTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsPropertiesBasicResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsPropertiesBasicResourceInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansDeleteAssociationMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.033 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansDeleteAssociationMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.HostedAgentDeploymentTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.cognitiveservices.generated.HostedAgentDeploymentTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CustomTopicConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.CustomTopicConfigTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentsListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.SkuAvailabilityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.SkuAvailabilityTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ConnectionPropertiesV2BasicResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.ConnectionPropertiesV2BasicResourceInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansDeleteMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelPropertiesAccountScopeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelPropertiesAccountScopeTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ModelDeprecationInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.ModelDeprecationInfoTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ConnectionSharedAccessSignatureTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.ConnectionSharedAccessSignatureTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CapabilityHostResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.CapabilityHostResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentCostTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentCostTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentReferenceResourceArmPaginatedResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentReferenceResourceArmPaginatedResultInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentTierListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentTierListResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ModelCapacitiesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.028 s -- in com.azure.resourcemanager.cognitiveservices.generated.ModelCapacitiesListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.UsageListResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.UsageListResultInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiContentFilterListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiContentFilterListResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentApplicationsListAgentsWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentApplicationsListAgentsWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiPoliciesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiPoliciesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiMonitorConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiMonitorConfigTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.OperationDisplayTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.OperationDisplayTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PrivateLinkResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.PrivateLinkResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelsListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiTopicsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiTopicsListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsExTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsExTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiTopicsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiTopicsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AccountSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.AccountSkuTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistConfigTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.DeletedAccountsPurgeMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.DeletedAccountsPurgeMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectConnectionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectConnectionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CapabilityHostPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.CapabilityHostPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkProvisionsProvisionManagedNetworkMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkProvisionsProvisionManagedNetworkMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ResourceSkuRestrictionInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.ResourceSkuRestrictionInfoTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.DefenderForAISettingsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.cognitiveservices.generated.DefenderForAISettingsListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ModelListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.cognitiveservices.generated.ModelListResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiExternalSafetyProviderInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiExternalSafetyProviderInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansGetAssociationWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansGetAssociationWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ConnectionManagedIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.ConnectionManagedIdentityTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiTopicResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiTopicResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RegionSettingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RegionSettingTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansListPlansBySubscriptionMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansListPlansBySubscriptionMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.OutboundRuleListResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.OutboundRuleListResultInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentTierInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentTierInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanAssociationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanAssociationTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.OperationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.OperationInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.DefenderForAISettingResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.DefenderForAISettingResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentApplicationsDisableWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentApplicationsDisableWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.OperationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.OperationsListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ReplacementConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.ReplacementConfigTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsOperationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.024 s -- in com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsOperationsListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PrivateLinkResourcesListWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.PrivateLinkResourcesListWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.TrafficRoutingRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.TrafficRoutingRuleTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.QuotaTierUpgradeEligibilityInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.QuotaTierUpgradeEligibilityInfoTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PrivateLinkResourceListResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.PrivateLinkResourceListResultInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemBulkRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemBulkRequestTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.SafetyProviderConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.SafetyProviderConfigTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.QuotaTiersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.QuotaTiersListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CheckSkuAvailabilityParameterTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.CheckSkuAvailabilityParameterTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentsStartWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentsStartWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.DefenderForAISettingPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.DefenderForAISettingPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.DeploymentsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.DeploymentsDeleteMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterAccessRulePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterAccessRulePropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectCapabilityHostPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectCapabilityHostPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AccountConnectionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.AccountConnectionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ApplicationAuthorizationPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.ApplicationAuthorizationPolicyTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AbusePenaltyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.AbusePenaltyTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkProvisionStatusInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkProvisionStatusInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CalculateModelCapacityResultEstimatedCapacityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.CalculateModelCapacityResultEstimatedCapacityTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.SubscriptionRaiPoliciesCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.SubscriptionRaiPoliciesCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansCreateOrUpdateAssociationMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansCreateOrUpdateAssociationMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectConnectionsDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectConnectionsDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansCreateOrUpdatePlanMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansCreateOrUpdatePlanMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiTopicInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiTopicInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemsBatchAddWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.028 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemsBatchAddWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.SkuAvailabilityListResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.SkuAvailabilityListResultInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.SkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.SkuTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiExternalSafetyProviderPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiExternalSafetyProviderPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentsStopWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentsStopWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiPolicyContentFilterTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiPolicyContentFilterTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.OutboundRulesCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.cognitiveservices.generated.OutboundRulesCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.OutboundRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.OutboundRuleTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiContentFiltersGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiContentFiltersGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CustomBlocklistConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.CustomBlocklistConfigTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelPropertiesProjectScopesItemTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelPropertiesProjectScopesItemTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectCapabilityHostsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectCapabilityHostsListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansDeletePlanMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansDeletePlanMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.UsagesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.UsagesListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectConnectionsUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectConnectionsUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AadAuthTypeConnectionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.AadAuthTypeConnectionPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.QuotaTierPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.QuotaTierPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.QuotaTierInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.QuotaTierInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkListResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectCapabilityHostsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectCapabilityHostsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.UsageTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.UsageTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiPolicyInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiPolicyInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.QuotaTiersCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.QuotaTiersCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AccountCapabilityHostsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.AccountCapabilityHostsListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiTopicsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiTopicsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPeriodTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPeriodTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiPolicyListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiPolicyListResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.SkuResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.SkuResourceInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ResourceProvidersCheckSkuAvailabilityWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.ResourceProvidersCheckSkuAvailabilityWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.DeploymentCapacitySettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.DeploymentCapacitySettingsTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.IdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.IdentityTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AccountsListSkusWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.AccountsListSkusWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.OutboundRulesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.OutboundRulesListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.BillingMeterInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.BillingMeterInfoTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionListResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionListResultInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.UserAssignedIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.UserAssignedIdentityTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ApplicationTrafficRoutingPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.ApplicationTrafficRoutingPolicyTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.OperationListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.OperationListResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectConnectionsCreateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectConnectionsCreateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationsListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentReferenceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentReferenceTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentDeploymentAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiTopicPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiTopicPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionsDeleteMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlockListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlockListResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemsBatchDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemsBatchDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemsListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AccountConnectionsListMockTests
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.018 s <<< FAILURE! -- in com.azure.resourcemanager.cognitiveservices.generated.AccountConnectionsListMockTests
[ERROR] com.azure.resourcemanager.cognitiveservices.generated.AccountConnectionsListMockTests.testList -- Time elapsed: 0.016 s <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <fakeTokenPlaceholder> but was: <nsugisn>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at com.azure.resourcemanager.cognitiveservices@1.0.0-beta.1/com.azure.resourcemanager.cognitiveservices.generated.AccountConnectionsListMockTests.testList(AccountConnectionsListMockTests.java:46)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AccountSkuListResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.AccountSkuListResultInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiSafetyProviderConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiSafetyProviderConfigTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiToolLabelsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AccountConnectionsCreateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.AccountConnectionsCreateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CheckDomainAvailabilityParameterTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.CheckDomainAvailabilityParameterTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.FqdnOutboundRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.FqdnOutboundRuleTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectsCreateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectsCreateMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistsListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanListResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.QuotaTiersGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.QuotaTiersGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanAccountAssociationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanAccountAssociationInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AccountsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.AccountsDeleteMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionsListWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionsListWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ModelCapacityListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.ModelCapacityListResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationListTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationListTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ManagedAgentDeploymentTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.cognitiveservices.generated.ManagedAgentDeploymentTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkRuleSetTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkRuleSetTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CapacityConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.CapacityConfigTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentApplicationsEnableWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentApplicationsEnableWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.OutboundRulesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.OutboundRulesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationAssociationInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationAssociationInfoTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsBasicResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsBasicResourceInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanAccountAssociationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanAccountAssociationPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.DefenderForAISettingInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.DefenderForAISettingInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ConnectionUpdateContentTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.ConnectionUpdateContentTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AssignedIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.AssignedIdentityTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsOperationsPutMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsOperationsPutMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.DefenderForAISettingsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.DefenderForAISettingsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.SkuCapabilityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.SkuCapabilityTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ResourceBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.ResourceBaseTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlansGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiContentFilterInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiContentFilterInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionInnerTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.LocationBasedModelCapacitiesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.cognitiveservices.generated.LocationBasedModelCapacitiesListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectCapabilityHostResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectCapabilityHostResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiPoliciesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiPoliciesListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationsReconcileMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterConfigurationsReconcileMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiBlocklistItemPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.OrganizationSharedBuiltInAuthorizationPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.OrganizationSharedBuiltInAuthorizationPolicyTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.VirtualNetworkRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.VirtualNetworkRuleTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterProfileInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.NetworkSecurityPerimeterProfileInfoTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RaiContentFilterPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.RaiContentFilterPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.VersionedAgentReferenceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.VersionedAgentReferenceTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.DefenderForAISettingsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.DefenderForAISettingsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AccountConnectionsDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.AccountConnectionsDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ChannelsBuiltInAuthorizationPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.ChannelsBuiltInAuthorizationPolicyTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.DeploymentsListSkusMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.cognitiveservices.generated.DeploymentsListSkusMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.DeploymentScaleSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.DeploymentScaleSettingsTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.AgentReferenceAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.AgentReferenceAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.SubscriptionRaiPoliciesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.SubscriptionRaiPoliciesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.OutboundRulesOperationsPostMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.OutboundRulesOperationsPostMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PrivateLinkResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.cognitiveservices.generated.PrivateLinkResourceTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.PrivateEndpointConnectionPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectConnectionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectConnectionsListMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.PatchResourceTagsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.PatchResourceTagsTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanAccountAssociationListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentPlanAccountAssociationListResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.NoneAuthTypeConnectionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.cognitiveservices.generated.NoneAuthTypeConnectionPropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.DeploymentSkuListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.DeploymentSkuListResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ConnectionPropertiesV2BasicResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.ConnectionPropertiesV2BasicResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProvisioningIssuePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProvisioningIssuePropertiesTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.CommitmentQuotaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.CommitmentQuotaTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ProjectsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.ProjectsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsOperationsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.ManagedNetworkSettingsOperationsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.MetricNameTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.MetricNameTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.RoleBasedBuiltInAuthorizationPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.cognitiveservices.generated.RoleBasedBuiltInAuthorizationPolicyTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.ResourceProvidersCheckDomainAvailabilityWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.cognitiveservices.generated.ResourceProvidersCheckDomainAvailabilityWithResponseMockTests
[INFO] Running com.azure.resourcemanager.cognitiveservices.generated.UserOwnedStorageTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.cognitiveservices.generated.UserOwnedStorageTests
[INFO] 
[INFO] Results:
[INFO] 
[ERROR] Failures: 
[ERROR]   AccountConnectionsListMockTests.testList:46 expected: <fakeTokenPlaceholder> but was: <nsugisn>
[INFO] 
[ERROR] Tests run: 413, Failures: 1, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  11.819 s
[INFO] Finished at: 2025-11-15T18:16:09Z
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.2.5:test (default-test) on project azure-resourcemanager-cognitiveservices: There are test failures.
[ERROR] 
[ERROR] Please refer to /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-cognitiveservices/target/surefire-reports for the individual test results.
[ERROR] Please refer to dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.
[ERROR] -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

```
**stderr**
```
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.

```
</details>

<details>
<summary>edge</summary>

**stdout**
```
AutoRest code generation utility [cli version: 3.7.2; node: v20.19.5]
(C) 2018 Microsoft Corporation.
https://aka.ms/autorest
info    | AutoRest core version selected from configuration: 3.9.7.
info    |    Loading AutoRest core      '/home/runner/.autorest/@autorestcore@3.9.7/nodemodules/@autorest/core/dist' (3.9.7)
info    |    Loading local AutoRest extension '@autorest/java' (/home/runner/work/autorest.java/autorest.java)
info    |    Loading local AutoRest extension '@autorest/java.fluent' (/home/runner/work/autorest.java/autorest.java/fluentgen)
info    |    Loading AutoRest extension '@autorest/modelerfour' (4.26.2->4.26.2)
error   | [Exception] No input files provided.

Use --help to get help information or see https://aka.ms/autorest/cli for additional documentation
error   |   Error: [Exception] No input files provided.

Use --help to get help information or see https://aka.ms/autorest/cli for additional documentation
error   | Autorest completed with an error. If you think the error message is unclear, or is a bug, please declare an issues at https://github.com/Azure/autorest/issues with the error message you are seeing.

```
**stderr**
```

```
</details>

<details>
<summary>iotoperations</summary>

**stdout**
```
[INFO] Scanning for projects...
[INFO] 
[INFO] ---< com.azure.resourcemanager:azure-resourcemanager-iotoperations >----
[INFO] Building Microsoft Azure SDK for iotoperations Management 1.0.0-beta.1
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ azure-resourcemanager-iotoperations ---
[INFO] Copying 3 resources from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ azure-resourcemanager-iotoperations ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 346 source files with javac [debug release 11 module-path] to target/classes
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-iotoperations/src/main/java/com/azure/resourcemanager/iotoperations/implementation/MicrosoftIoTOperationsManagementServiceImpl.java: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-iotoperations/src/main/java/com/azure/resourcemanager/iotoperations/implementation/MicrosoftIoTOperationsManagementServiceImpl.java uses or overrides a deprecated API.
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-iotoperations/src/main/java/com/azure/resourcemanager/iotoperations/implementation/MicrosoftIoTOperationsManagementServiceImpl.java: Recompile with -Xlint:deprecation for details.
[INFO] -------------------------------------------------------------
[ERROR] COMPILATION ERROR : 
[INFO] -------------------------------------------------------------
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-iotoperations/src/main/java/com/azure/resourcemanager/iotoperations/models/AkriConnectorTemplateHelmDeleteConfiguration.java:[142,20] wait() in com.azure.resourcemanager.iotoperations.models.AkriConnectorTemplateHelmDeleteConfiguration cannot override wait() in java.lang.Object
  overridden method is final
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-iotoperations/src/main/java/com/azure/resourcemanager/iotoperations/models/AkriConnectorTemplateHelmInstallConfiguration.java:[142,20] wait() in com.azure.resourcemanager.iotoperations.models.AkriConnectorTemplateHelmInstallConfiguration cannot override wait() in java.lang.Object
  overridden method is final
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-iotoperations/src/main/java/com/azure/resourcemanager/iotoperations/models/AkriConnectorTemplateHelmUpgradeConfiguration.java:[142,20] wait() in com.azure.resourcemanager.iotoperations.models.AkriConnectorTemplateHelmUpgradeConfiguration cannot override wait() in java.lang.Object
  overridden method is final
[INFO] 3 errors 
[INFO] -------------------------------------------------------------
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  5.111 s
[INFO] Finished at: 2025-11-15T18:32:30Z
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.13.0:compile (default-compile) on project azure-resourcemanager-iotoperations: Compilation failure: Compilation failure: 
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-iotoperations/src/main/java/com/azure/resourcemanager/iotoperations/models/AkriConnectorTemplateHelmDeleteConfiguration.java:[142,20] wait() in com.azure.resourcemanager.iotoperations.models.AkriConnectorTemplateHelmDeleteConfiguration cannot override wait() in java.lang.Object
[ERROR]   overridden method is final
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-iotoperations/src/main/java/com/azure/resourcemanager/iotoperations/models/AkriConnectorTemplateHelmInstallConfiguration.java:[142,20] wait() in com.azure.resourcemanager.iotoperations.models.AkriConnectorTemplateHelmInstallConfiguration cannot override wait() in java.lang.Object
[ERROR]   overridden method is final
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-iotoperations/src/main/java/com/azure/resourcemanager/iotoperations/models/AkriConnectorTemplateHelmUpgradeConfiguration.java:[142,20] wait() in com.azure.resourcemanager.iotoperations.models.AkriConnectorTemplateHelmUpgradeConfiguration cannot override wait() in java.lang.Object
[ERROR]   overridden method is final
[ERROR] -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

```
**stderr**
```

```
</details>

<details>
<summary>keyvault</summary>

**stdout**
```
[INFO] Scanning for projects...
[INFO] 
[INFO] ------< com.azure.resourcemanager:azure-resourcemanager-keyvault >------
[INFO] Building Microsoft Azure SDK for KeyVault Management 1.0.0-beta.1
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ azure-resourcemanager-keyvault ---
[INFO] Copying 3 resources from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ azure-resourcemanager-keyvault ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 218 source files with javac [debug release 11 module-path] to target/classes
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-keyvault/src/main/java/com/azure/resourcemanager/keyvault/implementation/KeyVaultManagementClientImpl.java: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-keyvault/src/main/java/com/azure/resourcemanager/keyvault/implementation/KeyVaultManagementClientImpl.java uses or overrides a deprecated API.
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-keyvault/src/main/java/com/azure/resourcemanager/keyvault/implementation/KeyVaultManagementClientImpl.java: Recompile with -Xlint:deprecation for details.
[INFO] 
[INFO] --- build-helper:3.0.0:add-test-source (add-test-source) @ azure-resourcemanager-keyvault ---
[INFO] Test Source directory: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-keyvault/src/samples added.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ azure-resourcemanager-keyvault ---
[INFO] skip non existing resourceDirectory /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-keyvault/src/test/resources
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ azure-resourcemanager-keyvault ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 148 source files with javac [debug release 11 module-path] to target/test-classes
[INFO] 
[INFO] --- surefire:3.2.5:test (default-test) @ azure-resourcemanager-keyvault ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.290 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmResourceTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ActionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.keyvault.generated.ActionTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateLinkResourcesListByMhsmResourceWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.229 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateLinkResourcesListByMhsmResourceWithResponseMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.IpRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.keyvault.generated.IpRuleTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ServiceSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.keyvault.generated.ServiceSpecificationTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmKeyAttributesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmKeyAttributesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateLinkServiceConnectionStateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.keyvault.generated.PrivateLinkServiceConnectionStateTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.072 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.DeletedVaultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.keyvault.generated.DeletedVaultInnerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmsCheckMhsmNameAvailabilityWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmsCheckMhsmNameAvailabilityWithResponseMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.KeyAttributesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.KeyAttributesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmSecurityDomainPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmSecurityDomainPropertiesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.046 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmsDeleteMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmTriggerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmTriggerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.LifetimeActionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.keyvault.generated.LifetimeActionTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.CheckNameAvailabilityResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.keyvault.generated.CheckNameAvailabilityResultInnerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionPropertiesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionItemTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionItemTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedServiceIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.keyvault.generated.ManagedServiceIdentityTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmsGetDeletedWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmsGetDeletedWithResponseMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.LogSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.LogSpecificationTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.OperationDisplayTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.keyvault.generated.OperationDisplayTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionListResultTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateLinkResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.keyvault.generated.PrivateLinkResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.SecretAttributesTests
[ERROR] Tests run: 2, Failures: 0, Errors: 2, Skipped: 0, Time elapsed: 0.022 s <<< FAILURE! -- in com.azure.resourcemanager.keyvault.generated.SecretAttributesTests
[ERROR] com.azure.resourcemanager.keyvault.generated.SecretAttributesTests.testSerialize -- Time elapsed: 0.007 s <<< ERROR!
java.time.format.DateTimeParseException: Text '1739449678457555780' could not be parsed at index 0
	at java.base/java.time.format.DateTimeFormatter.parseResolved0(DateTimeFormatter.java:2046)
	at java.base/java.time.format.DateTimeFormatter.parse(DateTimeFormatter.java:1948)
	at java.base/java.time.OffsetDateTime.parse(OffsetDateTime.java:402)
	at java.base/java.time.OffsetDateTime.parse(OffsetDateTime.java:387)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.generated.SecretAttributesTests.testSerialize(SecretAttributesTests.java:26)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[ERROR] com.azure.resourcemanager.keyvault.generated.SecretAttributesTests.testDeserialize -- Time elapsed: 0.007 s <<< ERROR!
java.io.UncheckedIOException: java.io.IOException: java.time.DateTimeException: Instant exceeds minimum or maximum instant
	at com.azure.core@1.57.0/com.azure.core.implementation.serializer.DefaultJsonSerializer.deserializeFromBytes(DefaultJsonSerializer.java:34)
	at com.azure.core@1.57.0/com.azure.core.implementation.util.StringContent.toObject(StringContent.java:66)
	at com.azure.core@1.57.0/com.azure.core.util.BinaryData.toObject(BinaryData.java:1117)
	at com.azure.core@1.57.0/com.azure.core.util.BinaryData.toObject(BinaryData.java:928)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.generated.SecretAttributesTests.testDeserialize(SecretAttributesTests.java:17)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
Caused by: java.io.IOException: java.time.DateTimeException: Instant exceeds minimum or maximum instant
	at com.azure.core@1.57.0/com.azure.core.implementation.ReflectionSerializable.deserializeAsJsonSerializable(ReflectionSerializable.java:164)
	at com.azure.core@1.57.0/com.azure.core.util.serializer.JacksonAdapter.lambda$deserialize$9(JacksonAdapter.java:357)
	at com.azure.core@1.57.0/com.azure.core.util.serializer.JacksonAdapter.useAccessHelper(JacksonAdapter.java:488)
	at com.azure.core@1.57.0/com.azure.core.util.serializer.JacksonAdapter.deserialize(JacksonAdapter.java:346)
	at com.azure.core@1.57.0/com.azure.core.implementation.serializer.DefaultJsonSerializer.deserializeFromBytes(DefaultJsonSerializer.java:32)
	... 7 more
Caused by: java.time.DateTimeException: Instant exceeds minimum or maximum instant
	at java.base/java.time.Instant.create(Instant.java:411)
	at java.base/java.time.Instant.ofEpochSecond(Instant.java:304)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.models.SecretAttributes.lambda$fromJson$0(SecretAttributes.java:136)
	at com.azure.json@1.5.0/com.azure.json.JsonReader.readMapOrObject(JsonReader.java:554)
	at com.azure.json@1.5.0/com.azure.json.JsonReader.readObject(JsonReader.java:458)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.models.SecretAttributes.fromJson(SecretAttributes.java:124)
	at java.base/java.lang.invoke.MethodHandle.invokeWithArguments(MethodHandle.java:710)
	at com.azure.core@1.57.0/com.azure.core.implementation.MethodHandleReflectiveInvoker.invokeStatic(MethodHandleReflectiveInvoker.java:26)
	at com.azure.core@1.57.0/com.azure.core.implementation.ReflectionSerializable.deserializeAsJsonSerializable(ReflectionSerializable.java:159)
	... 11 more

[INFO] Running com.azure.resourcemanager.keyvault.generated.MetricSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.MetricSpecificationTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateLinkResourceListResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateLinkResourceListResultInnerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmGeoReplicatedRegionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.MhsmGeoReplicatedRegionInnerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmsListMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionsListByResourceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.019 s -- in com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionsListByResourceMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateEndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.PrivateEndpointTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateLinkResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateLinkResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.DimensionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.keyvault.generated.DimensionPropertiesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.VaultsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.keyvault.generated.VaultsListMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.VaultsListDeletedMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.keyvault.generated.VaultsListDeletedMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmSkuTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.OperationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.keyvault.generated.OperationInnerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionsPutWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionsPutWithResponseMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.OperationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in com.azure.resourcemanager.keyvault.generated.OperationsListMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.KeyRotationPolicyAttributesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.keyvault.generated.KeyRotationPolicyAttributesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmsListBySubscriptionMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmsListBySubscriptionMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmRegionsListByResourceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.keyvault.generated.MhsmRegionsListByResourceMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateLinkResourceListResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.keyvault.generated.PrivateLinkResourceListResultInnerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmServiceTagRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.MhsmServiceTagRuleTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.TrackedResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.keyvault.generated.TrackedResourceInnerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmKeyReleasePolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmKeyReleasePolicyTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.SecretPatchParametersTests
[ERROR] Tests run: 2, Failures: 0, Errors: 2, Skipped: 0, Time elapsed: 0.010 s <<< FAILURE! -- in com.azure.resourcemanager.keyvault.generated.SecretPatchParametersTests
[ERROR] com.azure.resourcemanager.keyvault.generated.SecretPatchParametersTests.testSerialize -- Time elapsed: 0.001 s <<< ERROR!
java.time.format.DateTimeParseException: Text '2726034943657769889' could not be parsed at index 0
	at java.base/java.time.format.DateTimeFormatter.parseResolved0(DateTimeFormatter.java:2046)
	at java.base/java.time.format.DateTimeFormatter.parse(DateTimeFormatter.java:1948)
	at java.base/java.time.OffsetDateTime.parse(OffsetDateTime.java:402)
	at java.base/java.time.OffsetDateTime.parse(OffsetDateTime.java:387)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.generated.SecretPatchParametersTests.testSerialize(SecretPatchParametersTests.java:37)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[ERROR] com.azure.resourcemanager.keyvault.generated.SecretPatchParametersTests.testDeserialize -- Time elapsed: 0.007 s <<< ERROR!
java.io.UncheckedIOException: java.io.IOException: java.time.DateTimeException: Instant exceeds minimum or maximum instant
	at com.azure.core@1.57.0/com.azure.core.implementation.serializer.DefaultJsonSerializer.deserializeFromBytes(DefaultJsonSerializer.java:34)
	at com.azure.core@1.57.0/com.azure.core.implementation.util.StringContent.toObject(StringContent.java:66)
	at com.azure.core@1.57.0/com.azure.core.util.BinaryData.toObject(BinaryData.java:1117)
	at com.azure.core@1.57.0/com.azure.core.util.BinaryData.toObject(BinaryData.java:928)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.generated.SecretPatchParametersTests.testDeserialize(SecretPatchParametersTests.java:21)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
Caused by: java.io.IOException: java.time.DateTimeException: Instant exceeds minimum or maximum instant
	at com.azure.core@1.57.0/com.azure.core.implementation.ReflectionSerializable.deserializeAsJsonSerializable(ReflectionSerializable.java:164)
	at com.azure.core@1.57.0/com.azure.core.util.serializer.JacksonAdapter.lambda$deserialize$9(JacksonAdapter.java:357)
	at com.azure.core@1.57.0/com.azure.core.util.serializer.JacksonAdapter.useAccessHelper(JacksonAdapter.java:488)
	at com.azure.core@1.57.0/com.azure.core.util.serializer.JacksonAdapter.deserialize(JacksonAdapter.java:346)
	at com.azure.core@1.57.0/com.azure.core.implementation.serializer.DefaultJsonSerializer.deserializeFromBytes(DefaultJsonSerializer.java:32)
	... 7 more
Caused by: java.time.DateTimeException: Instant exceeds minimum or maximum instant
	at java.base/java.time.Instant.create(Instant.java:411)
	at java.base/java.time.Instant.ofEpochSecond(Instant.java:304)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.models.SecretAttributes.lambda$fromJson$0(SecretAttributes.java:136)
	at com.azure.json@1.5.0/com.azure.json.JsonReader.readMapOrObject(JsonReader.java:554)
	at com.azure.json@1.5.0/com.azure.json.JsonReader.readObject(JsonReader.java:458)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.models.SecretAttributes.fromJson(SecretAttributes.java:124)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.models.SecretPatchProperties.lambda$fromJson$0(SecretPatchProperties.java:143)
	at com.azure.json@1.5.0/com.azure.json.JsonReader.readMapOrObject(JsonReader.java:554)
	at com.azure.json@1.5.0/com.azure.json.JsonReader.readObject(JsonReader.java:458)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.models.SecretPatchProperties.fromJson(SecretPatchProperties.java:132)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.models.SecretPatchParameters.lambda$fromJson$2(SecretPatchParameters.java:117)
	at com.azure.json@1.5.0/com.azure.json.JsonReader.readMapOrObject(JsonReader.java:554)
	at com.azure.json@1.5.0/com.azure.json.JsonReader.readObject(JsonReader.java:458)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.models.SecretPatchParameters.fromJson(SecretPatchParameters.java:107)
	at java.base/java.lang.invoke.MethodHandle.invokeWithArguments(MethodHandle.java:710)
	at com.azure.core@1.57.0/com.azure.core.implementation.MethodHandleReflectiveInvoker.invokeStatic(MethodHandleReflectiveInvoker.java:26)
	at com.azure.core@1.57.0/com.azure.core.implementation.ReflectionSerializable.deserializeAsJsonSerializable(ReflectionSerializable.java:159)
	... 11 more

[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateLinkResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateLinkResourceTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmListResultTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.DeletedManagedHsmListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.DeletedManagedHsmListResultTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.VaultsCheckNameAvailabilityWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.VaultsCheckNameAvailabilityWithResponseMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmRotationPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmRotationPolicyTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.AttributesTests
[ERROR] Tests run: 2, Failures: 0, Errors: 2, Skipped: 0, Time elapsed: 0.006 s <<< FAILURE! -- in com.azure.resourcemanager.keyvault.generated.AttributesTests
[ERROR] com.azure.resourcemanager.keyvault.generated.AttributesTests.testSerialize -- Time elapsed: 0.001 s <<< ERROR!
java.time.format.DateTimeParseException: Text '5273179551661824620' could not be parsed at index 0
	at java.base/java.time.format.DateTimeFormatter.parseResolved0(DateTimeFormatter.java:2046)
	at java.base/java.time.format.DateTimeFormatter.parse(DateTimeFormatter.java:1948)
	at java.base/java.time.OffsetDateTime.parse(OffsetDateTime.java:402)
	at java.base/java.time.OffsetDateTime.parse(OffsetDateTime.java:387)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.generated.AttributesTests.testSerialize(AttributesTests.java:26)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[ERROR] com.azure.resourcemanager.keyvault.generated.AttributesTests.testDeserialize -- Time elapsed: 0.003 s <<< ERROR!
java.time.format.DateTimeParseException: Text '5273179551661824620' could not be parsed at index 0
	at java.base/java.time.format.DateTimeFormatter.parseResolved0(DateTimeFormatter.java:2046)
	at java.base/java.time.format.DateTimeFormatter.parse(DateTimeFormatter.java:1948)
	at java.base/java.time.OffsetDateTime.parse(OffsetDateTime.java:402)
	at java.base/java.time.OffsetDateTime.parse(OffsetDateTime.java:387)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.generated.AttributesTests.testDeserialize(AttributesTests.java:19)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[INFO] Running com.azure.resourcemanager.keyvault.generated.SkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.keyvault.generated.SkuTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateLinkServiceConnectionStateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateLinkServiceConnectionStateTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateLinkResourcesListByVaultWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.keyvault.generated.PrivateLinkResourcesListByVaultWithResponseMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.RotationPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.keyvault.generated.RotationPolicyTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmPropertiesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.OperationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.OperationPropertiesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.TriggerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.keyvault.generated.TriggerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionInnerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.KeyReleasePolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.KeyReleasePolicyTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ResourceListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.ResourceListResultTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.UserAssignedIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.keyvault.generated.UserAssignedIdentityTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionItemTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionItemTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmKeyRotationPolicyAttributesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmKeyRotationPolicyAttributesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.VaultsDeleteByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.keyvault.generated.VaultsDeleteByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.OperationListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.keyvault.generated.OperationListResultTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmRegionsListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.keyvault.generated.MhsmRegionsListResultTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionsDeleteMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmActionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmActionTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.DeletedVaultPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.keyvault.generated.DeletedVaultPropertiesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.DeletedManagedHsmInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.DeletedManagedHsmInnerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.VaultsPurgeDeletedMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.VaultsPurgeDeletedMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionsListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionsListResultTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.VaultCheckNameAvailabilityParametersTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.VaultCheckNameAvailabilityParametersTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.CheckMhsmNameAvailabilityParametersTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.CheckMhsmNameAvailabilityParametersTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.NetworkRuleSetTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.keyvault.generated.NetworkRuleSetTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmNetworkRuleSetTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.MhsmNetworkRuleSetTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.DeletedManagedHsmPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.keyvault.generated.DeletedManagedHsmPropertiesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmipRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.MhsmipRuleTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionInnerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionsListByResourceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionsListByResourceMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionsPutWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionsPutWithResponseMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.CheckMhsmNameAvailabilityResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.keyvault.generated.CheckMhsmNameAvailabilityResultInnerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.VirtualNetworkRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.VirtualNetworkRuleTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.SecretPatchPropertiesTests
[ERROR] Tests run: 2, Failures: 0, Errors: 2, Skipped: 0, Time elapsed: 0.009 s <<< FAILURE! -- in com.azure.resourcemanager.keyvault.generated.SecretPatchPropertiesTests
[ERROR] com.azure.resourcemanager.keyvault.generated.SecretPatchPropertiesTests.testSerialize -- Time elapsed: 0.001 s <<< ERROR!
java.time.format.DateTimeParseException: Text '114781880441121611' could not be parsed at index 0
	at java.base/java.time.format.DateTimeFormatter.parseResolved0(DateTimeFormatter.java:2046)
	at java.base/java.time.format.DateTimeFormatter.parse(DateTimeFormatter.java:1948)
	at java.base/java.time.OffsetDateTime.parse(OffsetDateTime.java:402)
	at java.base/java.time.OffsetDateTime.parse(OffsetDateTime.java:387)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.generated.SecretPatchPropertiesTests.testSerialize(SecretPatchPropertiesTests.java:31)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[ERROR] com.azure.resourcemanager.keyvault.generated.SecretPatchPropertiesTests.testDeserialize -- Time elapsed: 0.007 s <<< ERROR!
java.io.UncheckedIOException: java.io.IOException: java.time.DateTimeException: Instant exceeds minimum or maximum instant
	at com.azure.core@1.57.0/com.azure.core.implementation.serializer.DefaultJsonSerializer.deserializeFromBytes(DefaultJsonSerializer.java:34)
	at com.azure.core@1.57.0/com.azure.core.implementation.util.StringContent.toObject(StringContent.java:66)
	at com.azure.core@1.57.0/com.azure.core.util.BinaryData.toObject(BinaryData.java:1117)
	at com.azure.core@1.57.0/com.azure.core.util.BinaryData.toObject(BinaryData.java:928)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.generated.SecretPatchPropertiesTests.testDeserialize(SecretPatchPropertiesTests.java:18)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
Caused by: java.io.IOException: java.time.DateTimeException: Instant exceeds minimum or maximum instant
	at com.azure.core@1.57.0/com.azure.core.implementation.ReflectionSerializable.deserializeAsJsonSerializable(ReflectionSerializable.java:164)
	at com.azure.core@1.57.0/com.azure.core.util.serializer.JacksonAdapter.lambda$deserialize$9(JacksonAdapter.java:357)
	at com.azure.core@1.57.0/com.azure.core.util.serializer.JacksonAdapter.useAccessHelper(JacksonAdapter.java:488)
	at com.azure.core@1.57.0/com.azure.core.util.serializer.JacksonAdapter.deserialize(JacksonAdapter.java:346)
	at com.azure.core@1.57.0/com.azure.core.implementation.serializer.DefaultJsonSerializer.deserializeFromBytes(DefaultJsonSerializer.java:32)
	... 7 more
Caused by: java.time.DateTimeException: Instant exceeds minimum or maximum instant
	at java.base/java.time.Instant.create(Instant.java:411)
	at java.base/java.time.Instant.ofEpochSecond(Instant.java:304)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.models.SecretAttributes.lambda$fromJson$0(SecretAttributes.java:136)
	at com.azure.json@1.5.0/com.azure.json.JsonReader.readMapOrObject(JsonReader.java:554)
	at com.azure.json@1.5.0/com.azure.json.JsonReader.readObject(JsonReader.java:458)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.models.SecretAttributes.fromJson(SecretAttributes.java:124)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.models.SecretPatchProperties.lambda$fromJson$0(SecretPatchProperties.java:143)
	at com.azure.json@1.5.0/com.azure.json.JsonReader.readMapOrObject(JsonReader.java:554)
	at com.azure.json@1.5.0/com.azure.json.JsonReader.readObject(JsonReader.java:458)
	at com.azure.resourcemanager.keyvault@1.0.0-beta.1/com.azure.resourcemanager.keyvault.models.SecretPatchProperties.fromJson(SecretPatchProperties.java:132)
	at java.base/java.lang.invoke.MethodHandle.invokeWithArguments(MethodHandle.java:710)
	at com.azure.core@1.57.0/com.azure.core.implementation.MethodHandleReflectiveInvoker.invokeStatic(MethodHandleReflectiveInvoker.java:26)
	at com.azure.core@1.57.0/com.azure.core.implementation.ReflectionSerializable.deserializeAsJsonSerializable(ReflectionSerializable.java:159)
	... 11 more

[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.keyvault.generated.MhsmPrivateEndpointConnectionsDeleteMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmLifetimeActionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmLifetimeActionTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.DeletedVaultListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.keyvault.generated.DeletedVaultListResultTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateLinkResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.keyvault.generated.PrivateLinkResourceTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.VaultsGetDeletedWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.keyvault.generated.VaultsGetDeletedWithResponseMockTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.keyvault.generated.PrivateEndpointConnectionPropertiesTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.ManagedHsmInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.keyvault.generated.ManagedHsmInnerTests
[INFO] Running com.azure.resourcemanager.keyvault.generated.MhsmVirtualNetworkRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.keyvault.generated.MhsmVirtualNetworkRuleTests
[INFO] 
[INFO] Results:
[INFO] 
[ERROR] Errors: 
[ERROR]   AttributesTests.testDeserialize:19 » DateTimeParse Text '5273179551661824620' could not be parsed at index 0
[ERROR]   AttributesTests.testSerialize:26 » DateTimeParse Text '5273179551661824620' could not be parsed at index 0
[ERROR]   SecretAttributesTests.testDeserialize:17 » UncheckedIO java.io.IOException: java.time.DateTimeException: Instant exceeds minimum or maximum instant
[ERROR]   SecretAttributesTests.testSerialize:26 » DateTimeParse Text '1739449678457555780' could not be parsed at index 0
[ERROR]   SecretPatchParametersTests.testDeserialize:21 » UncheckedIO java.io.IOException: java.time.DateTimeException: Instant exceeds minimum or maximum instant
[ERROR]   SecretPatchParametersTests.testSerialize:37 » DateTimeParse Text '2726034943657769889' could not be parsed at index 0
[ERROR]   SecretPatchPropertiesTests.testDeserialize:18 » UncheckedIO java.io.IOException: java.time.DateTimeException: Instant exceeds minimum or maximum instant
[ERROR]   SecretPatchPropertiesTests.testSerialize:31 » DateTimeParse Text '114781880441121611' could not be parsed at index 0
[INFO] 
[ERROR] Tests run: 174, Failures: 0, Errors: 8, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  8.279 s
[INFO] Finished at: 2025-11-15T18:34:06Z
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.2.5:test (default-test) on project azure-resourcemanager-keyvault: 
[ERROR] 
[ERROR] Please refer to /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-keyvault/target/surefire-reports for the individual test results.
[ERROR] Please refer to dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.
[ERROR] -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

```
**stderr**
```
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.

```
</details>

<details>
<summary>kubernetesconfiguration</summary>

**stdout**
```
[INFO] Scanning for projects...
[INFO] 
[INFO] --< com.azure.resourcemanager:azure-resourcemanager-kubernetesconfiguration >--
[INFO] Building Microsoft Azure SDK for SourceControlConfiguration Management 1.0.0-beta.1
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ azure-resourcemanager-kubernetesconfiguration ---
[INFO] Copying 3 resources from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ azure-resourcemanager-kubernetesconfiguration ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 118 source files with javac [debug release 11 module-path] to target/classes
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-kubernetesconfiguration/src/main/java/com/azure/resourcemanager/kubernetesconfiguration/implementation/SourceControlConfigurationClientImpl.java: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-kubernetesconfiguration/src/main/java/com/azure/resourcemanager/kubernetesconfiguration/implementation/SourceControlConfigurationClientImpl.java uses or overrides a deprecated API.
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-kubernetesconfiguration/src/main/java/com/azure/resourcemanager/kubernetesconfiguration/implementation/SourceControlConfigurationClientImpl.java: Recompile with -Xlint:deprecation for details.
[INFO] -------------------------------------------------------------
[ERROR] COMPILATION ERROR : 
[INFO] -------------------------------------------------------------
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-kubernetesconfiguration/src/main/java/com/azure/resourcemanager/kubernetesconfiguration/models/KustomizationPatchDefinition.java:[224,20] wait() in com.azure.resourcemanager.kubernetesconfiguration.models.KustomizationPatchDefinition cannot override wait() in java.lang.Object
  overridden method is final
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-kubernetesconfiguration/src/main/java/com/azure/resourcemanager/kubernetesconfiguration/models/KustomizationDefinition.java:[238,20] wait() in com.azure.resourcemanager.kubernetesconfiguration.models.KustomizationDefinition cannot override wait() in java.lang.Object
  overridden method is final
[INFO] 2 errors 
[INFO] -------------------------------------------------------------
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  3.052 s
[INFO] Finished at: 2025-11-15T18:34:24Z
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.13.0:compile (default-compile) on project azure-resourcemanager-kubernetesconfiguration: Compilation failure: Compilation failure: 
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-kubernetesconfiguration/src/main/java/com/azure/resourcemanager/kubernetesconfiguration/models/KustomizationPatchDefinition.java:[224,20] wait() in com.azure.resourcemanager.kubernetesconfiguration.models.KustomizationPatchDefinition cannot override wait() in java.lang.Object
[ERROR]   overridden method is final
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-kubernetesconfiguration/src/main/java/com/azure/resourcemanager/kubernetesconfiguration/models/KustomizationDefinition.java:[238,20] wait() in com.azure.resourcemanager.kubernetesconfiguration.models.KustomizationDefinition cannot override wait() in java.lang.Object
[ERROR]   overridden method is final
[ERROR] -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

```
**stderr**
```

```
</details>

<details>
<summary>loadtestservice</summary>

**stdout**
```
AutoRest code generation utility [cli version: 3.7.2; node: v20.19.5]
(C) 2018 Microsoft Corporation.
https://aka.ms/autorest
info    | AutoRest core version selected from configuration: 3.9.7.
info    |    Loading AutoRest core      '/home/runner/.autorest/@autorestcore@3.9.7/nodemodules/@autorest/core/dist' (3.9.7)
info    |    Loading local AutoRest extension '@autorest/java' (/home/runner/work/autorest.java/autorest.java)
info    |    Loading local AutoRest extension '@autorest/java.fluent' (/home/runner/work/autorest.java/autorest.java/fluentgen)
info    |    Loading AutoRest extension '@autorest/modelerfour' (4.26.2->4.26.2)
error   | [Exception] No input files provided.

Use --help to get help information or see https://aka.ms/autorest/cli for additional documentation
error   |   Error: [Exception] No input files provided.

Use --help to get help information or see https://aka.ms/autorest/cli for additional documentation
error   | Autorest completed with an error. If you think the error message is unclear, or is a bug, please declare an issues at https://github.com/Azure/autorest/issues with the error message you are seeing.

```
**stderr**
```

```
</details>

<details>
<summary>machinelearning</summary>

**stdout**
```
AutoRest code generation utility [cli version: 3.7.2; node: v20.19.5]
(C) 2018 Microsoft Corporation.
https://aka.ms/autorest
info    | AutoRest core version selected from configuration: 3.9.7.
info    |    Loading AutoRest core      '/home/runner/.autorest/@autorestcore@3.9.7/nodemodules/@autorest/core/dist' (3.9.7)
warning | DeprecatedConfig | Using directive.0.suppress which is deprecated and will be removed in the future.
info    |    Loading local AutoRest extension '@autorest/java' (/home/runner/work/autorest.java/autorest.java)
info    |    Loading local AutoRest extension '@autorest/java.fluent' (/home/runner/work/autorest.java/autorest.java/fluentgen)
info    |    Loading AutoRest extension '@autorest/modelerfour' (4.26.2->4.26.2)
error   | [Exception] No input files provided.

Use --help to get help information or see https://aka.ms/autorest/cli for additional documentation
error   |   Error: [Exception] No input files provided.

Use --help to get help information or see https://aka.ms/autorest/cli for additional documentation
error   | Autorest completed with an error. If you think the error message is unclear, or is a bug, please declare an issues at https://github.com/Azure/autorest/issues with the error message you are seeing.

```
**stderr**
```

```
</details>

<details>
<summary>machinelearningservices</summary>

**stdout**
```
[INFO] Scanning for projects...
[INFO] 
[INFO] --< com.azure.resourcemanager:azure-resourcemanager-machinelearningservices >--
[INFO] Building Microsoft Azure SDK for Machine Learning Management 1.0.0-beta.1
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ azure-resourcemanager-machinelearningservices ---
[INFO] Copying 3 resources from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ azure-resourcemanager-machinelearningservices ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 1264 source files with javac [debug release 11 module-path] to target/classes
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-machinelearningservices/src/main/java/com/azure/resourcemanager/machinelearningservices/implementation/AzureMachineLearningWorkspacesImpl.java: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-machinelearningservices/src/main/java/com/azure/resourcemanager/machinelearningservices/implementation/AzureMachineLearningWorkspacesImpl.java uses or overrides a deprecated API.
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-machinelearningservices/src/main/java/com/azure/resourcemanager/machinelearningservices/implementation/AzureMachineLearningWorkspacesImpl.java: Recompile with -Xlint:deprecation for details.
[INFO] 
[INFO] --- build-helper:3.0.0:add-test-source (add-test-source) @ azure-resourcemanager-machinelearningservices ---
[INFO] Test Source directory: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-machinelearningservices/src/samples added.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ azure-resourcemanager-machinelearningservices ---
[INFO] skip non existing resourceDirectory /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-machinelearningservices/src/test/resources
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ azure-resourcemanager-machinelearningservices ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 972 source files with javac [debug release 11 module-path] to target/test-classes
[INFO] 
[INFO] --- surefire:3.2.5:test (default-test) @ azure-resourcemanager-machinelearningservices ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryPartialManagedServiceIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.279 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryPartialManagedServiceIdentityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.NumericalDataQualityMetricThresholdTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.machinelearningservices.generated.NumericalDataQualityMetricThresholdTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AcrDetailsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.AcrDetailsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelVersionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.397 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelVersionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PartialSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.PartialSkuTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageClassificationMultilabelTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.029 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageClassificationMultilabelTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PyTorchTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.PyTorchTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.028 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeatureSubsetTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeatureSubsetTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MarketplaceSubscriptionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in com.azure.resourcemanager.machinelearningservices.generated.MarketplaceSubscriptionsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeatureStoreSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeatureStoreSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CustomModelFineTuningTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.machinelearningservices.generated.CustomModelFineTuningTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OneLakeArtifactTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.OneLakeArtifactTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ListAmlUserFeatureResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.ListAmlUserFeatureResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MarketplaceSubscriptionsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.MarketplaceSubscriptionsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PartialMinimalTrackedResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.PartialMinimalTrackedResourceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentVersionsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.030 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentVersionsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelContainersCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelContainersCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.IpRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.IpRuleTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PtuQuotasGetAvailableWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.PtuQuotasGetAvailableWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TableVerticalFeaturizationSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.TableVerticalFeaturizationSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelVersionsDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelVersionsDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistOperationsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistOperationsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.VirtualMachineSizesListWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.machinelearningservices.generated.VirtualMachineSizesListWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataDriftMonitoringSignalTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataDriftMonitoringSignalTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CategoricalPredictionDriftMetricThresholdTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.CategoricalPredictionDriftMetricThresholdTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PromptSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.PromptSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryModelVersionsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryModelVersionsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelContainersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelContainersListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MpiTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.MpiTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiPolicyPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiPolicyPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataLakeAnalyticsSchemaPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataLakeAnalyticsSchemaPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointResourcePropertiesBasicResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointResourcePropertiesBasicResourceInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.IdleShutdownSettingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.IdleShutdownSettingTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateLinkServiceConnectionStateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateLinkServiceConnectionStateTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PtuQuotasListAvailableMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.PtuQuotasListAvailableMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.BatchDeploymentConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.BatchDeploymentConfigurationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeSecretsInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeSecretsInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegressionTrainingSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegressionTrainingSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CustomForecastHorizonTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.CustomForecastHorizonTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PipelineJobTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.020 s -- in com.azure.resourcemanager.machinelearningservices.generated.PipelineJobTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ScheduleBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ScheduleBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CronTriggerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.CronTriggerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainersListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainerPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainerPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AzureOpenAiFineTuningTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.AzureOpenAiFineTuningTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryDataVersionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryDataVersionsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspacesListOutboundNetworkDependenciesEndpointsWithResponMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspacesListOutboundNetworkDependenciesEndpointsWithResponMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionsListSecretsWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionsListSecretsWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TeacherModelSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.TeacherModelSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PartialManagedServiceIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.PartialManagedServiceIdentityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentContainersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentContainersListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AutoTargetRollingWindowSizeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.AutoTargetRollingWindowSizeTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ScheduleResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.machinelearningservices.generated.ScheduleResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MaterializationSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.machinelearningservices.generated.MaterializationSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CustomMonitoringSignalTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.CustomMonitoringSignalTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ResourceNameTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ResourceNameTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OnlineDeploymentsGetLogsWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.OnlineDeploymentsGetLogsWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SystemCreatedAcrAccountTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.SystemCreatedAcrAccountTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.StorageAccountDetailsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.StorageAccountDetailsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AutoForecastHorizonTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.AutoForecastHorizonTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CapabilityHostInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.CapabilityHostInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointTrackedResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointTrackedResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryDataVersionsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryDataVersionsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.IdAssetReferenceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.IdAssetReferenceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CustomNCrossValidationsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.CustomNCrossValidationsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServiceManagedResourcesSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServiceManagedResourcesSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SkuResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.SkuResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.BatchEndpointDefaultsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.BatchEndpointDefaultsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiPolicyPropertiesBasicResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiPolicyPropertiesBasicResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceVersionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceVersionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainersDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainersDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.InstanceTypeSchemaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.InstanceTypeSchemaTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JupyterKernelConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.JupyterKernelConfigTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OutboundRuleBasicResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.OutboundRuleBasicResourceInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PtuDeploymentUsageTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.PtuDeploymentUsageTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServiceTagOutboundRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServiceTagOutboundRuleTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UriFolderJobOutputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.UriFolderJobOutputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AllFeaturesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.AllFeaturesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UsageAndQuotaDetailsArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.UsageAndQuotaDetailsArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageVerticalTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageVerticalTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PredictionDriftMonitoringSignalTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.PredictionDriftMonitoringSignalTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TeacherModelEndpointRequestSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.TeacherModelEndpointRequestSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MonitorComputeIdentityBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.MonitorComputeIdentityBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SynapseSparkPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.SynapseSparkPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateLinkResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateLinkResourceInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.InferenceGroupsGetStatusWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.machinelearningservices.generated.InferenceGroupsGetStatusWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.NlpVerticalTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.NlpVerticalTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsPropertiesBasicResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsPropertiesBasicResourceInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateLinkResourceListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateLinkResourceListResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ListUsagesResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ListUsagesResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageModelDistributionSettingsClassificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageModelDistributionSettingsClassificationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CodeContainersCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.machinelearningservices.generated.CodeContainersCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FlavorDataTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.FlavorDataTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AutoPausePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.AutoPausePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UpdateWorkspaceQuotasResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.UpdateWorkspaceQuotasResultInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainerInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainerInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DeltaModelModifyRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.DeltaModelModifyRequestTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OutputPathAssetReferenceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.OutputPathAssetReferenceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CustomModelJobOutputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.CustomModelJobOutputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PendingUploadRequestDtoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.PendingUploadRequestDtoTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FineTuningJobTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.machinelearningservices.generated.FineTuningJobTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OnlineDeploymentsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.OnlineDeploymentsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistPropertiesBasicResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistPropertiesBasicResourceInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CodeContainersGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.CodeContainersGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.QueueSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.QueueSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RecurrenceScheduleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.RecurrenceScheduleTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegressionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegressionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageClassificationBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageClassificationBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SchedulesCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.machinelearningservices.generated.SchedulesCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainersGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainersGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ScriptReferenceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ScriptReferenceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OnlineEndpointsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.OnlineEndpointsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TmpfsOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.TmpfsOptionsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentResourcePropertiesBasicResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentResourcePropertiesBasicResourceInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ListWorkspaceQuotasTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ListWorkspaceQuotasTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AvailableQuotaInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.AvailableQuotaInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ForecastingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.machinelearningservices.generated.ForecastingTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainersListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DistributionConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.DistributionConfigurationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TableVerticalLimitSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.TableVerticalLimitSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DeltaModelStatusResponseInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.DeltaModelStatusResponseInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedServiceIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedServiceIdentityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionsGetModelsMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.028 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionsGetModelsMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointCapacityReservationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointCapacityReservationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ForecastingSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ForecastingSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryCodeContainersGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryCodeContainersGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TrainingSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.TrainingSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointModelDeprecationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointModelDeprecationPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SparkResourceConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.SparkResourceConfigurationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.NCrossValidationsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.NCrossValidationsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentContainersCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentContainersCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataVersionsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataVersionsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedResourceGroupAssignedIdentitiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedResourceGroupAssignedIdentitiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AutoMLJobTests
[ERROR] Tests run: 2, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.015 s <<< FAILURE! -- in com.azure.resourcemanager.machinelearningservices.generated.AutoMLJobTests
[ERROR] com.azure.resourcemanager.machinelearningservices.generated.AutoMLJobTests.testDeserialize -- Time elapsed: 0.007 s <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <fakeTokenPlaceholder> but was: <nsugisn>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at com.azure.resourcemanager.machinelearningservices@1.0.0-beta.1/com.azure.resourcemanager.machinelearningservices.generated.AutoMLJobTests.testDeserialize(AutoMLJobTests.java:52)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionBackfillResponseInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionBackfillResponseInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OperationDisplayTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.OperationDisplayTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionListResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ScaleSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ScaleSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TextClassificationMultilabelTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.TextClassificationMultilabelTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageModelSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageModelSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateLinkResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateLinkResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MarketplaceSubscriptionResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.MarketplaceSubscriptionResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DatastoresDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.DatastoresDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PartialMinimalTrackedResourceWithIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.PartialMinimalTrackedResourceWithIdentityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryDataContainersDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryDataContainersDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentModelTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentModelTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsExTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsExTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AssetJobOutputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.AssetJobOutputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryModelContainersCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryModelContainersCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputesUpdateIdleShutdownSettingWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputesUpdateIdleShutdownSettingWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.VulnerabilityFindingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.VulnerabilityFindingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AmlUserFeatureInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.AmlUserFeatureInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataVersionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataVersionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointsGetModelsMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointsGetModelsMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ContainerResourceRequirementsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.ContainerResourceRequirementsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.VirtualMachineSizeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.VirtualMachineSizeTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.LakeHouseArtifactTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.LakeHouseArtifactTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainerResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainerResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AzureDevOpsWebhookTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.AzureDevOpsWebhookTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointModelSkuCapacityPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointModelSkuCapacityPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.InferenceEndpointsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.machinelearningservices.generated.InferenceEndpointsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TopNFeaturesByAttributionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.TopNFeaturesByAttributionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.InferenceGroupsListSkusMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.InferenceGroupsListSkusMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainerResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainerResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.QuotaBasePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.QuotaBasePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionSharedAccessSignatureTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionSharedAccessSignatureTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelContainerPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelContainerPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MedianStoppingPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.MedianStoppingPolicyTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistConfigTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SharedPrivateLinkResourcePropertyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.SharedPrivateLinkResourcePropertyTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RecurrenceTriggerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RecurrenceTriggerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistItemsOperationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistItemsOperationsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedComputeIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedComputeIdentityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CapabilityHostPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.CapabilityHostPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.KubernetesSchemaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.KubernetesSchemaTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CognitiveServiceEndpointDeploymentResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.CognitiveServiceEndpointDeploymentResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelContainersDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelContainersDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FqdnEndpointsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.FqdnEndpointsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AssetReferenceBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.AssetReferenceBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryModelContainersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryModelContainersListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EarlyTerminationPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.EarlyTerminationPolicyTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DeltaModelCurrentStateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.DeltaModelCurrentStateTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentContainerPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentContainerPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkProvisionsProvisionManagedNetworkMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkProvisionsProvisionManagedNetworkMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistItemsAddBulkMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.057 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistItemsAddBulkMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionsCreateOrUpdateDeploymentMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionsCreateOrUpdateDeploymentMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.VolumeOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.VolumeOptionsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ExternalFqdnResponseInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.ExternalFqdnResponseInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.NlpVerticalFeaturizationSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.NlpVerticalFeaturizationSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RecurrenceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.RecurrenceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentContainersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentContainersListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UsageInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.UsageInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CodeContainersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.CodeContainersListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetSpecificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetSpecificationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentVersionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentVersionsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsRulesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsRulesListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceHubConfigTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceHubConfigTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AssetJobInputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.AssetJobInputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.InferenceGroupsGetDeltaModelsStatusAsyncWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.InferenceGroupsGetDeltaModelsStatusAsyncWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CodeContainersDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.CodeContainersDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MonitorComputeConfigurationBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.MonitorComputeConfigurationBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeatureImportanceSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeatureImportanceSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelContainerInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelContainerInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EstimatedVMPricesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.EstimatedVMPricesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.BatchRetrySettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.BatchRetrySettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageObjectDetectionBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageObjectDetectionBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageInstanceSegmentationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageInstanceSegmentationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointContentSafetyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointContentSafetyTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ScriptsToExecuteTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.ScriptsToExecuteTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UriFileDataVersionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.UriFileDataVersionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AutoTargetLagsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.AutoTargetLagsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.InstanceTypeSchemaResourcesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.InstanceTypeSchemaResourcesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RouteTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.RouteTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataContainersDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataContainersDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentContainersGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentContainersGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CommandJobLimitsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.CommandJobLimitsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.NumericalDataDriftMetricThresholdTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.NumericalDataDriftMetricThresholdTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryDataContainersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryDataContainersListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ColumnTransformerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.ColumnTransformerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionsDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionsDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ScaleSettingsInformationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.ScaleSettingsInformationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MLTableDataTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.MLTableDataTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MonitoringThresholdTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.MonitoringThresholdTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CronTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.CronTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelVersionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelVersionPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.InferencePoolsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.InferencePoolsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TableVerticalTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.TableVerticalTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointModelSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointModelSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainersListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionsGetDeploymentWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionsGetDeploymentWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OperationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.OperationInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiPolicyPropertiesBasicResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiPolicyPropertiesBasicResourceInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceApplicationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceApplicationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobScheduleActionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobScheduleActionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedResourceGroupSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedResourceGroupSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobBaseInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobBaseInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UpdateWorkspaceQuotasTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.UpdateWorkspaceQuotasTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.025 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobResourceConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobResourceConfigurationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UsageAndQuotaDetailsInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.UsageAndQuotaDetailsInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OperationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.OperationsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AutoScalePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.AutoScalePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MonitoringInputDataBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.MonitoringInputDataBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceFeaturesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceFeaturesListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeatureResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeatureResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AmlTokenTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.AmlTokenTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TargetUtilizationScaleSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.TargetUtilizationScaleSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceAutologgerSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceAutologgerSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentVersionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentVersionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeatureInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeatureInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceConnectivityEndpointsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceConnectivityEndpointsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CustomTargetLagsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.CustomTargetLagsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.BatchPipelineComponentDeploymentConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.BatchPipelineComponentDeploymentConfigurationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsOperationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsOperationsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CosmosDbSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.CosmosDbSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelContainerResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelContainerResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CollectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.CollectionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedOnlineEndpointDeploymentResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedOnlineEndpointDeploymentResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MonitoringTargetTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.MonitoringTargetTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryModelVersionsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryModelVersionsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainersCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainersCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryDataContainersCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryDataContainersCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ScaleUnitConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.machinelearningservices.generated.ScaleUnitConfigurationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SeasonalityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.SeasonalityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointResourcePropertiesBasicResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointResourcePropertiesBasicResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.GroupStatusInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.GroupStatusInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputesListKeysWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputesListKeysWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UriFolderDataVersionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.UriFolderDataVersionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RequestConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.RequestConfigurationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.InferenceContainerPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.InferenceContainerPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistItemBulkRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistItemBulkRequestTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiPoliciesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiPoliciesListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AutoNCrossValidationsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.AutoNCrossValidationsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OpenAIEndpointDeploymentResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.OpenAIEndpointDeploymentResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeatureWindowTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeatureWindowTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentContainersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentContainersListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ScheduleActionBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ScheduleActionBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointScheduleActionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointScheduleActionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistItemPropertiesBasicResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistItemPropertiesBasicResourceInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AmlComputeNodeInformationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.AmlComputeNodeInformationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryCodeContainersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryCodeContainersListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiPolicyOperationsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiPolicyOperationsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CreateMonitorActionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.CreateMonitorActionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AmlComputeNodesInformationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.AmlComputeNodesInformationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceDataMountTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceDataMountTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsRulesDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsRulesDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.StaticInputDataTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.StaticInputDataTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointModelSkuRateLimitRulePatternPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointModelSkuRateLimitRulePatternPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobLimitsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobLimitsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeatureAttributionMetricThresholdTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeatureAttributionMetricThresholdTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceLastOperationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceLastOperationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RequestLoggingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.RequestLoggingTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SchedulePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.SchedulePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryCodeContainersDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryCodeContainersDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DeltaModelStatusRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.DeltaModelStatusRequestTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.BatchDeploymentsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.BatchDeploymentsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkProvisionStatusInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkProvisionStatusInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FqdnEndpointsPropertyBagTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.FqdnEndpointsPropertyBagTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionsPublishMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionsPublishMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedIdentityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataContainerInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataContainerInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistriesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.020 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistriesListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointModelsInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointModelsInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CodeContainerResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.CodeContainerResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OpenAIEndpointResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.OpenAIEndpointResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.IdentityConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.IdentityConfigurationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.GetBlobReferenceSasRequestDtoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.GetBlobReferenceSasRequestDtoTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainerResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainerResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AvailableQuotaPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.AvailableQuotaPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistPropertiesBasicResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistPropertiesBasicResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataVersionBasePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataVersionBasePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointInferenceEndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointInferenceEndpointTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelVersionsPublishMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelVersionsPublishMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.GroupModelConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.GroupModelConfigurationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainersCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainersCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateLinkResourcesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateLinkResourcesListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessInferenceEndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessInferenceEndpointTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobBasePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobBasePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ActualCapacityInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ActualCapacityInfoTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UriFileJobOutputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.UriFileJobOutputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.SkuTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistItemsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistItemsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeatureAttributionDriftMonitoringSignalTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeatureAttributionDriftMonitoringSignalTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PartialMinimalTrackedResourceWithSkuAndIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.PartialMinimalTrackedResourceWithSkuAndIdentityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DefaultScaleSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.DefaultScaleSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionsCreateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.025 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionsCreateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ForecastingTrainingSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ForecastingTrainingSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CustomMetricThresholdTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.CustomMetricThresholdTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MaterializationComputeResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.MaterializationComputeResourceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageLimitSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageLimitSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiPolicyContentFilterTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiPolicyContentFilterTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AksNetworkingConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.AksNetworkingConfigurationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobsCancelMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobsCancelMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainerPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainerPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainersGetEntityWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainersGetEntityWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ResizeSchemaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ResizeSchemaTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OutboundRulesCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.OutboundRulesCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FqdnEndpointDetailTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.FqdnEndpointDetailTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AzureDatastoreTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.AzureDatastoreTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SetupScriptsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.SetupScriptsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentVersionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentVersionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PartialBatchDeploymentPartialMinimalTrackedResourceWithPropertieTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.PartialBatchDeploymentPartialMinimalTrackedResourceWithPropertieTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ObjectiveTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ObjectiveTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryPrivateLinkServiceConnectionStateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryPrivateLinkServiceConnectionStateTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspacesDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspacesDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessComputeSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessComputeSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistriesDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistriesDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.VirtualMachineSizeListResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.VirtualMachineSizeListResultInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OutboundRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.OutboundRuleTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AssetContainerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.AssetContainerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.KubernetesPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.KubernetesPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionPropertiesV2BasicResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionPropertiesV2BasicResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.BanditPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.BanditPolicyTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CustomServiceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.machinelearningservices.generated.CustomServiceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageModelDistributionSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageModelDistributionSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MonitoringSignalBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.MonitoringSignalBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DeploymentResourceConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.DeploymentResourceConfigurationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServiceTagDestinationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServiceTagDestinationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryPrivateEndpointConnectionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryPrivateEndpointConnectionPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MLFlowModelJobInputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.MLFlowModelJobInputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.BuildContextTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.BuildContextTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TensorFlowTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.TensorFlowTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataVersionBaseResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataVersionBaseResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistOperationsCreateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistOperationsCreateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.IdentityForCmkTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.IdentityForCmkTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TextNerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.TextNerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.VirtualMachineImageTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.VirtualMachineImageTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataVersionBaseInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataVersionBaseInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.InferenceGroupsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.InferenceGroupsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UsagesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.UsagesListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MarketplaceSubscriptionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.MarketplaceSubscriptionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.BayesianSamplingAlgorithmTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.BayesianSamplingAlgorithmTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentContainersGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentContainersGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OnlineDeploymentsListSkusMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.machinelearningservices.generated.OnlineDeploymentsListSkusMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CognitiveServicesSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.CognitiveServicesSkuTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistItemsCreateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiBlocklistItemsCreateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FqdnEndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.FqdnEndpointTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceDataDiskTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceDataDiskTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataPathAssetReferenceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataPathAssetReferenceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainerInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainerInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageDetailsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageDetailsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionsDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionsDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistriesCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistriesCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentContainersCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentContainersCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkListResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataQualityMetricThresholdBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataQualityMetricThresholdBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityVersionResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryTrackedResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryTrackedResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MLTableJobOutputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.MLTableJobOutputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspacesResyncKeysMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspacesResyncKeysMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiPolicyOperationsCreateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiPolicyOperationsCreateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceCreatedByTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceCreatedByTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryModelContainersDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryModelContainersDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SkuCapacityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.SkuCapacityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainersDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainersDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ContentSafetyEndpointDeploymentResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ContentSafetyEndpointDeploymentResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SchedulesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.SchedulesListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.NumericalPredictionDriftMetricThresholdTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.NumericalPredictionDriftMetricThresholdTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ForecastHorizonTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.machinelearningservices.generated.ForecastHorizonTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointModelPropertiesInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointModelPropertiesInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FixedInputDataTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.FixedInputDataTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OnlineRequestSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.OnlineRequestSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ResourceQuotaInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ResourceQuotaInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ResourceConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ResourceConfigurationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ProbeSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.ProbeSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.BatchEndpointsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.BatchEndpointsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryCodeContainersCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryCodeContainersCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PasswordTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.PasswordTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SkuResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.SkuResourceInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryCodeVersionsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryCodeVersionsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SamplingAlgorithmTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.SamplingAlgorithmTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TargetRollingWindowSizeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.TargetRollingWindowSizeTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MonitorEmailNotificationSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.machinelearningservices.generated.MonitorEmailNotificationSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ArmResourceIdTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ArmResourceIdTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryModelVersionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryModelVersionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PartialBatchDeploymentTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.PartialBatchDeploymentTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.NoneAuthTypeWorkspaceConnectionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.NoneAuthTypeWorkspaceConnectionPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AutoSeasonalityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.AutoSeasonalityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainerInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainerInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CustomTargetRollingWindowSizeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.CustomTargetRollingWindowSizeTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeRuntimeDtoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeRuntimeDtoTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentsGetInWorkspaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentsGetInWorkspaceMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataContainerPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataContainerPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentContainersDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentContainersDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputesDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputesDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MLTableJobInputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.MLTableJobInputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.NodeStateCountsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.NodeStateCountsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MonitoringFeatureFilterBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.MonitoringFeatureFilterBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentVersionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentVersionsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SchedulesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.SchedulesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ClassificationTrainingSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ClassificationTrainingSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CustomSeasonalityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.CustomSeasonalityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ClusterUpdatePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ClusterUpdatePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentContainersCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentContainersCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentContainersDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentContainersDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CodeVersionsDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.CodeVersionsDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataQualityMonitoringSignalTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataQualityMonitoringSignalTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointDestinationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointDestinationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OutboundRulesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.OutboundRulesListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.GridSamplingAlgorithmTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.GridSamplingAlgorithmTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EstimatedVMPriceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.machinelearningservices.generated.EstimatedVMPriceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.QuotasListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.QuotasListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MonitorDefinitionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.MonitorDefinitionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionPropertiesV2BasicResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionPropertiesV2BasicResourceInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageModelSettingsClassificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageModelSettingsClassificationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MarketplaceSubscriptionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.MarketplaceSubscriptionInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UserAssignedIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.machinelearningservices.generated.UserAssignedIdentityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryModelVersionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryModelVersionsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DeploymentLogsInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.DeploymentLogsInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointOutboundRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointOutboundRuleTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OperationListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.OperationListResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceContainerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceContainerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceEnvironmentInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeInstanceEnvironmentInfoTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MonitorServerlessSparkComputeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.MonitorServerlessSparkComputeTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TextClassificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.TextClassificationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SparkJobPythonEntryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.SparkJobPythonEntryTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointResourceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataContainersCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataContainersCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TargetLagsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.TargetLagsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentVersionsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentVersionsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PredictionDriftMetricThresholdBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.PredictionDriftMetricThresholdBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AllNodesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.AllNodesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TruncationSelectionPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.TruncationSelectionPolicyTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionManagedIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionManagedIdentityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TriggerBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.TriggerBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CustomModelJobInputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.CustomModelJobInputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.StringArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.StringArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.NetworkAclsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.NetworkAclsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MarketplaceSubscriptionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.machinelearningservices.generated.MarketplaceSubscriptionPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SpeechEndpointDeploymentResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.SpeechEndpointDeploymentResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelVersionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelVersionsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataContainersGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataContainersGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVariableTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVariableTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobResourcesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobResourcesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageModelSettingsObjectDetectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageModelSettingsObjectDetectionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionsBackfillMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionsBackfillMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobOutputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobOutputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataCollectorTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataCollectorTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryDataVersionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryDataVersionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ResourceIdTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ResourceIdTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataGenerationVerticalTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataGenerationVerticalTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentResourcePropertiesBasicResourceArmPaginatedResTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentResourcePropertiesBasicResourceArmPaginatedResTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.StackEnsembleSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.StackEnsembleSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryDataContainersGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryDataContainersGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ContainerResourceSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ContainerResourceSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AzureOpenAiHyperParametersTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.AzureOpenAiHyperParametersTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentVersionsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryComponentVersionsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DestinationAssetTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.DestinationAssetTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UriFolderJobInputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.UriFolderJobInputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MarketplacePlanTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.machinelearningservices.generated.MarketplacePlanTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CodeContainerPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.CodeContainerPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeRecurrenceScheduleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeRecurrenceScheduleTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FqdnOutboundRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.FqdnOutboundRuleTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.NlpVerticalLimitSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.NlpVerticalLimitSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SkuSettingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.SkuSettingTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CategoricalDataQualityMetricThresholdTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.CategoricalDataQualityMetricThresholdTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SpeechEndpointResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.SpeechEndpointResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UsageNameTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.UsageNameTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataVersionsPublishMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataVersionsPublishMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelVersionResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelVersionResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OutboundRuleListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.OutboundRuleListResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UserIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.UserIdentityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageSweepSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageSweepSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionsDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionsDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentContainerResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentContainerResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DockerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.DockerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionsGetAllModelsWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionsGetAllModelsWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputesListNodesMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputesListNodesMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentVersionsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SystemServiceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.SystemServiceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedOnlineEndpointResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedOnlineEndpointResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsRulesCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsRulesCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MonitorNotificationSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.MonitorNotificationSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistriesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistriesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsRulesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsRulesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DistillationJobTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.machinelearningservices.generated.DistillationJobTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspacePrivateEndpointResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspacePrivateEndpointResourceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ClassificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.machinelearningservices.generated.ClassificationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AvailableQuotaArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.AvailableQuotaArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OutboundRulesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.OutboundRulesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DeploymentLogsRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.DeploymentLogsRequestTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.NodesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.NodesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.NotificationSettingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.NotificationSettingTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataVersionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataVersionsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelVersionsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelVersionsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainersDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainersDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FinetuningDetailsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.FinetuningDetailsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AmlTokenComputeIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.AmlTokenComputeIdentityTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsBasicResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsBasicResourceInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiPolicyOperationsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionRaiPolicyOperationsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryRegionArmDetailsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryRegionArmDetailsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistItemPropertiesBasicResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistItemPropertiesBasicResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.BindOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.BindOptionsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.QuotaUpdateParametersTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.QuotaUpdateParametersTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeSchedulesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeSchedulesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainersGetEntityWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetContainersGetEntityWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionBackfillRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionBackfillRequestTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.VolumeDefinitionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.VolumeDefinitionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PackageDetailsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.PackageDetailsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ClusterUpdateParametersTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ClusterUpdateParametersTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataDriftMetricThresholdBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataDriftMetricThresholdBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CapabilityHostsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.CapabilityHostsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsOperationsPutMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsOperationsPutMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainersCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentContainersCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DatasetReferenceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.DatasetReferenceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ResourceBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ResourceBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageClassificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageClassificationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SharedPrivateLinkResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.SharedPrivateLinkResourceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PtuQuotasListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.PtuQuotasListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SystemCreatedStorageAccountTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.SystemCreatedStorageAccountTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobInputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobInputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AadAuthTypeWorkspaceConnectionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.AadAuthTypeWorkspaceConnectionPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.019 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentContainersGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentContainersGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.LiteralJobInputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.LiteralJobInputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AssetBaseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.AssetBaseTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputesUpdateDataMountsWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputesUpdateDataMountsWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryModelContainersGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryModelContainersGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WebhookTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.WebhookTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputesGetAllowedResizeSizesWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputesGetAllowedResizeSizesWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiPoliciesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiPoliciesListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobServiceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobServiceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionsDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionsDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageModelDistributionSettingsObjectDetectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageModelDistributionSettingsObjectDetectionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistItemPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiBlocklistItemPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentVersionsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentVersionsDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageObjectDetectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageObjectDetectionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SparkJobEntryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.SparkJobEntryTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionUpdateParameterTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionUpdateParameterTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CategoricalDataDriftMetricThresholdTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.CategoricalDataDriftMetricThresholdTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainerPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturestoreEntityContainerPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TritonModelJobInputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.TritonModelJobInputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionPropertiesV2Tests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionPropertiesV2Tests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionPersonalAccessTokenTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionPersonalAccessTokenTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RaiPolicyOperationsCreateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.RaiPolicyOperationsCreateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SweepJobLimitsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.SweepJobLimitsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ConnectionsListDeploymentsMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.ConnectionsListDeploymentsMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputeStartStopScheduleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputeStartStopScheduleTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelContainersGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelContainersGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PartialRegistryPartialTrackedResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.PartialRegistryPartialTrackedResourceTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.OnlineScaleSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.OnlineScaleSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataLakeAnalyticsSchemaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataLakeAnalyticsSchemaTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.QuotasUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.QuotasUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CapabilityHostsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.CapabilityHostsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataContainersListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataContainersListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistriesRemoveRegionsMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistriesRemoveRegionsMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturesetVersionsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.WorkspaceConnectionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentContainersDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryEnvironmentContainersDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointDeploymentResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.JobBaseResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.JobBaseResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.IndexColumnTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.IndexColumnTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SparkJobScalaEntryTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.SparkJobScalaEntryTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ContentSafetyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ContentSafetyTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RollingInputDataTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RollingInputDataTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CodeVersionsPublishMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.CodeVersionsPublishMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.PrivateEndpointConnectionPropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ContentSafetyEndpointResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ContentSafetyEndpointResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkProvisionOptionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkProvisionOptionsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EndpointsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.machinelearningservices.generated.EndpointsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryPrivateEndpointConnectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryPrivateEndpointConnectionTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ScheduleInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ScheduleInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AutoMLVerticalTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.AutoMLVerticalTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ImageInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ImageInfoTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistriesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistriesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.LabelGenerationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.LabelGenerationTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.SchedulesDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.SchedulesDeleteMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.VulnerabilityDetailsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.VulnerabilityDetailsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComponentContainerInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComponentContainerInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsOperationsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.ManagedNetworkSettingsOperationsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.UriFileJobInputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.UriFileJobInputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessEndpointsListMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.CodeContainerInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.CodeContainerInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataVersionsDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataVersionsDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ComputesUpdateCustomServicesWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.machinelearningservices.generated.ComputesUpdateCustomServicesWithResponseMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RegistryDataVersionsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.RegistryDataVersionsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PersonalComputeInstanceSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.PersonalComputeInstanceSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FineTuningVerticalTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.FineTuningVerticalTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.PartialMinimalTrackedResourceWithSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.machinelearningservices.generated.PartialMinimalTrackedResourceWithSkuTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.AssignedUserTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.AssignedUserTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.MLFlowModelJobOutputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.MLFlowModelJobOutputTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.DataContainerResourceArmPaginatedResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.DataContainerResourceArmPaginatedResultTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ServerlessOfferTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.machinelearningservices.generated.ServerlessOfferTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.FeaturizationSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.FeaturizationSettingsTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.ModelVersionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.ModelVersionInnerTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TeacherModelEndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0 s -- in com.azure.resourcemanager.machinelearningservices.generated.TeacherModelEndpointTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.RandomSamplingAlgorithmTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.machinelearningservices.generated.RandomSamplingAlgorithmTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionsPublishMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.EnvironmentVersionsPublishMockTests
[INFO] Running com.azure.resourcemanager.machinelearningservices.generated.TritonModelJobOutputTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.machinelearningservices.generated.TritonModelJobOutputTests
[INFO] 
[INFO] Results:
[INFO] 
[ERROR] Failures: 
[ERROR]   AutoMLJobTests.testDeserialize:52 expected: <fakeTokenPlaceholder> but was: <nsugisn>
[INFO] 
[ERROR] Tests run: 1166, Failures: 1, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  21.628 s
[INFO] Finished at: 2025-11-15T18:38:30Z
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.2.5:test (default-test) on project azure-resourcemanager-machinelearningservices: There are test failures.
[ERROR] 
[ERROR] Please refer to /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-machinelearningservices/target/surefire-reports for the individual test results.
[ERROR] Please refer to dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.
[ERROR] -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

```
**stderr**
```
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.

```
</details>

<details>
<summary>monitor</summary>

**stdout**
```
[INFO] Scanning for projects...
[INFO] 
[INFO] ------< com.azure.resourcemanager:azure-resourcemanager-monitor >-------
[INFO] Building Microsoft Azure SDK for Monitor Management 1.0.0-beta.1
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ azure-resourcemanager-monitor ---
[INFO] Copying 3 resources from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ azure-resourcemanager-monitor ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 681 source files with javac [debug release 11 module-path] to target/classes
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-monitor/src/main/java/com/azure/resourcemanager/monitor/implementation/MonitorClientImpl.java: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-monitor/src/main/java/com/azure/resourcemanager/monitor/implementation/MonitorClientImpl.java uses or overrides a deprecated API.
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-monitor/src/main/java/com/azure/resourcemanager/monitor/implementation/MonitorClientImpl.java: Recompile with -Xlint:deprecation for details.
[INFO] 
[INFO] --- build-helper:3.0.0:add-test-source (add-test-source) @ azure-resourcemanager-monitor ---
[INFO] Test Source directory: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-monitor/src/samples added.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ azure-resourcemanager-monitor ---
[INFO] skip non existing resourceDirectory /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-monitor/src/test/resources
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ azure-resourcemanager-monitor ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 574 source files with javac [debug release 11 module-path] to target/test-classes
[INFO] 
[INFO] --- surefire:3.2.5:test (default-test) @ azure-resourcemanager-monitor ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkScopesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.602 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkScopesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationsListByResourceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationsListByResourceMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ManagedServiceIdentityAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.021 s -- in com.azure.resourcemanager.monitor.generated.ManagedServiceIdentityAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.monitor.generated.NetworkSecurityPerimeterConfigurationListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 s -- in com.azure.resourcemanager.monitor.generated.NetworkSecurityPerimeterConfigurationListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MultiMetricCriteriaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in com.azure.resourcemanager.monitor.generated.MultiMetricCriteriaTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricDefinitionsListAtSubscriptionScopeMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.032 s -- in com.azure.resourcemanager.monitor.generated.MetricDefinitionsListAtSubscriptionScopeMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleIngestionQuotasTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleIngestionQuotasTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricsIngestionEndpointSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.MetricsIngestionEndpointSpecTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EntitiesDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.EntitiesDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PredictiveAutoscalePolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.PredictiveAutoscalePolicyTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkScopesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkScopesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MultiPromQLCriteriaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.MultiPromQLCriteriaTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ApplicationInsightsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.ApplicationInsightsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.HealthModelListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.monitor.generated.HealthModelListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspacesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspacesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.WindowsFirewallLogsDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.WindowsFirewallLogsDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleAgentSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleAgentSettingsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActionDetailTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.ActionDetailTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssuePropertiesUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.IssuePropertiesUpdateTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkServiceConnectionStateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkServiceConnectionStateTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ContextTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.ContextTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScopedResourceListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.ScopedResourceListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.InvestigationResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.monitor.generated.InvestigationResultInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationsListByDataCollectionEndpointMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationsListByDataCollectionEndpointMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PagedRelatedAlertInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.PagedRelatedAlertInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DirectDataSourcesSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.monitor.generated.DirectDataSourcesSpecTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsListNspMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsListNspMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointLogsIngestionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointLogsIngestionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SyslogDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.monitor.generated.SyslogDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.WindowsEventLogDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.WindowsEventLogDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssueResourceListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.monitor.generated.IssueResourceListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AutoscaleNotificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.AutoscaleNotificationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.UserIdentityPropertiesAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.UserIdentityPropertiesAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricSingleDimensionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.MetricSingleDimensionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScheduledQueryRuleOperationsGetNspWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.ScheduledQueryRuleOperationsGetNspWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertResourceCollectionTests
[ERROR] Tests run: 2, Failures: 2, Errors: 0, Skipped: 0, Time elapsed: 0.026 s <<< FAILURE! -- in com.azure.resourcemanager.monitor.generated.MetricAlertResourceCollectionTests
[ERROR] com.azure.resourcemanager.monitor.generated.MetricAlertResourceCollectionTests.testSerialize -- Time elapsed: 0.020 s <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <systemAssigned> but was: <SystemAssigned>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at com.azure.resourcemanager.monitor@1.0.0-beta.1/com.azure.resourcemanager.monitor.generated.MetricAlertResourceCollectionTests.testSerialize(MetricAlertResourceCollectionTests.java:137)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[ERROR] com.azure.resourcemanager.monitor.generated.MetricAlertResourceCollectionTests.testDeserialize -- Time elapsed: 0.003 s <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <systemAssigned> but was: <SystemAssigned>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at com.azure.resourcemanager.monitor@1.0.0-beta.1/com.azure.resourcemanager.monitor.generated.MetricAlertResourceCollectionTests.testDeserialize(MetricAlertResourceCollectionTests.java:30)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[INFO] Running com.azure.resourcemanager.monitor.generated.IssuesAddOrUpdateAlertsWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.025 s -- in com.azure.resourcemanager.monitor.generated.IssuesAddOrUpdateAlertsWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorPrivateLinkScopePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorPrivateLinkScopePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RelationshipInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.RelationshipInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogFilesDataSourceSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.LogFilesDataSourceSettingsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertPropertiesPatchTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertPropertiesPatchTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IngestionQuotasLogsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.IngestionQuotasLogsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DestinationsSpecAzureMonitorMetricsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.DestinationsSpecAzureMonitorMetricsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SignalDefinitionsDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.SignalDefinitionsDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationsDeleteByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationsDeleteByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssuesDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.IssuesDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointResourceIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointResourceIdentityTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ThresholdRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.ThresholdRuleTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RelatedResourcesInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.RelatedResourcesInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EntitiesListByHealthModelMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.026 s -- in com.azure.resourcemanager.monitor.generated.EntitiesListByHealthModelMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IngestionQuotasTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.IngestionQuotasTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SignalDefinitionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.044 s -- in com.azure.resourcemanager.monitor.generated.SignalDefinitionInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssueResourceUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.IssueResourceUpdateTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PerfCounterDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.monitor.generated.PerfCounterDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ProvisioningIssueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.ProvisioningIssueTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceResourceInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkResourceInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AutoscaleSettingsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.110 s -- in com.azure.resourcemanager.monitor.generated.AutoscaleSettingsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EntityInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.EntityInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DiscoveryRulesCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.monitor.generated.DiscoveryRulesCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ManagedIdentityAuthenticationSettingPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.ManagedIdentityAuthenticationSettingPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EntityPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.EntityPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AlertRulePatchPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AlertRulePatchPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.HealthModelsCreateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.017 s -- in com.azure.resourcemanager.monitor.generated.HealthModelsCreateMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricDefinitionCollectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.MetricDefinitionCollectionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.NetworkSecurityPerimeterConfigurationPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.NetworkSecurityPerimeterConfigurationPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.018 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AlertRuleListTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.AlertRuleListTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AlertRuleLeafConditionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.AlertRuleLeafConditionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScheduledQueryRulesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in com.azure.resourcemanager.monitor.generated.ScheduledQueryRulesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkScopesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkScopesListMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AuthenticationSettingListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.AuthenticationSettingListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationsCreateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationsCreateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetadataValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.MetadataValueTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActivityLogAlertAllOfConditionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.ActivityLogAlertAllOfConditionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AutoscaleSettingResourceCollectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.AutoscaleSettingResourceCollectionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataSourcesSpecDataImportsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.DataSourcesSpecDataImportsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointConfigurationAccessTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointConfigurationAccessTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleReferencesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleReferencesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RelationshipPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.RelationshipPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertsCreateOrUpdateWithResponseMockTests
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.005 s <<< FAILURE! -- in com.azure.resourcemanager.monitor.generated.MetricAlertsCreateOrUpdateWithResponseMockTests
[ERROR] com.azure.resourcemanager.monitor.generated.MetricAlertsCreateOrUpdateWithResponseMockTests.testCreateOrUpdateWithResponse -- Time elapsed: 0.004 s <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <systemAssigned> but was: <SystemAssigned>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at com.azure.resourcemanager.monitor@1.0.0-beta.1/com.azure.resourcemanager.monitor.generated.MetricAlertsCreateOrUpdateWithResponseMockTests.testCreateOrUpdateWithResponse(MetricAlertsCreateOrUpdateWithResponseMockTests.java:81)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[INFO] Running com.azure.resourcemanager.monitor.generated.ScaleCapacityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.ScaleCapacityTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DiscoveryRulesListByHealthModelMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.DiscoveryRulesListByHealthModelMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ConditionFailingPeriodsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.ConditionFailingPeriodsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MicrosoftFabricDestinationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.MicrosoftFabricDestinationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspacesGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspacesGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.HealthModelPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.HealthModelPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkScopesCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkScopesCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ManagedServiceIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.ManagedServiceIdentityTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IncidentInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.IncidentInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ColumnDefinitionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.ColumnDefinitionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.StartInvestigationParametersTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.StartInvestigationParametersTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PagedRelatedResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.PagedRelatedResourceInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleResourceSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleResourceSkuTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationProxyOnlyResourceListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationProxyOnlyResourceListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActivityLogAlertsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in com.azure.resourcemanager.monitor.generated.ActivityLogAlertsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertsStatusListWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertsStatusListWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleDestinationsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleDestinationsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogFileSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.LogFileSettingsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScheduledQueryRuleResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.ScheduledQueryRuleResourceInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.TestNotificationDetailsResponseInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.TestNotificationDetailsResponseInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AutoscaleSettingsDeleteByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.AutoscaleSettingsDeleteByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AuthenticationSettingInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AuthenticationSettingInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OperationDisplayTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.OperationDisplayTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.StaticPromQLCriteriaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.StaticPromQLCriteriaTests
[INFO] Running com.azure.resourcemanager.monitor.generated.NetworkSecurityPerimeterTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.NetworkSecurityPerimeterTests
[INFO] Running com.azure.resourcemanager.monitor.generated.StreamDeclarationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.StreamDeclarationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EventCategoryCollectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.EventCategoryCollectionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricTriggerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.monitor.generated.MetricTriggerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RelationshipsDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.RelationshipsDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssuesListAlertsWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.IssuesListAlertsWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SenderAuthorizationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.SenderAuthorizationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActionGroupsEnableReceiverWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.ActionGroupsEnableReceiverWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetadataTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.MetadataTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionsCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionsCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DiscoveryRuleListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.DiscoveryRuleListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PerformanceCountersOTelDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.PerformanceCountersOTelDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertsGetByResourceGroupWithResponseMockTests
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.003 s <<< FAILURE! -- in com.azure.resourcemanager.monitor.generated.MetricAlertsGetByResourceGroupWithResponseMockTests
[ERROR] com.azure.resourcemanager.monitor.generated.MetricAlertsGetByResourceGroupWithResponseMockTests.testGetByResourceGroupWithResponse -- Time elapsed: 0.003 s <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <none> but was: <None>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at com.azure.resourcemanager.monitor@1.0.0-beta.1/com.azure.resourcemanager.monitor.generated.MetricAlertsGetByResourceGroupWithResponseMockTests.testGetByResourceGroupWithResponse(MetricAlertsGetByResourceGroupWithResponseMockTests.java:41)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[INFO] Running com.azure.resourcemanager.monitor.generated.OtelTracesDirectDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.OtelTracesDirectDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkScopedResourcesListByPrivateLinkScopeMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkScopedResourcesListByPrivateLinkScopeMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RetentionPolicyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.RetentionPolicyTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricNamespaceNameTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.MetricNamespaceNameTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IconDefinitionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.IconDefinitionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.HttpRequestInfoTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.HttpRequestInfoTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointResourceInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScheduledQueryRulesListMockTests
[ERROR] Tests run: 1, Failures: 1, Errors: 0, Skipped: 0, Time elapsed: 0.016 s <<< FAILURE! -- in com.azure.resourcemanager.monitor.generated.ScheduledQueryRulesListMockTests
[ERROR] com.azure.resourcemanager.monitor.generated.ScheduledQueryRulesListMockTests.testList -- Time elapsed: 0.015 s <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <userAssigned> but was: <UserAssigned>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at com.azure.resourcemanager.monitor@1.0.0-beta.1/com.azure.resourcemanager.monitor.generated.ScheduledQueryRulesListMockTests.testList(ScheduledQueryRulesListMockTests.java:47)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[INFO] Running com.azure.resourcemanager.monitor.generated.DynamicMetricCriteriaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.DynamicMetricCriteriaTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataImportSourcesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DataImportSourcesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointResourceListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointResourceListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActionGroupPatchBodyTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.ActionGroupPatchBodyTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateEndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.PrivateEndpointTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrometheusMetricsSignalDefinitionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.PrometheusMetricsSignalDefinitionPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricsContainersCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.MetricsContainersCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RecurrenceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.RecurrenceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EventHubDestinationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.EventHubDestinationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DimensionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.DimensionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogAnalyticsQuerySignalDefinitionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.LogAnalyticsQuerySignalDefinitionPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricsContainersListByAzureMonitorWorkspaceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.MetricsContainersListByAzureMonitorWorkspaceMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricBaselinesPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.monitor.generated.MetricBaselinesPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.FailoverConfigurationSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.FailoverConfigurationSpecTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EntityListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.EntityListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EventHubDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.EventHubDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OtelTracesDataSourceResourceAttributeRoutingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.OtelTracesDataSourceResourceAttributeRoutingTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActivityLogAlertsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.ActivityLogAlertsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureFunctionReceiverTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.AzureFunctionReceiverTests
[INFO] Running com.azure.resourcemanager.monitor.generated.InvestigationExecutionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.InvestigationExecutionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DynamicPromQLCriteriaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.DynamicPromQLCriteriaTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureAppPushReceiverTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AzureAppPushReceiverTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PlatformTelemetryDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.PlatformTelemetryDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScheduledQueryRuleCriteriaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.ScheduledQueryRuleCriteriaTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ExtensionDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.ExtensionDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RelatedAlertTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.RelatedAlertTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleResourceIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleResourceIdentityTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkScopedResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkScopedResourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PromQLCriteriaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.PromQLCriteriaTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.MetricSettingsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SignalAssignmentTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.SignalAssignmentTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DiscoveryRulePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DiscoveryRulePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogProfileResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.LogProfileResourceInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PredictiveValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.PredictiveValueTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ReferencesSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ReferencesSpecTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScaleRuleMetricDimensionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ScaleRuleMetricDimensionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataFlowTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.DataFlowTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ConfigurationAccessEndpointSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.ConfigurationAccessEndpointSpecTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LocationSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.LocationSpecTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SignalDefinitionsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.SignalDefinitionsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IncidentServiceConnectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.IncidentServiceConnectionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AutoscaleSettingsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.AutoscaleSettingsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertCriteriaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertCriteriaTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OperationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.OperationInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrometheusForwarderDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.PrometheusForwarderDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertStatusTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertStatusTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspacesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspacesListMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OperationsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.OperationsListMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IisLogsDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.IisLogsDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AutoscaleSettingsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.AutoscaleSettingsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceResourceListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceResourceListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SignalDefinitionListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in com.azure.resourcemanager.monitor.generated.SignalDefinitionListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogProfilesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.LogProfilesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ResourceAssociationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ResourceAssociationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertsDeleteByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertsDeleteByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EnableRequestTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.EnableRequestTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationsListByRuleMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationsListByRuleMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IncidentListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.IncidentListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssuePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.IssuePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkResourceListResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkResourceListResultInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OtelMetricsDirectDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.OtelMetricsDirectDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PredictiveResponseInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.PredictiveResponseInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.QueryFailingPeriodsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.QueryFailingPeriodsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SignalDefinitionsListByHealthModelMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.monitor.generated.SignalDefinitionsListByHealthModelMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricBaselinesResponseTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.010 s -- in com.azure.resourcemanager.monitor.generated.MetricBaselinesResponseTests
[INFO] Running com.azure.resourcemanager.monitor.generated.BaselineMetadataTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.BaselineMetadataTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogProfilesDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.LogProfilesDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricsContainerResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.MetricsContainerResourceInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EventCategoriesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.EventCategoriesListMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RelationshipsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.RelationshipsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActionGroupsListNspMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.ActionGroupsListNspMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RecurrentScheduleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.RecurrentScheduleTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ReferencesSpecEnrichmentDataTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.ReferencesSpecEnrichmentDataTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ResourceGraphQueryDiscoveryRulePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.ResourceGraphQueryDiscoveryRulePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AutoscaleSettingResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.AutoscaleSettingResourceInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DestinationsSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.DestinationsSpecTests
[INFO] Running com.azure.resourcemanager.monitor.generated.TimeSeriesBaselineTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.TimeSeriesBaselineTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricsContainerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.MetricsContainerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointFailoverConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointFailoverConfigurationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertResourcePatchTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertResourcePatchTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScheduledQueryRuleResourcePatchTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.ScheduledQueryRuleResourcePatchTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorMetricsDestinationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorMetricsDestinationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScheduledQueryRuleResourceCollectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.ScheduledQueryRuleResourceCollectionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AccessRulePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AccessRulePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OtelMetricsDataSourceResourceAttributeRoutingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.OtelMetricsDataSourceResourceAttributeRoutingTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ResourceMetricSignalDefinitionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.ResourceMetricSignalDefinitionPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AlertRuleIncidentsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.AlertRuleIncidentsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IncidentReceiverTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.IncidentReceiverTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.SkuTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkScopedResourcesCreateOrUpdateMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkScopedResourcesCreateOrUpdateMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationProxyOnlyResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationProxyOnlyResourceInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AccessRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AccessRuleTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceResourceUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceResourceUpdateTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.LogSettingsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.HealthModelsListByParentResourceMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.HealthModelsListByParentResourceMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleDirectDataSourcesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleDirectDataSourcesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionsListByPrivateLinkScopeWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionsListByPrivateLinkScopeWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ResolveConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ResolveConfigurationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActionListTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.ActionListTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RelatedAlertsInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.RelatedAlertsInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScopedResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ScopedResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ListParameterTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.ListParameterTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IdentityAutoGeneratedTests
[ERROR] Tests run: 2, Failures: 2, Errors: 0, Skipped: 0, Time elapsed: 0.009 s <<< FAILURE! -- in com.azure.resourcemanager.monitor.generated.IdentityAutoGeneratedTests
[ERROR] com.azure.resourcemanager.monitor.generated.IdentityAutoGeneratedTests.testSerialize -- Time elapsed: 0.002 s <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <none> but was: <None>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at com.azure.resourcemanager.monitor@1.0.0-beta.1/com.azure.resourcemanager.monitor.generated.IdentityAutoGeneratedTests.testSerialize(IdentityAutoGeneratedTests.java:30)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[ERROR] com.azure.resourcemanager.monitor.generated.IdentityAutoGeneratedTests.testDeserialize -- Time elapsed: 0.006 s <<< FAILURE!
org.opentest4j.AssertionFailedError: expected: <none> but was: <None>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at com.azure.resourcemanager.monitor@1.0.0-beta.1/com.azure.resourcemanager.monitor.generated.IdentityAutoGeneratedTests.testDeserialize(IdentityAutoGeneratedTests.java:21)
	at java.base/java.lang.reflect.Method.invoke(Method.java:566)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1541)

[INFO] Running com.azure.resourcemanager.monitor.generated.MetricsContainersGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.MetricsContainersGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.TagsResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.TagsResourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RelationshipsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.RelationshipsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SubscriptionScopeMetricsRequestBodyParametersTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.SubscriptionScopeMetricsRequestBodyParametersTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogFileSettingsTextTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.LogFileSettingsTextTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScheduledQueryRulesDeleteByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.ScheduledQueryRulesDeleteByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SingleMetricBaselineInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.SingleMetricBaselineInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.FetchInvestigationResultParametersTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.FetchInvestigationResultParametersTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RelatedResourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.RelatedResourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointResourceSkuTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointResourceSkuTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleResourceListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.027 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleResourceListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DiscoveryRulesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.DiscoveryRulesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.StorageTableDestinationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.StorageTableDestinationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EmailNotificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.EmailNotificationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataImportSourcesEventHubTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.DataImportSourcesEventHubTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAvailabilityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.MetricAvailabilityTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionPropertiesAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionPropertiesAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScheduledQueryRulePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.ScheduledQueryRulePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssuesFetchInvestigationResultWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.IssuesFetchInvestigationResultWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DiscoveryRulesDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.DiscoveryRulesDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorPrivateLinkScopeListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorPrivateLinkScopeListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RelationshipsListByHealthModelMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.monitor.generated.RelationshipsListByHealthModelMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RunParametersTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.RunParametersTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActivityLogAlertLeafConditionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.ActivityLogAlertLeafConditionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricCriteriaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.MetricCriteriaTests
[INFO] Running com.azure.resourcemanager.monitor.generated.InvestigationScopeTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.InvestigationScopeTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkScopedResourcesDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.019 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkScopedResourcesDeleteMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScheduledQueryRuleOperationsListNspMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.ScheduledQueryRuleOperationsListNspMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricNamespaceCollectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.MetricNamespaceCollectionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ModelDiscoverySettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ModelDiscoverySettingsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogAnalyticsSignalGroupTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.LogAnalyticsSignalGroupTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DiscoveryErrorTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DiscoveryErrorTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OriginAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.OriginAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LocalizableStringInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.LocalizableStringInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActivityLogAlertsDeleteByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.ActivityLogAlertsDeleteByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.NetworkSecurityProfileTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.NetworkSecurityProfileTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogsIngestionEndpointSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.LogsIngestionEndpointSpecTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EvaluationRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.EvaluationRuleTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OtelLogsDataSourceResourceAttributeRoutingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.OtelLogsDataSourceResourceAttributeRoutingTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActivityLogAlertsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.ActivityLogAlertsListMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.IdentityTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RuleResolveConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.RuleResolveConfigurationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogProfilesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.LogProfilesListMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EntitiesCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.EntitiesCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertStatusCollectionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertStatusCollectionInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EnrichmentDataTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.EnrichmentDataTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspacesCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspacesCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricDefinitionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.MetricDefinitionInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorPrivateLinkScopeInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorPrivateLinkScopeInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DynamicThresholdFailingPeriodsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DynamicThresholdFailingPeriodsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AgentSettingsSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AgentSettingsSpecTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationProxyOnlyResourcePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationProxyOnlyResourcePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsCreateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsCreateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DynamicDetectionRuleTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.DynamicDetectionRuleTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleMetadataTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleMetadataTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionListResultInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionListResultInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.StorageBlobTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.StorageBlobTests
[INFO] Running com.azure.resourcemanager.monitor.generated.UserAssignedIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.UserAssignedIdentityTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertSingleResourceMultipleMetricCriteriaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertSingleResourceMultipleMetricCriteriaTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssuesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.007 s -- in com.azure.resourcemanager.monitor.generated.IssuesListMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssuesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.IssuesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogFileTextSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.LogFileTextSettingsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureResourceManagerCommonTypesTrackedResourceUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AzureResourceManagerCommonTypesTrackedResourceUpdateTests
[INFO] Running com.azure.resourcemanager.monitor.generated.BaselinesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.034 s -- in com.azure.resourcemanager.monitor.generated.BaselinesListMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DiscoveryRuleInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.DiscoveryRuleInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AdxDestinationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AdxDestinationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssuesCreateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.IssuesCreateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OperationListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.OperationListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ResourceForUpdateIdentityTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.ResourceForUpdateIdentityTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationMetadataTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleAssociationMetadataTests
[INFO] Running com.azure.resourcemanager.monitor.generated.WebtestLocationAvailabilityCriteriaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.WebtestLocationAvailabilityCriteriaTests
[INFO] Running com.azure.resourcemanager.monitor.generated.NetworkSecurityPerimeterConfigurationInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.NetworkSecurityPerimeterConfigurationInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertMultipleResourceMultipleMetricCriteriaTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertMultipleResourceMultipleMetricCriteriaTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssuesListResourcesWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.IssuesListResourcesWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.HealthModelInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.HealthModelInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EventHubReceiverTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.EventHubReceiverTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AutoscaleSettingsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.026 s -- in com.azure.resourcemanager.monitor.generated.AutoscaleSettingsListMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceDefaultIngestionSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceDefaultIngestionSettingsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActivityLogAlertsGetByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.ActivityLogAlertsGetByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionsDeleteMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionsDeleteMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IngestionEndpointsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.IngestionEndpointsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SignalGroupTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.021 s -- in com.azure.resourcemanager.monitor.generated.SignalGroupTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsDeleteByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsDeleteByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OtelLogsDirectDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.OtelLogsDirectDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AuthenticationSettingPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AuthenticationSettingPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogicAppReceiverTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.LogicAppReceiverTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricsLimitsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.MetricsLimitsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointMetadataTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointMetadataTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssuesAddOrUpdateResourcesWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.IssuesAddOrUpdateResourcesWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssuesStartInvestigationWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.IssuesStartInvestigationWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRuleEndpointsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRuleEndpointsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActionGroupsGetTestNotificationsAtActionGroupResourceLevelWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.ActionGroupsGetTestNotificationsAtActionGroupResourceLevelWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogProfileResourcePatchTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.LogProfileResourcePatchTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogProfilePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.LogProfilePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertsStatusListByNameWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertsStatusListByNameWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EntitiesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.EntitiesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EndpointsSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.EndpointsSpecTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertsListMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.WebhookReceiverTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.WebhookReceiverTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MonitoringAccountDestinationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.MonitoringAccountDestinationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.TimeWindowTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.TimeWindowTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertActionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertActionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceMetricsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceMetricsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SignalDefinitionsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.SignalDefinitionsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActivityLogAlertActionGroupTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.ActivityLogAlertActionGroupTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricValueTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.MetricValueTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AutoscaleProfileInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AutoscaleProfileInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScaleRuleInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ScaleRuleInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AccessRulePropertiesSubscriptionsItemTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AccessRulePropertiesSubscriptionsItemTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricDimensionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.MetricDimensionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActionGroupPatchTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ActionGroupPatchTests
[INFO] Running com.azure.resourcemanager.monitor.generated.InvestigationMetadataInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.InvestigationMetadataInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AutoscaleSettingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.AutoscaleSettingTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AccessModeSettingsExclusionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AccessModeSettingsExclusionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.NetworkRuleSetTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.NetworkRuleSetTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AlertRulePatchObjectTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AlertRulePatchObjectTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsGetNspWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsGetNspWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureResourceSignalGroupTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AzureResourceSignalGroupTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogAnalyticsDestinationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.LogAnalyticsDestinationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AuthenticationSettingsListByHealthModelMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in com.azure.resourcemanager.monitor.generated.AuthenticationSettingsListByHealthModelMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertStatusPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertStatusPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EntityCoordinatesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.EntityCoordinatesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.StorageBlobDestinationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.StorageBlobDestinationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceSignalGroupTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AzureMonitorWorkspaceSignalGroupTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogFilesDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in com.azure.resourcemanager.monitor.generated.LogFilesDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PredictiveMetricsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.PredictiveMetricsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionRulesDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionRulesDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SignalDefinitionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.SignalDefinitionPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ConditionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ConditionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.IssueResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.IssueResourceInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AlertRuleIncidentsListByAlertRuleMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AlertRuleIncidentsListByAlertRuleMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScheduledQueryRulesListByResourceGroupMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in com.azure.resourcemanager.monitor.generated.ScheduledQueryRulesListByResourceGroupMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AuthenticationSettingsDeleteWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AuthenticationSettingsDeleteWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SingleBaselineTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.SingleBaselineTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricDefinitionsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in com.azure.resourcemanager.monitor.generated.MetricDefinitionsListMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ResourceForUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.ResourceForUpdateTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScheduledQueryRulesCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.ScheduledQueryRulesCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricsContainerResourceListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.MetricsContainerResourceListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateEndpointAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.PrivateEndpointAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.monitor.generated.UserIdentityPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.UserIdentityPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScaleActionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ScaleActionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActionGroupsDeleteByResourceGroupWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.ActionGroupsDeleteByResourceGroupWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkResourcesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkResourcesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.WebhookNotificationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.WebhookNotificationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.RelationshipListResultTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.RelationshipListResultTests
[INFO] Running com.azure.resourcemanager.monitor.generated.HealthModelsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.HealthModelsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkScopedResourcesGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkScopedResourcesGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ArmRoleReceiverTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.ArmRoleReceiverTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricNamespaceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.MetricNamespaceInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AuthenticationSettingsCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AuthenticationSettingsCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OtelTracesDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.OtelTracesDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointMetricsIngestionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointMetricsIngestionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OtelDataSourceResourceAttributeRoutingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.OtelDataSourceResourceAttributeRoutingTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AutoscaleSettingResourcePatchTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.AutoscaleSettingResourcePatchTests
[INFO] Running com.azure.resourcemanager.monitor.generated.TimeSeriesElementTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.TimeSeriesElementTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ItsmReceiverTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ItsmReceiverTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SubscriptionScopeMetricDefinitionInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.SubscriptionScopeMetricDefinitionInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ApplicationInsightsTopologyDiscoveryRulePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.ApplicationInsightsTopologyDiscoveryRulePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.SubscriptionScopeMetricDefinitionCollectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.SubscriptionScopeMetricDefinitionCollectionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EventHubDirectDestinationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.EventHubDirectDestinationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricNamespacesListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.MetricNamespacesListMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AuthenticationSettingsGetWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AuthenticationSettingsGetWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AutomationRunbookReceiverTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AutomationRunbookReceiverTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionPropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.PrivateEndpointConnectionPropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AlertRulePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.AlertRulePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EmailReceiverTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.EmailReceiverTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OtelLogsDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.OtelLogsDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.EntityAlertsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.004 s -- in com.azure.resourcemanager.monitor.generated.EntityAlertsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsListMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.011 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointsListMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogProfileCollectionTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.LogProfileCollectionTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DependenciesSignalGroupTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DependenciesSignalGroupTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LocalizableStringAutoGeneratedTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.LocalizableStringAutoGeneratedTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AlertConfigurationTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AlertConfigurationTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActivityLogAlertResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ActivityLogAlertResourceInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.OtelMetricsDataSourceTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.OtelMetricsDataSourceTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ProvisioningIssuePropertiesTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ProvisioningIssuePropertiesTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActionGroupsGetNspWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.ActionGroupsGetNspWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.PrivateLinkResourcesListByPrivateLinkScopeWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.002 s -- in com.azure.resourcemanager.monitor.generated.PrivateLinkResourcesListByPrivateLinkScopeWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogsQuotaSpecTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.LogsQuotaSpecTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AgentSettingTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AgentSettingTests
[INFO] Running com.azure.resourcemanager.monitor.generated.MetricAlertResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.MetricAlertResourceInnerTests
[INFO] Running com.azure.resourcemanager.monitor.generated.HealthModelUpdateTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.HealthModelUpdateTests
[INFO] Running com.azure.resourcemanager.monitor.generated.LogProfilesCreateOrUpdateWithResponseMockTests
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.003 s -- in com.azure.resourcemanager.monitor.generated.LogProfilesCreateOrUpdateWithResponseMockTests
[INFO] Running com.azure.resourcemanager.monitor.generated.DataCollectionEndpointNetworkAclsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.DataCollectionEndpointNetworkAclsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.AccessModeSettingsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.AccessModeSettingsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ActionsTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ActionsTests
[INFO] Running com.azure.resourcemanager.monitor.generated.ScopedResourceInnerTests
[INFO] Tests run: 2, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.001 s -- in com.azure.resourcemanager.monitor.generated.ScopedResourceInnerTests
[INFO] 
[INFO] Results:
[INFO] 
[ERROR] Failures: 
[ERROR]   IdentityAutoGeneratedTests.testDeserialize:21 expected: <none> but was: <None>
[ERROR]   IdentityAutoGeneratedTests.testSerialize:30 expected: <none> but was: <None>
[ERROR]   MetricAlertResourceCollectionTests.testDeserialize:30 expected: <systemAssigned> but was: <SystemAssigned>
[ERROR]   MetricAlertResourceCollectionTests.testSerialize:137 expected: <systemAssigned> but was: <SystemAssigned>
[ERROR]   MetricAlertsCreateOrUpdateWithResponseMockTests.testCreateOrUpdateWithResponse:81 expected: <systemAssigned> but was: <SystemAssigned>
[ERROR]   MetricAlertsGetByResourceGroupWithResponseMockTests.testGetByResourceGroupWithResponse:41 expected: <none> but was: <None>
[ERROR]   ScheduledQueryRulesListMockTests.testList:47 expected: <userAssigned> but was: <UserAssigned>
[INFO] 
[ERROR] Tests run: 746, Failures: 7, Errors: 0, Skipped: 0
[INFO] 
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  16.565 s
[INFO] Finished at: 2025-11-15T18:43:16Z
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-surefire-plugin:3.2.5:test (default-test) on project azure-resourcemanager-monitor: There are test failures.
[ERROR] 
[ERROR] Please refer to /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-monitor/target/surefire-reports for the individual test results.
[ERROR] Please refer to dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.
[ERROR] -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

```
**stderr**
```
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.

```
</details>

<details>
<summary>network</summary>

**stdout**
```
[INFO] Scanning for projects...
[INFO] 
[INFO] ------< com.azure.resourcemanager:azure-resourcemanager-network >-------
[INFO] Building Microsoft Azure SDK for Network Management 1.0.0-beta.1
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ azure-resourcemanager-network ---
[INFO] Copying 3 resources from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ azure-resourcemanager-network ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 2392 source files with javac [debug release 11 module-path] to target/classes
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/main/java/com/azure/resourcemanager/network/implementation/NetworkManagementClientImpl.java: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/main/java/com/azure/resourcemanager/network/implementation/NetworkManagementClientImpl.java uses or overrides a deprecated API.
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/main/java/com/azure/resourcemanager/network/implementation/NetworkManagementClientImpl.java: Recompile with -Xlint:deprecation for details.
[INFO] 
[INFO] --- build-helper:3.0.0:add-test-source (add-test-source) @ azure-resourcemanager-network ---
[INFO] Test Source directory: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/samples added.
[INFO] 
[INFO] --- resources:3.3.1:testResources (default-testResources) @ azure-resourcemanager-network ---
[INFO] skip non existing resourceDirectory /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/resources
[INFO] 
[INFO] --- compiler:3.13.0:testCompile (default-testCompile) @ azure-resourcemanager-network ---
[INFO] Recompiling the module because of changed dependency.
[INFO] Compiling 2170 source files with javac [debug release 11 module-path] to target/test-classes
[INFO] -------------------------------------------------------------
[ERROR] COMPILATION ERROR : 
[INFO] -------------------------------------------------------------
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersCreateOrUpdateWithResponseMockTests.java:[14,1] a type with the same simple name is already defined by the single-type-import of com.azure.resourcemanager.network.NetworkManager
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersGetByResourceGroupWithResponseMockTests.java:[14,1] a type with the same simple name is already defined by the single-type-import of com.azure.resourcemanager.network.NetworkManager
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListByResourceGroupMockTests.java:[15,1] a type with the same simple name is already defined by the single-type-import of com.azure.resourcemanager.network.NetworkManager
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListMockTests.java:[15,1] a type with the same simple name is already defined by the single-type-import of com.azure.resourcemanager.network.NetworkManager
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersCreateOrUpdateWithResponseMockTests.java:[33,9] reference to NetworkManager is ambiguous
  both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersCreateOrUpdateWithResponseMockTests.java:[33,34] reference to NetworkManager is ambiguous
  both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersCreateOrUpdateWithResponseMockTests.java:[38,9] reference to NetworkManager is ambiguous
  both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersGetByResourceGroupWithResponseMockTests.java:[29,9] reference to NetworkManager is ambiguous
  both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersGetByResourceGroupWithResponseMockTests.java:[29,34] reference to NetworkManager is ambiguous
  both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersGetByResourceGroupWithResponseMockTests.java:[34,9] reference to NetworkManager is ambiguous
  both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListByResourceGroupMockTests.java:[30,9] reference to NetworkManager is ambiguous
  both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListByResourceGroupMockTests.java:[30,34] reference to NetworkManager is ambiguous
  both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListByResourceGroupMockTests.java:[35,23] reference to NetworkManager is ambiguous
  both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListMockTests.java:[30,9] reference to NetworkManager is ambiguous
  both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListMockTests.java:[30,34] reference to NetworkManager is ambiguous
  both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListMockTests.java:[35,23] reference to NetworkManager is ambiguous
  both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[INFO] 16 errors 
[INFO] -------------------------------------------------------------
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  24.698 s
[INFO] Finished at: 2025-11-15T18:45:46Z
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.13.0:testCompile (default-testCompile) on project azure-resourcemanager-network: Compilation failure: Compilation failure: 
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersCreateOrUpdateWithResponseMockTests.java:[14,1] a type with the same simple name is already defined by the single-type-import of com.azure.resourcemanager.network.NetworkManager
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersGetByResourceGroupWithResponseMockTests.java:[14,1] a type with the same simple name is already defined by the single-type-import of com.azure.resourcemanager.network.NetworkManager
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListByResourceGroupMockTests.java:[15,1] a type with the same simple name is already defined by the single-type-import of com.azure.resourcemanager.network.NetworkManager
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListMockTests.java:[15,1] a type with the same simple name is already defined by the single-type-import of com.azure.resourcemanager.network.NetworkManager
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersCreateOrUpdateWithResponseMockTests.java:[33,9] reference to NetworkManager is ambiguous
[ERROR]   both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersCreateOrUpdateWithResponseMockTests.java:[33,34] reference to NetworkManager is ambiguous
[ERROR]   both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersCreateOrUpdateWithResponseMockTests.java:[38,9] reference to NetworkManager is ambiguous
[ERROR]   both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersGetByResourceGroupWithResponseMockTests.java:[29,9] reference to NetworkManager is ambiguous
[ERROR]   both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersGetByResourceGroupWithResponseMockTests.java:[29,34] reference to NetworkManager is ambiguous
[ERROR]   both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersGetByResourceGroupWithResponseMockTests.java:[34,9] reference to NetworkManager is ambiguous
[ERROR]   both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListByResourceGroupMockTests.java:[30,9] reference to NetworkManager is ambiguous
[ERROR]   both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListByResourceGroupMockTests.java:[30,34] reference to NetworkManager is ambiguous
[ERROR]   both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListByResourceGroupMockTests.java:[35,23] reference to NetworkManager is ambiguous
[ERROR]   both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListMockTests.java:[30,9] reference to NetworkManager is ambiguous
[ERROR]   both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListMockTests.java:[30,34] reference to NetworkManager is ambiguous
[ERROR]   both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-network/src/test/java/com/azure/resourcemanager/network/generated/NetworkManagersListMockTests.java:[35,23] reference to NetworkManager is ambiguous
[ERROR]   both class com.azure.resourcemanager.network.NetworkManager in com.azure.resourcemanager.network and interface com.azure.resourcemanager.network.models.NetworkManager in com.azure.resourcemanager.network.models match
[ERROR] -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

```
**stderr**
```

```
</details>

<details>
<summary>programmableconnectivity</summary>

**stdout**
```
AutoRest code generation utility [cli version: 3.7.2; node: v20.19.5]
(C) 2018 Microsoft Corporation.
https://aka.ms/autorest
info    | AutoRest core version selected from configuration: 3.9.7.
info    |    Loading AutoRest core      '/home/runner/.autorest/@autorestcore@3.9.7/nodemodules/@autorest/core/dist' (3.9.7)
info    |    Loading local AutoRest extension '@autorest/java' (/home/runner/work/autorest.java/autorest.java)
info    |    Loading local AutoRest extension '@autorest/java.fluent' (/home/runner/work/autorest.java/autorest.java/fluentgen)
info    |    Loading AutoRest extension '@autorest/modelerfour' (4.26.2->4.26.2)
error   | [Exception] No input files provided.

Use --help to get help information or see https://aka.ms/autorest/cli for additional documentation
error   |   Error: [Exception] No input files provided.

Use --help to get help information or see https://aka.ms/autorest/cli for additional documentation
error   | Autorest completed with an error. If you think the error message is unclear, or is a bug, please declare an issues at https://github.com/Azure/autorest/issues with the error message you are seeing.

```
**stderr**
```

```
</details>

<details>
<summary>resourcegraph</summary>

**stdout**
```
[INFO] Scanning for projects...
[INFO] 
[INFO] ---< com.azure.resourcemanager:azure-resourcemanager-resourcegraph >----
[INFO] Building Microsoft Azure SDK for ResourceGraph Management 1.0.0-beta.1
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- resources:3.3.1:resources (default-resources) @ azure-resourcemanager-resourcegraph ---
[INFO] Copying 3 resources from src/main/resources to target/classes
[INFO] 
[INFO] --- compiler:3.13.0:compile (default-compile) @ azure-resourcemanager-resourcegraph ---
[INFO] Recompiling the module because of changed source code.
[INFO] Compiling 70 source files with javac [debug release 11 module-path] to target/classes
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientImpl.java: /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientImpl.java uses or overrides a deprecated API.
[INFO] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientImpl.java: Recompile with -Xlint:deprecation for details.
[INFO] -------------------------------------------------------------
[ERROR] COMPILATION ERROR : 
[INFO] -------------------------------------------------------------
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/fluent/ResourceGraphClient.java:[26,12] method getEndpoint() is already defined in interface com.azure.resourcemanager.resourcegraph.fluent.ResourceGraphClient
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientImpl.java:[64,26] variable endpoint is already defined in class com.azure.resourcemanager.resourcegraph.implementation.ResourceGraphClientImpl
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientImpl.java:[71,19] method getEndpoint() is already defined in class com.azure.resourcemanager.resourcegraph.implementation.ResourceGraphClientImpl
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientImpl.java:[170,93] variable endpoint is already defined in constructor ResourceGraphClientImpl(com.azure.core.http.HttpPipeline,com.azure.core.util.serializer.SerializerAdapter,java.time.Duration,com.azure.core.management.AzureEnvironment,java.lang.String,java.lang.String)
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientBuilder.java:[41,20] variable endpoint is already defined in class com.azure.resourcemanager.resourcegraph.implementation.ResourceGraphClientBuilder
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientBuilder.java:[49,39] method endpoint(java.lang.String) is already defined in class com.azure.resourcemanager.resourcegraph.implementation.ResourceGraphClientBuilder
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientBuilder.java:[125,16] variable localEndpoint is already defined in method buildClient()
[INFO] 7 errors 
[INFO] -------------------------------------------------------------
[INFO] ------------------------------------------------------------------------
[INFO] BUILD FAILURE
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  2.255 s
[INFO] Finished at: 2025-11-15T18:54:57Z
[INFO] ------------------------------------------------------------------------
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-compiler-plugin:3.13.0:compile (default-compile) on project azure-resourcemanager-resourcegraph: Compilation failure: Compilation failure: 
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/fluent/ResourceGraphClient.java:[26,12] method getEndpoint() is already defined in interface com.azure.resourcemanager.resourcegraph.fluent.ResourceGraphClient
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientImpl.java:[64,26] variable endpoint is already defined in class com.azure.resourcemanager.resourcegraph.implementation.ResourceGraphClientImpl
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientImpl.java:[71,19] method getEndpoint() is already defined in class com.azure.resourcemanager.resourcegraph.implementation.ResourceGraphClientImpl
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientImpl.java:[170,93] variable endpoint is already defined in constructor ResourceGraphClientImpl(com.azure.core.http.HttpPipeline,com.azure.core.util.serializer.SerializerAdapter,java.time.Duration,com.azure.core.management.AzureEnvironment,java.lang.String,java.lang.String)
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientBuilder.java:[41,20] variable endpoint is already defined in class com.azure.resourcemanager.resourcegraph.implementation.ResourceGraphClientBuilder
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientBuilder.java:[49,39] method endpoint(java.lang.String) is already defined in class com.azure.resourcemanager.resourcegraph.implementation.ResourceGraphClientBuilder
[ERROR] /home/runner/work/autorest.java/autorest.java/fluent_generated/azure-resourcemanager-resourcegraph/src/main/java/com/azure/resourcemanager/resourcegraph/implementation/ResourceGraphClientBuilder.java:[125,16] variable localEndpoint is already defined in method buildClient()
[ERROR] -> [Help 1]
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException

```
**stderr**
```

```
</details>

<details>
<summary>widget</summary>

**stdout**
```
AutoRest code generation utility [cli version: 3.7.2; node: v20.19.5]
(C) 2018 Microsoft Corporation.
https://aka.ms/autorest
info    | AutoRest core version selected from configuration: 3.9.7.
info    |    Loading AutoRest core      '/home/runner/.autorest/@autorestcore@3.9.7/nodemodules/@autorest/core/dist' (3.9.7)
info    |    Loading local AutoRest extension '@autorest/java' (/home/runner/work/autorest.java/autorest.java)
info    |    Loading local AutoRest extension '@autorest/java.fluent' (/home/runner/work/autorest.java/autorest.java/fluentgen)
info    |    Loading AutoRest extension '@autorest/modelerfour' (4.26.2->4.26.2)
error   | [Exception] No input files provided.

Use --help to get help information or see https://aka.ms/autorest/cli for additional documentation
error   |   Error: [Exception] No input files provided.

Use --help to get help information or see https://aka.ms/autorest/cli for additional documentation
error   | Autorest completed with an error. If you think the error message is unclear, or is a bug, please declare an issues at https://github.com/Azure/autorest/issues with the error message you are seeing.

```
**stderr**
```

```
</details>
