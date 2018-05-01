# Component Plan

## 1. Overview <a id="1-overview"></a>        
The document covers the technical implementation of a Component.  A Component is an individual technology that is deployed to provide functionality to a service or augment platform capabilities.  A component may have addons which augment its capabilities of the individual component but at no time is a component comprised of multiple components.  This plan is designed to explain how individual components are architected and technically deployed within the platform.  The document will also highlight alignment to core security considerations as documented in the Security Plan.

When using KOPS to create the cluster the default OS used was a custom [&ldquo;Debian Image&rdquo;](https://github.com/kubernetes/kops/blob/master/docs/images.md). This repo provide the additional steps to baseline security harding, log forwarding to AWS CloudWatch, file system monitoring and a compliance auditing tool.  This repo is set to allow AWS Codebuild to create new AMI's any time the master branch is commited to.     

### 1.1 Impact Assessment Justification: <a id="1-1-bia"></a>
<!--- Replace text below with jusification statement --->
<!--- Template Instructions: This section is designed for the Technology Evaluation Process. Document here a high level plan of what is to be developed, what it is intended to provide, how the architecture is expected to look and ultimately the service it should support. --->

### 1.2  Component Type: <a id="1-2-ctype"></a>
<!--- Enter an "x" where component type is applicable ensure there are not spaces.  Please select one per section --->
<!--- Example [x] correct format, incorrect format [ x] or [x ] --->
* [X] AWS Service
* [X] Operating System
* [ ] Middleware
* [ ] Web Application
* [ ] Other[specify other]

### 1.3 Architecture review Status: <a id="1-3-earc"></a>
<!--- Select Y for Yes and N for NO --->
1.3.1 Approved: [Y/N]  

1.3.2 URL: 
<!--- ServiceNow ticket goes here --->
1.3.3 Ticket Number: [enter number]  

### 1.4 FedRamp: <a id="1-4-fed"></a>
<!--- Enter an "x" where component type is applicable ensure there are not spaces.  Please select one per section --->
<!--- Example [x] correct format, incorrect format [ x] or [x ] --->
* [ ] Not Approved
* [ ] Under Review
* [ ] Not Applicable

### 1.5 Component Support Type: <a id="1-5-supp-type"></a>
<!--- Enter an "x" where component type is applicable ensure there are not spaces.  Please select one per section --->
<!--- Example [x] correct format, incorrect format [ x] or [x ] --->
* [ ] COTS
* [X] Open Source
* [ ] Custom

1.5.1  License Type
* [ ] Subscription
* [X] Community
* [ ] Contract

### 1.6 Component URL: <a id="1-6-comp-url"></a>
<!--- If the component has a web interface provide the URL of the production instance --->
1.6.1 URL:  <!--- Replace with Component URL --->

### 1.7 Software Version: <a id="1-7-version"></a>
<!--- Enter the software version of the component --->
1.7.1 Software Version:  <!--- Replace with Component URL --->

[&ldquo;Lastest Release&rdquo;](https://github.com/GSA-Briar-Patch/debian_ami/releases)


### 1.8 License: <a id="1-8-license"></a>
<!--- Enter the license type of the component --->
1.8.1 License:  <!--- Provide link to software licensing  --->

### 1.9 Technical Evaluation Unique ID: <a id="1-9-tep-uid"></a>
<!--- Enter the TEP unique ID.  This will be provided by Security.  Contact security for ID --->
1.9.1 TEP ID:  <!--- replace this with TEP UID  --->

### 1.10 Assumptions: <a id="1-10-assump"></a>
This document is technical implementation guide.  It is assumed that the reader of this document understands core service components of this service as highlighted in the Service Catalog.

This is not a System Security Plan (SSP), the document is a technical explanation for core architecture of the component and can be used as a source to be referenced from other core documents but is not intended to replace or be used as an SSP.

<!--- Add additional considerations in this sections.  Considerations are component specific attributes, settings or configurations that the reader of the document must acknowledge in order to fully understand the implementation. --->

### 1.11 Document Reivew: <a id="1-11-doc-rev"></a>
Business processes and technical implementations are continually enhanced and weaknesses in the current practices are being identified regularly.  To ensure that this component maintains a secure and up-to-date environment, the document is reviewed and updated at least annually to ensure that it contains all of the most current and relative information.  All changes related to this document are captured through Github Pull requests to validate review cycle of document:

1.11.1 Author of Document
<!--- Enter authors of this document along with email address.  Example John Doe | john.doe@ --->
| Authors Name     | Authors Email Address  | 
|:------------------------ |:---------------------------------|
John Doe | john.doe@

### 1.12 Reference Documentation: <a id="1-12-ref-doc"></a>
<!--- Enter associated documents that are referenced as supporting components techologies for this component.  Example IDM Plan | https://google.idmplan.com --->

## 2. Configuration items (Enterprise Serivces) <a id="2-config-item"></a>  
Configuration items are add-ons that are used to make the component functional based on the way it is used. The table below outlines the configuration items needed to support the component.

<!--- List configuration items in this section.  
<!--- Example 2:  RHEL | 7.2 | Operating system used to host --->
| Configuration Name      | Software Version  | Description  |
|:---------------------- |:-----------------|:--------------------------|
RHEL | 7.2 | Operating System used to host configuration item

## 3. Technical Approach <a id="3-tech-app"></a>
<!--- Template Instructions: Technical Approach provides the technical implementation necessary to address section 1.1.  The approach should provide a full Technical write up of the Architecture of the solution and highlight how it integrates with Configuration items listed in section 2.  This section should not be a summary but will be detailed descriptions of all the inputs and outputs that the components will have. --->

### 3.1 Component Architecture Diagram
<!--- Template instructions:  The diagram should highlight how the component is setup.  The setup should resemble a stack diagram that shows the different overlays and how the configuration items interact with the component.  Critical ports should be highlighted in this diagram and critical integrations should be highlighted. --->

![Image of sample arch diagram add actual diagram into images folder and change URL]

### 3.2 Network Architecture Diagram
<!--- Template instructions:  The diagram should highlight how the component communicates over the network.  Some components will only communicate internally within themselves.  Ensure this is hightlighted, for all other components communicating over the network, security groups, ACL's and secure ports MUST be shown. --->

![Image of sample network diagram add actual diagram into images folder and change URL]()

## 4. Configuration <a id="4-config"></a>
<!--- Template Instructions:   Configurations refer to settings within the component that are configured as part of the setup process for the component.  While other sections go into detail about specific configurations, this section should capture any settings that are enabled or set as part of the component setup.  Setting examples include timeout settings, encryption settings, network settings,  web server setting and custom settings used to setup the component.  Screen shots are acceptable for this section --->
