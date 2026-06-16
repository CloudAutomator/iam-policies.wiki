# History

## 2025-11-18
- (ecs) add DescribeServices, ListServices, UpdateService
- (applicationautoscaling) add DescribeScalableTargets, RegisterScalableTarget

## 2025-10-15
- (backup) add ListRecoveryPointsByBackupVault

## 2025-10-09
- (backup) add DescribeCopyJob, StartCopyJob

## 2025-09-10
- (kms) add CreateGrant, Decrypt, GenerateDataKeyWithoutPlainText, ReEncrypt

## 2025-09-08
- (iam) add CreateServiceLinkedRole

## 2025-08-06
- (computeoptimizer) add GetEnrollmentStatus, UpdateEnrollmentStatus, GetEC2InstanceRecommendations, GetRDSDatabaseRecommendations

## 2025-07-09
- (elasticache) add DescribeCacheClusters, ModifyCacheCluster, ModifyReplicationGroup
- (pricing) add GetProducts

## 2025-05-21
- (ec2) add DeleteNatGateway, DeleteRoute

## 2025-04-23
- (ec2) add CreateNatGateway, CreateRoute, DescribeNatGateways, DescribeRouteTables

## 2025-01-15
- (elasticfilesystem) add DescribeFileSystems

## 2024-10-30
- (backup) add DescribeBackupJob

## 2024-06-20
- (ec2) add DescribeLockedSnapshots

## 2024-01-10
- (backup) add DescribeRegionSettings
- (dynamodb) add ListTables

## 2023-12-13
- (fsx) add DescribeVolumes

## 2023-10-12
- (s3) add GetBucketLocation

## 2023-09-27
- (backup) add ListBackupVaults, StartBackupJob
- (s3) add GetBucketVersioning, ListAllMyBuckets

## 2023-06-20
- (iam) add PassRole

## 2023-06-02
- (ecs) add DescribeClusters, DescribeTasks, ListClusters, ListTaskDefinitionFamilies, ListTasks, RunTask, StopTask

## 2023-04-28
- (cloudformation) add DescribeStacks

## 2023-01-16
- (lambda) add InvokeFunction, ListFunctions

## 2022-11-14
- (fsx) add TagResource

## 2022-10-21
- (fsx) add CreateBackup, DeleteBackup, DescribeBackups, DescribeFileSystems

## 2022-10-17
- (kms) add DescribeKey, ListAliases, ListKeys

## 2022-04-04
- (workspaces) add RebuildWorkspaces

## 2022-03-02
- (iam) add DetachUserPolicy

## 2021-05-18
- (iam) add AttachUserPolicy, GetUser

## 2021-05-07
- (redshift) add CreateTags

## 2020-09-24
- (workspaces) add RebootWorkspaces

## 2020-09-01
- (elb) add DeregisterTargets, DescribeTargetGroups, DescribeTargetHealth, RegisterTargets

## 2020-05-28
- (tag) add GetResources

## 2020-03-26
- (workspaces) add StartWorkspaces

## 2020-03-06
- (iam) add ListAttachedUserPolicies

## 2020-02-18
- (ec2) add DescribeInternetGateways

## 2020-02-06
- (sqs) remove DeleteMessage, ReceiveMessage

## 2019-12-09
- (ssm) add ListCommandInvocations

## 2019-05-14
- (sqs) add GetQueueAttributes

## 2019-03-04
- (sqs) add AddPermission, RemovePermission

## 2019-01-18
- (workspaces) add DescribeTags, DescribeWorkspaceBundles, DescribeWorkspaceDirectories, DescribeWorkspacesConnectionStatus
- (iam) add UpdateAssumeRolePolicy

## 2019-01-17
- (rds) add StartDBCluster, StopDBCluster

## 2018-03-19
- (iam) add ListUsers

## 2017-12-26
- (rds) add StartDBInstance, StopDBInstance

## 2017-03-16
- (iam) add config:DeleteConfigRule

## 2017-03-08
- (iam) add config:DescribeConfigRules, config:DescribeDeliveryChannels, config:PutConfigRule, config:PutDeliveryChannel

## 2016-08-03
- (rds) add CreateDBInstance

## 2016-07-21
- (rds) add CopyDBClusterSnapshot, CreateDBClusterSnapshot, DeleteDBCluster, DeleteDBClusterSnapshot, DescribeDBClusterParameterGroups, DescribeDBClusterParameters, DescribeDBClusters, DescribeDBClusterSnapshots, ModifyDBCluster, RestoreDBClusterFromSnapshot

## 2016-05-25
- (iam) add AttachRolePolicy, CreatePolicy, CreatePolicyVersion, CreateRole, DeletePolicy, DeletePolicyVersion, DeleteRole, DeleteRolePolicy, DetachRolePolicy, GetPolicy, GetPolicyVersion, GetRole, ListPolicies, ListPolicyVersions, ListRoles, SetDefaultPolicyVersion

## 2016-04-27
- (ssm) add SendCommand

## 2015-12-14
- (workspaces) add DescribeWorkspaces, TerminateWorkspaces

## 2015-10-05
- (ec2) add AuthorizeSecurityGroupIngress, RevokeSecurityGroupIngress

## 2015-08-24
- (elb) add DeregisterInstancesFromLoadBalancer, DescribeInstanceHealth, DescribeLoadBalancers, DescribeTags, RegisterInstancesWithLoadBalancer

## 2015-07-01
- (rds) add DeleteDBInstance, DescribeDBInstances, DescribeDBParameterGroups, DescribeDBParameters, DescribeDBSecurityGroups, DescribeDBSubnetGroups, DescribeOptionGroups, DescribeOrderableDBInstanceOptions, ModifyDBInstance, RebootDBInstance, RestoreDBInstanceFromDBSnapshot

## 2014-11-10
- (ec2) add AllocateAddress, AssignPrivateIpAddresses, AssociateAddress, AttachNetworkInterface, AttachVolume, CopyImage, CopySnapshot, CreateImage, CreateNetworkInterface, CreateSnapshot, CreateTags, CreateVolume, DeleteSnapshot, DeleteTags, DeregisterImage, DescribeAddresses, DescribeAvailabilityZones, DescribeImageAttribute, DescribeImages, DescribeInstanceAttribute, DescribeInstanceStatus, DescribeInstances, DescribeKeyPairs, DescribeNetworkInterfaceAttribute, DescribeNetworkInterfaces, DescribeRegions, DescribeSecurityGroups, DescribeSnapshotAttribute, DescribeSnapshots, DescribeSubnets, DescribeTags, DescribeVolumeAttribute, DescribeVolumeStatus, DescribeVolumes, DescribeVpcAttribute, DescribeVpcs, ModifyInstanceAttribute, ModifyNetworkInterfaceAttribute, ModifyVolumeAttribute, RebootInstances, RegisterImage, ReportInstanceStatus, RunInstances, StartInstances, StopInstances
- (rds) add AddTagsToResource, CopyDBSnapshot, CreateDBSnapshot, DeleteDBSnapshot, DescribeDBInstances, DescribeDBSnapshots, ListTagsForResource, RemoveTagsFromResource
- (redshift) add CopyClusterSnapshot, CreateCluster, CreateClusterSnapshot, DeleteCluster, DeleteClusterSnapshot, DescribeClusterParameterGroups, DescribeClusterSecurityGroups, DescribeClusterSnapshots, DescribeClusterSubnetGroups, DescribeClusterVersions, DescribeClusters, DescribeDefaultClusterParameters, DescribeHsmClientCertificates, DescribeHsmConfigurations, DescribeLoggingStatus, DescribeOrderableClusterOptions, DescribeResize, DisableLogging, DisableSnapshotCopy, EnableLogging, EnableSnapshotCopy, RestoreFromClusterSnapshot
- (route53) add ChangeResourceRecordSets, GetChange, GetHostedZone, ListHostedZones, ListResourceRecordSets, route53domains:ListDomains
- (sqs) add DeleteMessage, GetQueueUrl, ListQueues, ReceiveMessage, SendMessage

## 2014-10-29
- (ec2) add AllocateAddress, AssignPrivateIpAddresses, AssociateAddress, AttachNetworkInterface, AttachVolume, CopyImage, CopySnapshot, CreateImage, CreateNetworkInterface, CreateSnapshot, CreateTags, CreateVolume, DeleteSnapshot, DeleteTags, DeregisterImage, DescribeAddresses, DescribeAvailabilityZones, DescribeImageAttribute, DescribeImages, DescribeInstanceAttribute, DescribeInstanceStatus, DescribeInstances, DescribeKeyPairs, DescribeNetworkInterfaceAttribute, DescribeNetworkInterfaces, DescribeRegions, DescribeSecurityGroups, DescribeSnapshotAttribute, DescribeSnapshots, DescribeSubnets, DescribeTags, DescribeVolumeAttribute, DescribeVolumeStatus, DescribeVolumes, DescribeVpcAttribute, DescribeVpcs, ModifyInstanceAttribute, ModifyNetworkInterfaceAttribute, ModifyVolumeAttribute, RebootInstances, RegisterImage, ReportInstanceStatus, RunInstances, StartInstances, StopInstances
- (rds) add AddTagsToResource, CopyDBSnapshot, CreateDBSnapshot, DeleteDBSnapshot, DescribeDBInstances, DescribeDBSnapshots, ListTagsForResource, RemoveTagsFromResource,
- (route53) ChangeResourceRecordSets, GetChange, GetHostedZone, ListHostedZones, ListResourceRecordSets
- (route53domains) ListDomains,
- (sqs) DeleteMessage, GetQueueUrl, ListQueues, ReceiveMessage, SendMessage
