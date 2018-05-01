## 5. Authentication and Authorization <a id="5-auth-auth"></a>
<!--- Template Instructions:  Provide details that relate to any GTD related authentication or authorization details that integrate with your component.  Please add any assumptions that do not conform to the standard Identity and Access Management policies within this section.  Any permissions that are mapped to GTD groups should be called out here as well. --->

### 5.1 Authentication <a id="5-1-auth"></a>
<!--- Template Instructions:  This section is specific to the component.  Do not put yes if the component is relying on the Operating to perform its authentication --->
<!--- Example [x] correct format, incorrect format [ x] or [x ] --->
* [ ] GTD Authentication
* [ ] ENT Authentication
* [ ] Component Authentication
* [ ] Third Party LDAP Source
* [ ] Other___________ (Specify)

### 5.2 Authorization <a id="5-2-auth"></a>
<!--- Template Instructions:  This section is specific to the component.  Do not put yes if the component is relying on the Operating to perform its authorization --->
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] Authorization
* [ ] Authorization
* [ ] Component Authorization
* [ ] Third Party Authorization
* [ ] Other___________ (Specify)

### 5.3 Local Accounts <a id="5-3-local"></a>
<!--- Template Instructions:  Local accounts are non-GTD accounts which are used either on ther server or within the component itself to perform a function that the component needs.  They are NOT service accounts. --->

<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] Yes, local accounts are used
* [ ] No, local accounts are not used

#### 5.3.1 List of local Accounts
<!--- Template Instructions: ONLY! answer this section if you answered yes to section 5.3 --->
<!--- An example has been provided below please change the example below, with in the Resides column please enter either Operating System or Component.  If there are no local accounts please change it to NA | NA | NA | NA --->  

| Account Name      | Resides | Permission level| Description  |
|:---------------------- |:-----------------|:-----------------|:-----------------------------------------------------|
turbotax | Operating System | root access to var directory |  Allows turbo tax to save files locally to root

#### 5.3.3 Local Account Rotation
<!--- Template Instructions:  ONLY! answer this section if you answered yes to section 5.3  --->

Is/Are password(s) rotated every 90 days:
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] Yes, they are rotated
* [ ] No, they are not rotated

**if no explain:**
<!--- Template Instructions: Provide narrative explaining why accounts can not be rotated --->

#### 5.3.4 Local Account - Personnel Access
The following have access to local accounts:
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] (1) Entire team
* [ ] (2) 3 or less people
* [ ] (3) 4 or more people on my team
* [ ] (4) No one, managed through secure third party app

**Provide a narritve explaining how team members exchange account information based on the option selected above. :**
<!--- Template Instructions: Explaination should answer the following questions:  
1.  Provide detailed process explaining how members share secrets and account information 
2.  Explain process how secrets and password information are updated when member leaves organization 
3.  Explain how activities are audited and tracked, this should include alerting and traceability of changes --->

### 5.4 Service Accounts <a id="5-4-service"></a>
<!--- Template Instructions: Service Accounts are managed accounts through a centralized LDAP provider.  If the account is not managed by an LDAP provider it is NOT a service Account --->
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] Yes, Service Accounts are used
* [ ] No, Service accounts are not used


#### 5.4.1 List of Service Accounts
<!--- Template Instructions: ONLY! answer this section if you answered yes to section 5.4 --->
<!--- An example has been provided below please change the example below, with in the Resides column please enter either Operating System or Component.  If there are no local accounts please change it to NA | NA | NA | NA --->  

| Account Name      | Domain| Permission level| Description  |
|:---------------------- |:-----------------|:-----------------|:-----------------------------------------------------|
turbotax | GTD | root access to var directory |  Allows turbo tax to save files locally to root

#### 5.4.3 Service Account Rotation
<!--- Template Instructions: ONLY! answer this section if you answered yes to section 5.4  --->

Is/Are password(s) rotated every 90 days:
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] Yes, they are rotated
* [ ] No, they are not rotated

**if no explain:**
<!--- Template Instructions:  Provide narrative explaining why accounts can not be rotated --->

#### 5.4.4 Service Account - Personnel Access
The following have access to local accounts:
<!--- Example [x] correct format, incorrect format [ x] or [x ]  -->
* [ ] (1) Entire team
* [ ] (2) 3 or less people
* [ ] (3) 4 or more people on my team
* [ ] (4) No one, managed through secure third party app

**Provide a narritve explaining how team members exchange account information based on the option selected above. :**
<!--- Template Instructions: Explaination should answer the following questions:  
1.  Provide detailed process explaining how members share secrets and account information 
2.  Explain process how secrets and password information are updated when member leaves organization 
3.  Explain how activities are audited and tracked, this should include alerting and traceability of changes --->

### 5.5 Group Management <a id="5-5-group-mgmt"></a>
<!--- Template Instructions: Provide a narrative describing the process that is used to create and update groups for this component.  The process should be comprehensive and should include the use of any external systems such as service now --->

#### 5.5.1 Local Groups
<!--- Template Instructions: Local Groups include all groups that are used to manage the component that are outside a BSP managed LDAP repository or a BSP managed RBAC solution.  If the component manages its own groups through the use of the components access management system then it qualifies as having local groups. Local groups alos include any local operating system group that is used to manage permissions for the component. Ensure that all accounts in section 5.3.1 that use local permissions are mapped to a group in this section. --->

<!--- An example has been provided below please change the example below.  If there are no local account groups then enter  NA | NA | NA --->

| Account Name      | Group Name  | Permission |
|:----------------------|:-----------------|:------------------------------------|
turbotax | %wheel | Sudo access to the operating system
githubuser | OrgAdmin | Ability to administer all organizations within Github

#### 5.5.2 Domain Groups 
<!--- Template Instructions: Domain Groups include all groups that are used to manage the component through a BSP Managed LDAP repository or a BSP managed RBAC solution.  Ensure that all accounts in section 5.4.1 that use domain permissions are mapped to a group in this section. NOTE APPROVED COMPONENTS WITH LOCAL GROUP ADMINISTRATION ARE NOT CONSIDERED BSP MANAGED REPOSITORIES --->

<!--- An example has been provided below please change the example below.  If there are no local account groups then enter  NA | NA | NA --->

| Account Name      | Group Name  | Permission |
|:----------------------|:-----------------|:------------------------------------|
turbotax | grp-local-admins | Sudo access to the operating system

#### 5.5.3 Roles
<!--- Template Instructions:  Roles consist of a group of permissions defined by the component.  Permissions can be mapped back to domain groups or component specific permission sets that make up the group.  The section will highlight the roles and what they are used for as it relates to functionality within the component.  List out all roles and describe their purpose.
Use <br> to create a new line --->

| Role Name      | Permissions Sets | Descriptions |
|:----------------------|:----------------------|:------------------------------------|
Org Admin | Grants edit access, create new orgs, delete orgs, <br> modify and create permissions | Super user role that admnisters Github
