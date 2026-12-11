# Reference: TAK Server 5.9 REST Endpoints

*Source:* TAK Server 5.9-RELEASE-24 (the tak.gov Docker release). Extracted on 2026-12-11 from the Spring `@RequestMapping` annotations in `takserver-war` and `WEB-INF/classes` with `javap`, plus the servlet registrations in `ApiConfiguration`. The official server's OpenAPI document is generated at runtime, so this is the static equivalent.

*Path rules:* controllers that extend `BaseRestController` are served under `/Marti/api`. Other controllers (OAuth, login, register, file and VBM config) are served from the root as shown. `ANY` means the mapping names no HTTP method.

*Totals:* 436 controller mappings + 7 sync servlets. The otakrs implementation scope is in `api/openapi/marti-api.yaml` (see [Web-Services](Web-Services)).

| Group | Endpoints |
|---|---|
| [`/Marti/api/`](#martiapi) | 1 |
| [`/Marti/api/activeconnections`](#martiapiactiveconnections) | 1 |
| [`/Marti/api/authentication`](#martiapiauthentication) | 4 |
| [`/Marti/api/cadownload`](#martiapicadownload) | 1 |
| [`/Marti/api/cadownloadenabled`](#martiapicadownloadenabled) | 1 |
| [`/Marti/api/certadmin`](#martiapicertadmin) | 11 |
| [`/Marti/api/citrap`](#martiapicitrap) | 6 |
| [`/Marti/api/clearFederationEvents`](#martiapiclearfederationevents) | 1 |
| [`/Marti/api/clientEndPoints`](#martiapiclientendpoints) | 1 |
| [`/Marti/api/contacts`](#martiapicontacts) | 3 |
| [`/Marti/api/cops`](#martiapicops) | 2 |
| [`/Marti/api/cot`](#martiapicot) | 7 |
| [`/Marti/api/database`](#martiapidatabase) | 1 |
| [`/Marti/api/datafeeds`](#martiapidatafeeds) | 15 |
| [`/Marti/api/device`](#martiapidevice) | 19 |
| [`/error`](#error) | 1 |
| [`/Marti/api/excheck`](#martiapiexcheck) | 18 |
| [`/Marti/api/federatecagroups`](#martiapifederatecagroups) | 3 |
| [`/Marti/api/federatecahops`](#martiapifederatecahops) | 1 |
| [`/Marti/api/federatecatokenauth`](#martiapifederatecatokenauth) | 1 |
| [`/Marti/api/federatecertificates`](#martiapifederatecertificates) | 3 |
| [`/Marti/api/federatecontacts`](#martiapifederatecontacts) | 1 |
| [`/Marti/api/federatedetails`](#martiapifederatedetails) | 3 |
| [`/Marti/api/federategroupconfig`](#martiapifederategroupconfig) | 1 |
| [`/Marti/api/federategroups`](#martiapifederategroups) | 3 |
| [`/Marti/api/federategroupsmap`](#martiapifederategroupsmap) | 3 |
| [`/Marti/api/federatemissions`](#martiapifederatemissions) | 1 |
| [`/Marti/api/federate-outbound-groups-hop-limit`](#martiapifederate-outbound-groups-hop-limit) | 3 |
| [`/Marti/api/federateremotegroups`](#martiapifederateremotegroups) | 1 |
| [`/Marti/api/federates`](#martiapifederates) | 1 |
| [`/Marti/api/federationconfig`](#martiapifederationconfig) | 3 |
| [`/Marti/api/fednum`](#martiapifednum) | 1 |
| [`/files`](#files) | 2 |
| [`/Marti/api/files`](#martiapifiles) | 6 |
| [`/Marti/api/generateAndSaveFederationJwtToken`](#martiapigenerateandsavefederationjwttoken) | 1 |
| [`/Marti/api/generateFederationJwtToken`](#martiapigeneratefederationjwttoken) | 1 |
| [`/Marti/api/groupprefix`](#martiapigroupprefix) | 1 |
| [`/Marti/api/groups`](#martiapigroups) | 11 |
| [`/Marti/api/home`](#martiapihome) | 1 |
| [`/Marti/api/iconimage`](#martiapiiconimage) | 1 |
| [`/Marti/api/iconset`](#martiapiiconset) | 2 |
| [`/Marti/api/iconseturl`](#martiapiiconseturl) | 1 |
| [`/Marti/api/icon`](#martiapiicon) | 1 |
| [`/Marti/api/iconurl`](#martiapiiconurl) | 1 |
| [`/Marti/api/injectors`](#martiapiinjectors) | 4 |
| [`/Marti/api/inputs`](#martiapiinputs) | 10 |
| [`/Marti/api/ldap-user-management`](#martiapildap-user-management) | 25 |
| [`/locate`](#locate) | 1 |
| [`/login`](#login) | 6 |
| [`/logout`](#logout) | 1 |
| [`/Marti/api/maplayers`](#martiapimaplayers) | 5 |
| [`/Marti/api/repeater`](#martiapirepeater) | 4 |
| [`/Marti/api/missioncount`](#martiapimissioncount) | 1 |
| [`/Marti/api/missions`](#martiapimissions) | 113 |
| [`/Marti/api/node`](#martiapinode) | 1 |
| [`/Marti/api/outgoingconnections`](#martiapioutgoingconnections) | 5 |
| [`/Marti/api/outgoingconnectionstatus`](#martiapioutgoingconnectionstatus) | 2 |
| [`/Marti/api/pagedmissions`](#martiapipagedmissions) | 1 |
| [`/Marti/api/plugins`](#martiapiplugins) | 11 |
| [`/Marti/api/properties`](#martiapiproperties) | 6 |
| [`/Marti/api/qos`](#martiapiqos) | 9 |
| [`/register`](#register) | 4 |
| [`/Marti/api/resources`](#martiapiresources) | 1 |
| [`/Marti/api/retention`](#martiapiretention) | 10 |
| [`/Marti/api/security`](#martiapisecurity) | 4 |
| [`/Marti/api/signal`](#martiapisignal) | 7 |
| [`/Marti/api/subscriptions`](#martiapisubscriptions) | 6 |
| [`/Marti/api/subscription`](#martiapisubscription) | 1 |
| [`/Marti/api/sync`](#martiapisync) | 5 |
| [`/Marti/api/tls`](#martiapitls) | 7 |
| [`/Marti/api/token`](#martiapitoken) | 3 |
| [`/token`](#token) | 2 |
| [`/Marti/api/uidsearch`](#martiapiuidsearch) | 1 |
| [`/Marti/api/user-management`](#martiapiuser-management) | 10 |
| [`/Marti/api/users`](#martiapiusers) | 2 |
| [`/Marti/api/util`](#martiapiutil) | 3 |
| [`/vbm`](#vbm) | 3 |
| [`/Marti/api/ver`](#martiapiver) | 1 |
| [`/Marti/api/version`](#martiapiversion) | 3 |
| [`/Marti/api/video`](#martiapivideo) | 5 |
| [`/Marti/api/xmpp`](#martiapixmpp) | 2 |
| [`/Marti/sync`](#martisync) | 7 |

## /Marti/api/

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/` | `CotQueryApi#getAllSearches` |

## /Marti/api/activeconnections

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/activeconnections` | `FederationApi#getActiveConnections` |

## /Marti/api/authentication

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/authentication/config` | `SecurityAuthenticationApi#getAuthConfig` |
| POST | `/Marti/api/authentication/config` | `SecurityAuthenticationApi#testAuthConfig` |
| PUT | `/Marti/api/authentication/config` | `SecurityAuthenticationApi#modifyAuthConfig` |
| POST | `/Marti/api/authentication/config/detect` | `SecurityAuthenticationApi#detectLdapConfig` |

## /Marti/api/cadownload

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/cadownload` | `FederationApi#getFederateRootCertificate` |

## /Marti/api/cadownloadenabled

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/cadownloadenabled` | `FederationApi#isCaDownloadEnabled` |

## /Marti/api/certadmin

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/certadmin/cert` | `CertManagerAdminApi#getAll` |
| GET | `/Marti/api/certadmin/cert/active` | `CertManagerAdminApi#getActive` |
| DELETE | `/Marti/api/certadmin/cert/delete/{ids}` | `CertManagerAdminApi#deleteCertificates` |
| GET | `/Marti/api/certadmin/cert/download/{ids}` | `CertManagerAdminApi#downloadCertificates` |
| GET | `/Marti/api/certadmin/cert/expired` | `CertManagerAdminApi#getExpired` |
| GET | `/Marti/api/certadmin/cert/replaced` | `CertManagerAdminApi#getReplaced` |
| DELETE | `/Marti/api/certadmin/cert/revoke/{ids}` | `CertManagerAdminApi#revokeCertificates` |
| GET | `/Marti/api/certadmin/cert/revoked` | `CertManagerAdminApi#getRevoked` |
| DELETE | `/Marti/api/certadmin/cert/{hash}` | `CertManagerAdminApi#revokeCertificate` |
| GET | `/Marti/api/certadmin/cert/{hash}` | `CertManagerAdminApi#getCertificate` |
| GET | `/Marti/api/certadmin/cert/{hash}/download` | `CertManagerAdminApi#downloadCertificate` |

## /Marti/api/citrap

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/citrap` | `CITrapReportAPI#searchReports` |
| POST | `/Marti/api/citrap` | `CITrapReportAPI#postReport` |
| DELETE | `/Marti/api/citrap/{id}` | `CITrapReportAPI#deleteReport` |
| GET | `/Marti/api/citrap/{id}` | `CITrapReportAPI#getReport` |
| PUT | `/Marti/api/citrap/{id}` | `CITrapReportAPI#putReport` |
| POST | `/Marti/api/citrap/{id}/attachment` | `CITrapReportAPI#addAttachment` |

## /Marti/api/clearFederationEvents

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/clearFederationEvents` | `FederationApi#clearDisruptionData` |

## /Marti/api/clientEndPoints

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/clientEndPoints` | `ContactManagerApi#getClientEndpoints` |

## /Marti/api/contacts

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/contacts/all` | `ContactsApi#getAllContactsLite` |
| GET | `/Marti/api/contacts/all/full` | `ContactsApi#getAllContacts` |
| GET | `/Marti/api/contacts/all/lite` | `ContactsApi#getAllContactsLiteWithUser` |

## /Marti/api/cops

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/cops` | `CopViewApi#getAllCopMissions` |
| GET | `/Marti/api/cops/hierarchy` | `CopViewApi#getHierarchy` |

## /Marti/api/cot

| Method | Path | Handler |
|---|---|---|
| GET,POST | `/Marti/api/cot` | `CotApi#getCotEvents` |
| GET | `/Marti/api/cot/matchUid` | `CotApi#getCotEventsByTimeAndBbox` |
| GET | `/Marti/api/cot/sa` | `CotApi#getCotEventsByTimeAndBbox` |
| GET | `/Marti/api/cot/search/date` | `CotQueryApi#getDate` |
| GET | `/Marti/api/cot/search/{id}` | `CotQueryApi#getSearch` |
| GET | `/Marti/api/cot/xml/{uid:.+}` | `CotApi#getCotEvent` |
| GET | `/Marti/api/cot/xml/{uid:.+}/all` | `CotApi#getAllCotEvents` |

## /Marti/api/database

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/database/cotCount` | `SubmissionApi#getDatabaseCotCounts` |

## /Marti/api/datafeeds

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/datafeeds` | `DataFeedApi#getDataFeeds` |
| POST | `/Marti/api/datafeeds` | `SubmissionApi#createDataFeed` |
| GET | `/Marti/api/datafeeds/bounds/polygon` | `DataFeedApi#getDataFeedsInPolygon` |
| GET | `/Marti/api/datafeeds/bounds/{bbox}` | `DataFeedApi#getDataFeedsInBbox` |
| POST | `/Marti/api/datafeeds/predicate` | `DataFeedApi#createPredicateDataFeed` |
| PUT | `/Marti/api/datafeeds/predicate` | `DataFeedApi#updatePredicateDataFeed` |
| DELETE | `/Marti/api/datafeeds/predicate/{feedGuid:.+}` | `DataFeedApi#deletePredicateDataFeed` |
| GET | `/Marti/api/datafeeds/predicate/{feedUuid:.+}` | `DataFeedApi#getPredicateDataFeedByGuid` |
| GET | `/Marti/api/datafeeds/stats` | `DataFeedApi#getStatsForDataFeed` |
| GET | `/Marti/api/datafeeds/stats/{uuid}` | `DataFeedApi#getStatsForDataFeed` |
| DELETE | `/Marti/api/datafeeds/{name}` | `SubmissionApi#deleteDataFeed` |
| GET | `/Marti/api/datafeeds/{name}` | `SubmissionApi#getDataFeed` |
| PUT | `/Marti/api/datafeeds/{name}` | `SubmissionApi#modifyDataFeed` |
| GET | `/Marti/api/datafeeds/{uuid}/cots/{cot_type}` | `DataFeedApi#getCotsForDataFeedByCotType` |
| GET | `/Marti/api/datafeeds/{uuid}/cots_types` | `DataFeedApi#getExistingCotTypesForDataFeed` |

## /Marti/api/device

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/device/profile` | `ProfileAdminAPI#getAllProfile` |
| GET | `/Marti/api/device/profile/connection` | `ProfileAPI#getConnectionTimeProfiles` |
| GET | `/Marti/api/device/profile/directories` | `ProfileAdminAPI#getValidDirectories` |
| GET | `/Marti/api/device/profile/tool/{toolName}` | `ProfileAPI#getToolProfiles` |
| GET | `/Marti/api/device/profile/tool/{toolName}/file` | `ProfileAPI#deviceGetProfileDirectoryContent` |
| DELETE | `/Marti/api/device/profile/{id}` | `ProfileAdminAPI#deleteProfile` |
| GET | `/Marti/api/device/profile/{name}` | `ProfileAdminAPI#getProfile` |
| POST | `/Marti/api/device/profile/{name}` | `ProfileAdminAPI#createProfile` |
| PUT | `/Marti/api/device/profile/{name}` | `ProfileAdminAPI#updateProfile` |
| DELETE | `/Marti/api/device/profile/{name}/directories` | `ProfileAdminAPI#deleteDirectories` |
| GET | `/Marti/api/device/profile/{name}/directories` | `ProfileAdminAPI#getDirectories` |
| PUT | `/Marti/api/device/profile/{name}/directories/{directories}` | `ProfileAdminAPI#updateDirectories` |
| PUT | `/Marti/api/device/profile/{name}/file` | `ProfileAdminAPI#addFile` |
| DELETE | `/Marti/api/device/profile/{name}/file/{id}` | `ProfileAdminAPI#deleteFile` |
| GET | `/Marti/api/device/profile/{name}/file/{id}` | `ProfileAdminAPI#getFile` |
| GET | `/Marti/api/device/profile/{name}/files` | `ProfileAdminAPI#getFiles` |
| GET | `/Marti/api/device/profile/{name}/missionpackage` | `ProfileAPI#getProfileMp` |
| HEAD | `/Marti/api/device/profile/{name}/missionpackage` | `ProfileAPI#headProfileMp` |
| POST | `/Marti/api/device/profile/{name}/send` | `ProfileAdminAPI#sendProfile` |

## /error

| Method | Path | Handler |
|---|---|---|
| ANY | `/error` | `ErrorController#handleError` |

## /Marti/api/excheck

| Method | Path | Handler |
|---|---|---|
| POST | `/Marti/api/excheck/checklist` | `ExCheckAPI#createChecklist` |
| GET | `/Marti/api/excheck/checklist/active` | `ExCheckAPI#getChecklist` |
| DELETE | `/Marti/api/excheck/checklist/{checklistUid}` | `ExCheckAPI#deleteChecklist` |
| GET | `/Marti/api/excheck/checklist/{checklistUid}` | `ExCheckAPI#getChecklist` |
| DELETE | `/Marti/api/excheck/checklist/{checklistUid}/mission/{missionName:.+}` | `ExCheckAPI#removeMissionReferenceFromChecklist` |
| PUT | `/Marti/api/excheck/checklist/{checklistUid}/mission/{missionName:.+}` | `ExCheckAPI#addMissionReferenceToChecklist` |
| GET | `/Marti/api/excheck/checklist/{checklistUid}/status` | `ExCheckAPI#getChecklistStatus` |
| DELETE | `/Marti/api/excheck/checklist/{checklistUid}/task/{taskUid}` | `ExCheckAPI#deleteChecklistTask` |
| GET | `/Marti/api/excheck/checklist/{checklistUid}/task/{taskUid}` | `ExCheckAPI#getChecklistTask` |
| PUT | `/Marti/api/excheck/checklist/{checklistUid}/task/{taskUid}` | `ExCheckAPI#addEditChecklistTask` |
| POST | `/Marti/api/excheck/template` | `ExCheckAPI#postTemplate` |
| DELETE | `/Marti/api/excheck/template/{templateUid}` | `ExCheckAPI#deleteTemplate` |
| GET | `/Marti/api/excheck/template/{templateUid}` | `ExCheckAPI#getTemplate` |
| DELETE | `/Marti/api/excheck/template/{templateUid}/task/{taskUid}` | `ExCheckAPI#deleteTemplateTask` |
| GET | `/Marti/api/excheck/template/{templateUid}/task/{taskUid}` | `ExCheckAPI#getTemplateTask` |
| PUT | `/Marti/api/excheck/template/{templateUid}/task/{taskUid}` | `ExCheckAPI#addEditTemplateTask` |
| POST | `/Marti/api/excheck/{checklistUid}/stop` | `ExCheckAPI#stopChecklist` |
| POST | `/Marti/api/excheck/{templateUid}/start` | `ExCheckAPI#startChecklist` |

## /Marti/api/federatecagroups

| Method | Path | Handler |
|---|---|---|
| POST | `/Marti/api/federatecagroups` | `FederationApi#addFederateCAGroup` |
| DELETE | `/Marti/api/federatecagroups/{caId}` | `FederationApi#removeFederateCAGroup` |
| GET | `/Marti/api/federatecagroups/{caId}` | `FederationApi#getFederateCAGroups` |

## /Marti/api/federatecahops

| Method | Path | Handler |
|---|---|---|
| POST | `/Marti/api/federatecahops` | `FederationApi#setFederateCAHops` |

## /Marti/api/federatecatokenauth

| Method | Path | Handler |
|---|---|---|
| POST | `/Marti/api/federatecatokenauth` | `FederationApi#setFederateCATokenAuth` |

## /Marti/api/federatecertificates

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/federatecertificates` | `FederationApi#getFederateCertificates` |
| POST | `/Marti/api/federatecertificates` | `FederationApi#saveFederateCertificateCA` |
| DELETE | `/Marti/api/federatecertificates/{fingerprint}` | `FederationApi#deleteFederateCertificateCA` |

## /Marti/api/federatecontacts

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/federatecontacts/{federateId}` | `FederationApi#getFederateContacts` |

## /Marti/api/federatedetails

| Method | Path | Handler |
|---|---|---|
| PUT | `/Marti/api/federatedetails` | `FederationApi#updateFederateDetails` |
| DELETE | `/Marti/api/federatedetails/{federateId}` | `FederationApi#deleteFederate` |
| GET | `/Marti/api/federatedetails/{id}` | `FederationApi#getFederateDetails` |

## /Marti/api/federategroupconfig

| Method | Path | Handler |
|---|---|---|
| POST | `/Marti/api/federategroupconfig` | `FederationApi#saveFederateGroupConfiguration` |

## /Marti/api/federategroups

| Method | Path | Handler |
|---|---|---|
| POST | `/Marti/api/federategroups` | `FederationApi#addFederateGroup` |
| DELETE | `/Marti/api/federategroups/{federateId}` | `FederationApi#removeFederateGroup` |
| GET | `/Marti/api/federategroups/{federateId}` | `FederationApi#getFederateGroups` |

## /Marti/api/federategroupsmap

| Method | Path | Handler |
|---|---|---|
| DELETE | `/Marti/api/federategroupsmap/{federateId}` | `FederationApi#removeFederateGroupMap` |
| GET | `/Marti/api/federategroupsmap/{federateId}` | `FederationApi#getFederateGroupsMap` |
| POST | `/Marti/api/federategroupsmap/{federateId}` | `FederationApi#addFederateGroupMap` |

## /Marti/api/federatemissions

| Method | Path | Handler |
|---|---|---|
| PUT | `/Marti/api/federatemissions/{federateId}` | `FederationApi#updateFederateMissions` |

## /Marti/api/federate-outbound-groups-hop-limit

| Method | Path | Handler |
|---|---|---|
| DELETE | `/Marti/api/federate-outbound-groups-hop-limit/{federateId}` | `FederationApi#removeFederateOutboundGroupsHopLimit` |
| GET | `/Marti/api/federate-outbound-groups-hop-limit/{federateId}` | `FederationApi#getFederateOutboundGroupsHopLimits` |
| POST | `/Marti/api/federate-outbound-groups-hop-limit/{federateId}` | `FederationApi#addFederateOutboundGroupsHopLimit` |

## /Marti/api/federateremotegroups

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/federateremotegroups/{federateId}` | `FederationApi#getFederateRemoteGroups` |

## /Marti/api/federates

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/federates` | `FederationApi#getFederates` |

## /Marti/api/federationconfig

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/federationconfig` | `FederationConfigApi#getFederationConfig` |
| PUT | `/Marti/api/federationconfig` | `FederationConfigApi#modifyFederationConfig` |
| GET | `/Marti/api/federationconfig/verify` | `FederationConfigApi#verifyFederationTruststore` |

## /Marti/api/fednum

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/fednum` | `FederationApi#getNum` |

## /files

| Method | Path | Handler |
|---|---|---|
| GET | `/files/api/config` | `FileConfigurationApi#getFileConfiguration` |
| POST | `/files/api/config` | `FileConfigurationApi#setFileConfiguration` |

## /Marti/api/files

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/files/metadata` | `FileManagerApi#getFileMetadata` |
| GET | `/Marti/api/files/metadata/count` | `FileManagerApi#getFileCount` |
| DELETE | `/Marti/api/files/{hash}` | `FileManagerApi#deleteFile` |
| GET | `/Marti/api/files/{hash}` | `FileManagerApi#getFile` |
| HEAD | `/Marti/api/files/{hash}` | `FileManagerApi#getFileHead` |
| PUT | `/Marti/api/files/{hash}/metadata` | `FileManagerApi#putMetadata` |

## /Marti/api/generateAndSaveFederationJwtToken

| Method | Path | Handler |
|---|---|---|
| POST | `/Marti/api/generateAndSaveFederationJwtToken` | `FederationApi#generateAndSaveJwtToken` |

## /Marti/api/generateFederationJwtToken

| Method | Path | Handler |
|---|---|---|
| POST | `/Marti/api/generateFederationJwtToken` | `FederationApi#generateFederationJwtToken` |

## /Marti/api/groupprefix

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/groupprefix` | `LDAPApi#getGroupPrefix` |

## /Marti/api/groups

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/groups` | `LDAPApi#getLdapGroups` |
| PUT | `/Marti/api/groups/active` | `SubscriptionApi#setActiveGroups` |
| PUT | `/Marti/api/groups/activeForce` | `SubscriptionApi#setActiveGroupsForce` |
| PUT | `/Marti/api/groups/activebits` | `SubscriptionApi#setActiveGroups` |
| GET | `/Marti/api/groups/all` | `GroupsApi#getAllGroups` |
| GET | `/Marti/api/groups/groupCacheEnabled` | `GroupsApi#getGroupCacheEnabled` |
| GET | `/Marti/api/groups/members` | `LDAPApi#getLdapGroupMembers` |
| POST | `/Marti/api/groups/update` | `SubscriptionApi#bulkGroupsUpdated` |
| GET | `/Marti/api/groups/update/{username:.+}` | `SubscriptionApi#groupsUpdated` |
| GET | `/Marti/api/groups/user` | `GroupsApi#getAllGroupsForUser` |
| GET | `/Marti/api/groups/{name}/{direction:.+}` | `GroupsApi#getGroup` |

## /Marti/api/home

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/home` | `HomeApi#getHome` |

## /Marti/api/iconimage

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/iconimage` | `IconsetIconApi#getIconImage` |

## /Marti/api/iconset

| Method | Path | Handler |
|---|---|---|
| POST | `/Marti/api/iconset` | `IconsetIconApi#postIconsetZip` |
| GET | `/Marti/api/iconset/all/uid` | `IconsetIconApi#getAllIconsetUids` |

## /Marti/api/iconseturl

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/iconseturl/{uid}` | `IconsetIconApi#getAllIconUrlsForIconset` |

## /Marti/api/icon

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/icon/{uid}/{group}/{name:.+}` | `IconsetIconApi#getIcon` |

## /Marti/api/iconurl

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/iconurl` | `IconsetIconApi#getIconUrl` |

## /Marti/api/injectors

| Method | Path | Handler |
|---|---|---|
| DELETE | `/Marti/api/injectors/cot/uid` | `InjectionApi#deleteInjector` |
| GET | `/Marti/api/injectors/cot/uid` | `InjectionApi#getAllCotInjectors` |
| POST | `/Marti/api/injectors/cot/uid` | `InjectionApi#putCotInjector` |
| GET | `/Marti/api/injectors/cot/uid/{uid}` | `InjectionApi#getOneCotInjector` |

## /Marti/api/inputs

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/inputs` | `SubmissionApi#getInputMetrics` |
| POST | `/Marti/api/inputs` | `SubmissionApi#createInput` |
| GET | `/Marti/api/inputs/config` | `SubmissionApi#getConfigInfo` |
| PUT | `/Marti/api/inputs/config` | `SubmissionApi#modifyConfigInfo` |
| PUT | `/Marti/api/inputs/storeForwardChat/disable` | `SubmissionApi#disableStoreForwardChat` |
| PUT | `/Marti/api/inputs/storeForwardChat/enable` | `SubmissionApi#enableStoreForwardChat` |
| GET | `/Marti/api/inputs/storeForwardChat/enabled` | `SubmissionApi#isStoreForwardChatEnabled` |
| PUT | `/Marti/api/inputs/{id}` | `SubmissionApi#modifyInput` |
| DELETE | `/Marti/api/inputs/{name}` | `SubmissionApi#deleteInput` |
| GET | `/Marti/api/inputs/{name}` | `SubmissionApi#getInputMetric` |

## /Marti/api/ldap-user-management

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/ldap-user-management/attributeSupport` | `LdapUserAccountManagementApi#getAttributeSupport` |
| GET | `/Marti/api/ldap-user-management/groups` | `LdapUserAccountManagementApi#getAllGroups` |
| DELETE | `/Marti/api/ldap-user-management/groups/{groupName}` | `LdapUserAccountManagementApi#deleteGroup` |
| GET | `/Marti/api/ldap-user-management/groups/{groupName}/users` | `LdapUserAccountManagementApi#getUsersInGroup` |
| POST | `/Marti/api/ldap-user-management/groups/{groupName}/users/add` | `LdapUserAccountManagementApi#addUsersToGroup` |
| POST | `/Marti/api/ldap-user-management/groups/{groupName}/users/remove` | `LdapUserAccountManagementApi#removeUsersFromGroup` |
| GET | `/Marti/api/ldap-user-management/isBulkImportEnabled` | `LdapUserAccountManagementApi#isBulkImportEnabled` |
| GET | `/Marti/api/ldap-user-management/isLdapTakComplient` | `LdapUserAccountManagementApi#isLdapTakComplient` |
| GET | `/Marti/api/ldap-user-management/organizations` | `LdapUserAccountManagementApi#getAllOrganizations` |
| POST | `/Marti/api/ldap-user-management/organizations` | `LdapUserAccountManagementApi#createOrganization` |
| DELETE | `/Marti/api/ldap-user-management/organizations/{name}` | `LdapUserAccountManagementApi#deleteOrganization` |
| PUT | `/Marti/api/ldap-user-management/organizations/{name}` | `LdapUserAccountManagementApi#updateOrganization` |
| GET | `/Marti/api/ldap-user-management/users` | `LdapUserAccountManagementApi#getAllUsers` |
| POST | `/Marti/api/ldap-user-management/users` | `LdapUserAccountManagementApi#createUser` |
| POST | `/Marti/api/ldap-user-management/users/bulkImport` | `LdapUserAccountManagementApi#bulkImport` |
| GET | `/Marti/api/ldap-user-management/users/deleted` | `LdapUserAccountManagementApi#getDeletedUsers` |
| POST | `/Marti/api/ldap-user-management/users/validateBulkImport` | `LdapUserAccountManagementApi#validateBulkImport` |
| DELETE | `/Marti/api/ldap-user-management/users/{uid}` | `LdapUserAccountManagementApi#deleteUser` |
| GET | `/Marti/api/ldap-user-management/users/{uid}` | `LdapUserAccountManagementApi#getUser` |
| PUT | `/Marti/api/ldap-user-management/users/{uid}` | `LdapUserAccountManagementApi#updateUser` |
| POST | `/Marti/api/ldap-user-management/users/{uid}/groups/add` | `LdapUserAccountManagementApi#addUserToGroups` |
| POST | `/Marti/api/ldap-user-management/users/{uid}/groups/remove` | `LdapUserAccountManagementApi#removeUserFromGroups` |
| POST | `/Marti/api/ldap-user-management/users/{uid}/groups/sync` | `LdapUserAccountManagementApi#syncUserGroups` |
| POST | `/Marti/api/ldap-user-management/users/{uid}/lock` | `LdapUserAccountManagementApi#lockUserAccount` |
| POST | `/Marti/api/ldap-user-management/users/{uid}/restore` | `LdapUserAccountManagementApi#restoreUser` |

## /locate

| Method | Path | Handler |
|---|---|---|
| POST | `/locate/api` | `LocateApi#locate` |

## /login

| Method | Path | Handler |
|---|---|---|
| ANY | `/login` | `LoginAccessController#getLoginPage` |
| GET | `/login/.well-known/openid-configuration` | `OAuthApi#getOpenIdConfiguration` |
| GET | `/login/auth` | `OAuthApi#handleAuthRequest` |
| GET | `/login/authserver` | `OAuthApi#getAuthServerName` |
| GET | `/login/redirect` | `OAuthApi#handleRedirect` |
| GET | `/login/refresh` | `OAuthApi#handleRefresh` |

## /logout

| Method | Path | Handler |
|---|---|---|
| GET,POST | `/logout` | `OAuthApi#logout` |

## /Marti/api/maplayers

| Method | Path | Handler |
|---|---|---|
| POST | `/Marti/api/maplayers` | `MapLayersApi#createMapLayer` |
| PUT | `/Marti/api/maplayers` | `MapLayersApi#updateMapLayer` |
| GET | `/Marti/api/maplayers/all` | `MapLayersApi#getAllMapLayers` |
| DELETE | `/Marti/api/maplayers/{uid}` | `MapLayersApi#deleteMapLayer` |
| GET | `/Marti/api/maplayers/{uid}` | `MapLayersApi#getMapLayerForUid` |

## /Marti/api/repeater

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/repeater/list` | `RepeaterApi#getList` |
| GET | `/Marti/api/repeater/period` | `RepeaterApi#getPeriod` |
| POST | `/Marti/api/repeater/period` | `RepeaterApi#setPeriod` |
| GET | `/Marti/api/repeater/remove/{uid:.+}` | `RepeaterApi#remove` |

## /Marti/api/missioncount

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/missioncount` | `MissionApi#countAllMissions` |

## /Marti/api/missions

| Method | Path | Handler |
|---|---|---|
| DELETE | `/Marti/api/missions` | `MissionApi#deleteMissionByGuid` |
| GET | `/Marti/api/missions` | `MissionApi#getAllMissions` |
| GET | `/Marti/api/missions/all/invitations` | `MissionApi#getAllMissionInvitations` |
| GET | `/Marti/api/missions/all/logs` | `MissionApi#getAllLogEntries` |
| GET | `/Marti/api/missions/all/subscriptions` | `MissionApi#getAllMissionSubscriptions` |
| GET | `/Marti/api/missions/all/subscriptions/guid` | `MissionApi#getAllMissionSubscriptionsWithGuid` |
| DELETE | `/Marti/api/missions/guid/{childGuid:.+}/parent` | `MissionApi#clearParentByGuid` |
| PUT | `/Marti/api/missions/guid/{childGuid:.+}/parent/guid/{parentGuid:.+}` | `MissionApi#setParentByGuid` |
| GET | `/Marti/api/missions/guid/{guid:.+}` | `MissionApi#getMissionByGuid` |
| GET | `/Marti/api/missions/guid/{guid:.+}/children` | `MissionApi#getChildrenByGuid` |
| DELETE | `/Marti/api/missions/guid/{guid:.+}/contents` | `MissionApi#removeMissionContentByGuid` |
| PUT | `/Marti/api/missions/guid/{guid:.+}/contents` | `MissionApi#addMissionContentByGuid` |
| DELETE | `/Marti/api/missions/guid/{guid:.+}/password` | `MissionApi#removePasswordByGuid` |
| PUT | `/Marti/api/missions/guid/{guid:.+}/password` | `MissionApi#setPasswordByGuid` |
| POST | `/Marti/api/missions/guid/{guid:.+}/send` | `MissionApi#sendMissionArchiveByGuid` |
| PUT | `/Marti/api/missions/guid/{guid}/expiration` | `MissionApi#setExpirationByGuid` |
| POST | `/Marti/api/missions/guid/{guid}/externaldata` | `MissionApi#setExternalMissionDataByGuid` |
| DELETE | `/Marti/api/missions/guid/{guid}/externaldata/{id}` | `MissionApi#deleteExternalMissionDataByGuid` |
| POST | `/Marti/api/missions/guid/{guid}/externaldata/{id}/change` | `MissionApi#notifyExternalDataChangedByGuid` |
| DELETE | `/Marti/api/missions/guid/{guid}/properties` | `MissionApi#deleteAllMissionProperties` |
| GET | `/Marti/api/missions/guid/{guid}/properties` | `MissionApi#getMissionProperties` |
| PUT | `/Marti/api/missions/guid/{guid}/properties` | `MissionApi#setMissionProperty` |
| DELETE | `/Marti/api/missions/guid/{guid}/properties/{key}` | `MissionApi#deleteMissionProperty` |
| GET | `/Marti/api/missions/guid/{guid}/properties/{key}` | `MissionApi#getMissionProperty` |
| GET | `/Marti/api/missions/guid/{missionGuid:.+}/changes` | `MissionApi#getMissionChangesByGuid` |
| GET | `/Marti/api/missions/guid/{missionGuid:.+}/contacts` | `MissionApi#getMissionContactsByGuid` |
| GET | `/Marti/api/missions/guid/{missionGuid:.+}/cot` | `MissionApi#getLatestMissionCotEventsByGuid` |
| POST | `/Marti/api/missions/guid/{missionGuid:.+}/feed` | `MissionApi#addFeedByGuid` |
| GET | `/Marti/api/missions/guid/{missionGuid:.+}/invitations` | `MissionApi#getMissionInvitationsByGuid` |
| POST | `/Marti/api/missions/guid/{missionGuid:.+}/invite` | `MissionApi#sendMissionInvitesByGuid` |
| DELETE | `/Marti/api/missions/guid/{missionGuid:.+}/invite/{type:.+}/{invitee:.+}` | `MissionApi#uninviteFromMissionByGuid` |
| PUT | `/Marti/api/missions/guid/{missionGuid:.+}/invite/{type:.+}/{invitee:.+}` | `MissionApi#inviteToMissionByGuid` |
| GET | `/Marti/api/missions/guid/{missionGuid:.+}/kml` | `MissionApi#getKmlByGuid` |
| DELETE | `/Marti/api/missions/guid/{missionGuid:.+}/layers` | `MissionApi#deleteMissionLayerByGuid` |
| GET | `/Marti/api/missions/guid/{missionGuid:.+}/layers` | `MissionApi#getMissionLayersByGuid` |
| PUT | `/Marti/api/missions/guid/{missionGuid:.+}/layers` | `MissionApi#createMissionLayerByGuid` |
| PUT | `/Marti/api/missions/guid/{missionGuid:.+}/layers/parent` | `MissionApi#setLayerParentByGuid` |
| GET | `/Marti/api/missions/guid/{missionGuid:.+}/layers/{layerUid:.+}` | `MissionApi#getMissionLayerByGuid` |
| PUT | `/Marti/api/missions/guid/{missionGuid:.+}/layers/{layerUid:.+}/name` | `MissionApi#setLayerNameByGuid` |
| PUT | `/Marti/api/missions/guid/{missionGuid:.+}/layers/{layerUid:.+}/position` | `MissionApi#setLayerPositionByGuid` |
| POST | `/Marti/api/missions/guid/{missionGuid:.+}/maplayers` | `MissionApi#createMapLayerByGuid` |
| PUT | `/Marti/api/missions/guid/{missionGuid:.+}/maplayers` | `MissionApi#updateMapLayerByGuid` |
| GET | `/Marti/api/missions/guid/{missionGuid:.+}/role` | `MissionApi#getMissionRoleFromTokenByGuid` |
| PUT | `/Marti/api/missions/guid/{missionGuid:.+}/role` | `MissionApi#setMissionRoleByGuid` |
| DELETE | `/Marti/api/missions/guid/{missionGuid:.+}/subscription` | `MissionApi#deleteMissionSubscriptionByGuid` |
| GET | `/Marti/api/missions/guid/{missionGuid:.+}/subscription` | `MissionApi#getSubscriptionForUserByGuid` |
| POST | `/Marti/api/missions/guid/{missionGuid:.+}/subscription` | `MissionApi#setSubscriptionRoleByGuid` |
| PUT | `/Marti/api/missions/guid/{missionGuid:.+}/subscription` | `MissionApi#createMissionSubscriptionByGuid` |
| GET | `/Marti/api/missions/guid/{missionGuid:.+}/subscriptions` | `MissionApi#getMissionSubscriptionsByGuid` |
| GET | `/Marti/api/missions/guid/{missionGuid:.+}/subscriptions/roles` | `MissionApi#getMissionSubscriptionRolesByGuid` |
| PUT | `/Marti/api/missions/guid/{missionName:.+}/layers/{layerUid:.+}/position` | `MissionApi#setLayerPosition` |
| GET | `/Marti/api/missions/invitations` | `MissionApi#getAllMissionInvitationsWithPasswords` |
| POST | `/Marti/api/missions/logs/entries` | `MissionApi#postLogEntry` |
| PUT | `/Marti/api/missions/logs/entries` | `MissionApi#updateLogEntry` |
| DELETE | `/Marti/api/missions/logs/entries/{id}` | `MissionApi#deleteLogEntry` |
| GET | `/Marti/api/missions/logs/entries/{id}` | `MissionApi#getOneLogEntry` |
| DELETE | `/Marti/api/missions/{childName:.+}/parent` | `MissionApi#clearParent` |
| PUT | `/Marti/api/missions/{childName:.+}/parent/{parentName:.+}` | `MissionApi#setParent` |
| DELETE | `/Marti/api/missions/{missionGuid:.+}/maplayers/{uid}` | `MissionApi#deleteMapLayerByGuid` |
| PUT | `/Marti/api/missions/{missionName:.+}/copy` | `MissionApi#copyMission` |
| POST | `/Marti/api/missions/{missionName:.+}/feed` | `MissionApi#addFeed` |
| DELETE | `/Marti/api/missions/{missionName:.+}/feed/{uid:.+}` | `MissionApi#removeFeed` |
| GET | `/Marti/api/missions/{missionName:.+}/invitations` | `MissionApi#getMissionInvitations` |
| DELETE | `/Marti/api/missions/{missionName:.+}/layers` | `MissionApi#deleteMissionLayer` |
| GET | `/Marti/api/missions/{missionName:.+}/layers` | `MissionApi#getMissionLayers` |
| PUT | `/Marti/api/missions/{missionName:.+}/layers` | `MissionApi#createMissionLayer` |
| PUT | `/Marti/api/missions/{missionName:.+}/layers/parent` | `MissionApi#setLayerParent` |
| GET | `/Marti/api/missions/{missionName:.+}/layers/{layerUid:.+}` | `MissionApi#getMissionLayer` |
| PUT | `/Marti/api/missions/{missionName:.+}/layers/{layerUid:.+}/name` | `MissionApi#setLayerName` |
| GET | `/Marti/api/missions/{missionName:.+}/log` | `MissionApi#getLogEntry` |
| POST | `/Marti/api/missions/{missionName:.+}/maplayers` | `MissionApi#createMapLayer` |
| PUT | `/Marti/api/missions/{missionName:.+}/maplayers` | `MissionApi#updateMapLayer` |
| DELETE | `/Marti/api/missions/{missionName:.+}/maplayers/{uid}` | `MissionApi#deleteMapLayer` |
| GET | `/Marti/api/missions/{missionName:.+}/role` | `MissionApi#getMissionRoleFromToken` |
| PUT | `/Marti/api/missions/{missionName:.+}/role` | `MissionApi#setMissionRole` |
| DELETE | `/Marti/api/missions/{missionName:.+}/subscription` | `MissionApi#deleteMissionSubscription` |
| GET | `/Marti/api/missions/{missionName:.+}/subscription` | `MissionApi#getSubscriptionForUser` |
| POST | `/Marti/api/missions/{missionName:.+}/subscription` | `MissionApi#setSubscriptionRole` |
| PUT | `/Marti/api/missions/{missionName:.+}/subscription` | `MissionApi#createMissionSubscription` |
| GET | `/Marti/api/missions/{missionName:.+}/subscriptions` | `MissionApi#getMissionSubscriptions` |
| GET | `/Marti/api/missions/{missionName:.+}/subscriptions/roles` | `MissionApi#getMissionSubscriptionRoles` |
| GET | `/Marti/api/missions/{missionName:.+}/token` | `MissionApi#getReadOnlyAccessToken` |
| DELETE | `/Marti/api/missions/{name:.+}` | `MissionApi#deleteMission` |
| GET | `/Marti/api/missions/{name:.+}` | `MissionApi#getMission` |
| POST | `/Marti/api/missions/{name:.+}` | `MissionApi#createMissionAllowDupe` |
| PUT | `/Marti/api/missions/{name:.+}` | `MissionApi#createMission` |
| GET | `/Marti/api/missions/{name:.+}/archive` | `MissionApi#getMissionArchive` |
| GET | `/Marti/api/missions/{name:.+}/changes` | `MissionApi#getMissionChanges` |
| GET | `/Marti/api/missions/{name:.+}/children` | `MissionApi#getChildren` |
| GET | `/Marti/api/missions/{name:.+}/contacts` | `MissionApi#getMissionContacts` |
| DELETE | `/Marti/api/missions/{name:.+}/content/{hash:.+}/keywords` | `MissionApi#clearContentKeywords` |
| PUT | `/Marti/api/missions/{name:.+}/content/{hash:.+}/keywords` | `MissionApi#addContentKeyword` |
| DELETE | `/Marti/api/missions/{name:.+}/contents` | `MissionApi#removeMissionContent` |
| PUT | `/Marti/api/missions/{name:.+}/contents` | `MissionApi#addMissionContent` |
| PUT | `/Marti/api/missions/{name:.+}/contents/missionpackage` | `MissionApi#addMissionPackage` |
| GET | `/Marti/api/missions/{name:.+}/cot` | `MissionApi#getLatestMissionCotEvents` |
| POST | `/Marti/api/missions/{name:.+}/invite` | `MissionApi#sendMissionInvites` |
| DELETE | `/Marti/api/missions/{name:.+}/invite/{type:.+}/{invitee:.+}` | `MissionApi#uninviteFromMission` |
| PUT | `/Marti/api/missions/{name:.+}/invite/{type:.+}/{invitee:.+}` | `MissionApi#inviteToMission` |
| DELETE | `/Marti/api/missions/{name:.+}/keywords` | `MissionApi#clearKeywords` |
| PUT | `/Marti/api/missions/{name:.+}/keywords` | `MissionApi#setKeywords` |
| DELETE | `/Marti/api/missions/{name:.+}/keywords/{keyword}` | `MissionApi#removeKeyword` |
| GET | `/Marti/api/missions/{name:.+}/kml` | `MissionApi#getKml` |
| GET | `/Marti/api/missions/{name:.+}/parent` | `MissionApi#getParent` |
| DELETE | `/Marti/api/missions/{name:.+}/password` | `MissionApi#removePassword` |
| PUT | `/Marti/api/missions/{name:.+}/password` | `MissionApi#setPassword` |
| POST | `/Marti/api/missions/{name:.+}/send` | `MissionApi#sendMissionArchive` |
| DELETE | `/Marti/api/missions/{name:.+}/uid/{uid:.+}/keywords` | `MissionApi#clearUidKeywords` |
| PUT | `/Marti/api/missions/{name:.+}/uid/{uid:.+}/keywords` | `MissionApi#addUidKeyword` |
| PUT | `/Marti/api/missions/{name}/expiration` | `MissionApi#setExpiration` |
| POST | `/Marti/api/missions/{name}/externaldata` | `MissionApi#setExternalMissionData` |
| DELETE | `/Marti/api/missions/{name}/externaldata/{id}` | `MissionApi#deleteExternalMissionData` |
| POST | `/Marti/api/missions/{name}/externaldata/{id}/change` | `MissionApi#notifyExternalDataChanged` |

## /Marti/api/node

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/node/id` | `VersionApi#getNodeId` |

## /Marti/api/outgoingconnections

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/outgoingconnections` | `FederationApi#getOutgoingConnections` |
| POST | `/Marti/api/outgoingconnections` | `FederationApi#createOutgoingConnection` |
| PUT | `/Marti/api/outgoingconnections` | `FederationApi#updateOutgoingConnection` |
| DELETE | `/Marti/api/outgoingconnections/{name}` | `FederationApi#deleteOutgoingConnection` |
| GET | `/Marti/api/outgoingconnections/{name}` | `FederationApi#getOutgoingConnection` |

## /Marti/api/outgoingconnectionstatus

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/outgoingconnectionstatus/{name}` | `FederationApi#getConnectionStatus` |
| POST | `/Marti/api/outgoingconnectionstatus/{name}` | `FederationApi#changeConnectionStatus` |

## /Marti/api/pagedmissions

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/pagedmissions` | `MissionApi#getPagedMissions` |

## /Marti/api/plugins

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/plugins/info/all` | `PluginManagerApi#getAllPluginInfo` |
| POST | `/Marti/api/plugins/info/all/started` | `PluginManagerApi#changeAllPluginStartedStatus` |
| POST | `/Marti/api/plugins/info/archive` | `PluginManagerApi#changePluginArchiveSetting` |
| POST | `/Marti/api/plugins/info/enabled` | `PluginManagerApi#changePluginEnabledSetting` |
| POST | `/Marti/api/plugins/info/started` | `PluginManagerApi#changePluginStartedStatus` |
| POST | `/Marti/api/plugins/streamupload` | `PluginStreamingUploadApi#upload` |
| DELETE | `/Marti/api/plugins/{name:.+}/submit` | `PluginDataRestApi#deleteFromPlugin` |
| GET | `/Marti/api/plugins/{name:.+}/submit` | `PluginDataRestApi#requestFromPlugin` |
| POST | `/Marti/api/plugins/{name:.+}/submit` | `PluginDataRestApi#updateInPlugin` |
| PUT | `/Marti/api/plugins/{name:.+}/submit` | `PluginDataRestApi#submitToPluginUTF8` |
| PUT | `/Marti/api/plugins/{name:.+}/submit/result` | `PluginDataRestApi#submitToPluginUTF8WithResult` |

## /Marti/api/properties

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/properties/uids` | `PropertiesApi#getAllPropertyKeys` |
| PUT | `/Marti/api/properties/{uid}` | `PropertiesApi#storeProperty` |
| DELETE | `/Marti/api/properties/{uid}/all` | `PropertiesApi#clearAllProperty` |
| GET | `/Marti/api/properties/{uid}/all` | `PropertiesApi#getAllPropertyForUid` |
| DELETE | `/Marti/api/properties/{uid}/{key}` | `PropertiesApi#clearProperty` |
| GET | `/Marti/api/properties/{uid}/{key}` | `PropertiesApi#getPropertyForUid` |

## /Marti/api/qos

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/qos/conf` | `QoSApi#getQosConf` |
| PUT | `/Marti/api/qos/delivery/enable` | `QoSApi#enableDelivery` |
| PUT | `/Marti/api/qos/delivery/set` | `QoSApi#setDelivery` |
| PUT | `/Marti/api/qos/dos/enable` | `QoSApi#enableDOS` |
| GET | `/Marti/api/qos/ratelimit/delivery/active` | `QoSApi#getActiveDeliveryRateLimit` |
| GET | `/Marti/api/qos/ratelimit/dos/active` | `QoSApi#getActiveDOSRateLimit` |
| GET | `/Marti/api/qos/ratelimit/read/active` | `QoSApi#getActiveReadRateLimit` |
| PUT | `/Marti/api/qos/read/enable` | `QoSApi#enableRead` |
| PUT | `/Marti/api/qos/read/set` | `QoSApi#setRead` |

## /register

| Method | Path | Handler |
|---|---|---|
| POST | `/register/admin/invite` | `RegistrationApi#invite` |
| GET | `/register/admin/users` | `RegistrationApi#getAllUsers` |
| GET | `/register/token/{token:.+}` | `RegistrationApi#confirm` |
| POST | `/register/user` | `RegistrationApi#signUp` |

## /Marti/api/resources

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/resources/{hash}` | `MissionApi#getResource` |

## /Marti/api/retention

| Method | Path | Handler |
|---|---|---|
| PUT | `/Marti/api/retention/mission/{name}/expiry/{time}` | `RetentionApi#scheduleMissionExpiration` |
| GET | `/Marti/api/retention/missionarchive` | `RetentionApi#getMissionArchive` |
| GET | `/Marti/api/retention/missionarchiveconfig` | `RetentionApi#getMissionArchiveConfig` |
| PUT | `/Marti/api/retention/missionarchiveconfig` | `RetentionApi#updateMissionArchiveConfig` |
| GET | `/Marti/api/retention/policy` | `RetentionApi#getRetentionPolicy` |
| PUT | `/Marti/api/retention/policy` | `RetentionApi#updateRetentionPolicy` |
| PUT | `/Marti/api/retention/resource/{name}/expiry/{time}` | `RetentionApi#scheduleResourceExpiration` |
| POST | `/Marti/api/retention/restoremission` | `RetentionApi#restoreMissionFromArchive` |
| GET | `/Marti/api/retention/service/schedule` | `RetentionApi#getRetentionServiceSchedule` |
| PUT | `/Marti/api/retention/service/schedule` | `RetentionApi#setRetentionServiceSchedule` |

## /Marti/api/security

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/security/config` | `SecurityAuthenticationApi#getSecConfig` |
| PUT | `/Marti/api/security/config` | `SecurityAuthenticationApi#modifySecConfig` |
| GET | `/Marti/api/security/isSecure` | `SecurityAuthenticationApi#isSecure` |
| GET | `/Marti/api/security/verifyConfig` | `SecurityAuthenticationApi#verifyConfig` |

## /Marti/api/signal

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/signal/identities` | `SignalAPI#getIdentities` |
| DELETE | `/Marti/api/signal/identity` | `SignalAPI#deleteIdentity` |
| GET | `/Marti/api/signal/identity` | `SignalAPI#getNextAvailablePreKeyBundle` |
| POST | `/Marti/api/signal/identity` | `SignalAPI#postPreKeyBundle` |
| PUT | `/Marti/api/signal/identity/groups` | `SignalAPI#updateIdentityGroups` |
| GET | `/Marti/api/signal/identity/metadata` | `SignalAPI#getIdentityMetadata` |
| GET | `/Marti/api/signal/identity/preKeyCount` | `SignalAPI#getPreKeyCount` |

## /Marti/api/subscriptions

| Method | Path | Handler |
|---|---|---|
| POST | `/Marti/api/subscriptions/add` | `SubscriptionApi#addSubscription` |
| GET | `/Marti/api/subscriptions/all` | `SubscriptionApi#getAllSubscriptions` |
| DELETE | `/Marti/api/subscriptions/delete/{uid}` | `SubscriptionApi#deleteSubscription` |
| POST | `/Marti/api/subscriptions/incognito/{uid}` | `SubscriptionApi#toggleIncognito` |
| DELETE | `/Marti/api/subscriptions/{clientUid}/filter` | `SubscriptionApi#deleteFilter` |
| PUT | `/Marti/api/subscriptions/{clientUid}/filter` | `SubscriptionApi#setFilter` |

## /Marti/api/subscription

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/subscription/{uid}` | `SubscriptionApi#getSubscription` |

## /Marti/api/sync

| Method | Path | Handler |
|---|---|---|
| PUT | `/Marti/api/sync/metadata/{hash}/expiration` | `MetadataApi#setExpiration` |
| PUT | `/Marti/api/sync/metadata/{hash}/keywords` | `MetadataApi#setMetadataKeywords` |
| PUT | `/Marti/api/sync/metadata/{hash}/{metadata}` | `MetadataApi#setMetadata` |
| GET | `/Marti/api/sync/search` | `MissionApi#searchSync` |
| GET | `/Marti/api/sync/sequence/{key}` | `SequenceApi#getNextInSequence` |

## /Marti/api/tls

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/tls/config` | `CertManagerApi#getConfig` |
| GET | `/Marti/api/tls/makeClientKeyStore` | `CertManagerApi#makeKeyStore` |
| GET | `/Marti/api/tls/makeClientKeyStore/v2` | `CertManagerApi#makeKeyStoreV2` |
| GET | `/Marti/api/tls/profile/enrollment` | `ProfileAPI#getEnrollmentTimeProfiles` |
| GET | `/Marti/api/tls/profile/tool/{toolName}/file` | `ProfileAPI#tlsGetProfileDirectoryContent` |
| POST | `/Marti/api/tls/signClient` | `CertManagerApi#signClientCert` |
| POST | `/Marti/api/tls/signClient/v2` | `CertManagerApi#signClientCertV2` |

## /Marti/api/token

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/token` | `TokenApi#getAll` |
| DELETE | `/Marti/api/token/revoke/{tokens}` | `TokenApi#revokeTokens` |
| DELETE | `/Marti/api/token/{token}` | `TokenApi#revokeToken` |

## /token

| Method | Path | Handler |
|---|---|---|
| GET | `/token/access` | `OAuthApi#getAccessToken` |
| GET | `/token/callsign` | `OAuthApi#getAccessTokenCallsign` |

## /Marti/api/uidsearch

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/uidsearch` | `UIDSearchApi#getUIDResults` |

## /Marti/api/user-management

| Method | Path | Handler |
|---|---|---|
| PUT | `/Marti/api/user-management/api/change-user-password` | `FileUserAccountManagementApi#changeUserPassword` |
| DELETE | `/Marti/api/user-management/api/delete-user/{username}` | `FileUserAccountManagementApi#deleteUser` |
| GET | `/Marti/api/user-management/api/get-groups-for-user/{username}` | `FileUserAccountManagementApi#getGroupsForUsers` |
| GET | `/Marti/api/user-management/api/list-groupnames` | `FileUserAccountManagementApi#getAllGroupNames` |
| GET | `/Marti/api/user-management/api/list-users` | `FileUserAccountManagementApi#getAllUsers` |
| POST | `/Marti/api/user-management/api/new-user` | `FileUserAccountManagementApi#createOrUpdateFileUser` |
| POST | `/Marti/api/user-management/api/new-users` | `FileUserAccountManagementApi#createFileUsersInBulk` |
| PUT | `/Marti/api/user-management/api/update-group-users` | `FileUserAccountManagementApi#updateUsersForGroup` |
| PUT | `/Marti/api/user-management/api/update-groups` | `FileUserAccountManagementApi#updateGroupsForUser` |
| GET | `/Marti/api/user-management/api/users-in-group/{group}` | `FileUserAccountManagementApi#getUsersInGroup` |

## /Marti/api/users

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/users/all` | `GroupsApi#getAllUsers` |
| GET | `/Marti/api/users/{connectionId:.+}` | `GroupsApi#getUser` |

## /Marti/api/util

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/util/isAdmin` | `HomeApi#isAdmin` |
| GET | `/Marti/api/util/isLdapAdmin` | `HomeApi#isLdapAdmin` |
| GET | `/Marti/api/util/user/roles` | `HomeApi#getUserRoles` |

## /vbm

| Method | Path | Handler |
|---|---|---|
| GET | `/vbm/api/classification` | `VBMConfigurationApi#getVBMNetworkClassification` |
| GET | `/vbm/api/config` | `VBMConfigurationApi#getVBMConfiguration` |
| POST | `/vbm/api/config` | `VBMConfigurationApi#setVBMConfiguration` |

## /Marti/api/ver

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/ver` | `HomeApi#getVer` |

## /Marti/api/version

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/version` | `VersionApi#getVersion` |
| GET | `/Marti/api/version/config` | `VersionApi#getVersionConfig` |
| GET | `/Marti/api/version/info` | `VersionApi#getVersionInfo` |

## /Marti/api/video

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/video` | `VideoConnectionManagerV2#getVideoCollections` |
| POST | `/Marti/api/video` | `VideoConnectionManagerV2#createVideoConnection` |
| DELETE | `/Marti/api/video/{uid}` | `VideoConnectionManagerV2#deleteVideoConnection` |
| GET | `/Marti/api/video/{uid}` | `VideoConnectionManagerV2#getVideoConnection` |
| PUT | `/Marti/api/video/{uid}` | `VideoConnectionManagerV2#updateVideoConnection` |

## /Marti/api/xmpp

| Method | Path | Handler |
|---|---|---|
| GET | `/Marti/api/xmpp/transfer/{uid}/{filename}` | `XmppAPI#getFile` |
| PUT | `/Marti/api/xmpp/transfer/{uid}/{filename}` | `XmppAPI#putFile` |

## /Marti/sync

| Method | Path | Handler |
|---|---|---|
| ANY | `/Marti/sync/content` | `ContentServlet` |
| ANY | `/Marti/sync/delete` | `DeleteServlet` |
| ANY | `/Marti/sync/missioncreate` | `MissionPackageCreatorServlet` |
| ANY | `/Marti/sync/missionquery` | `MissionPackageQueryServlet` |
| GET,POST | `/Marti/sync/missionupload` | `MissionPackageUploadServlet (PUT rejected)` |
| ANY | `/Marti/sync/search` | `SearchServlet` |
| ANY | `/Marti/sync/upload` | `UploadServlet` |
