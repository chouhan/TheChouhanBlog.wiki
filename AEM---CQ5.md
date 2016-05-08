**Resource URL's**

**Types of Content Management Systems**

*  https://www.cmscritic.com/directory/cms/

**AEM Setup:**

*  Intellij: https://docs.adobe.com/content/docs/en/cq/5-6-1/developing/developmenttools/howto-develop-aem-projects-with-intellij.html

* Maven: https://docs.adobe.com/content/docs/en/cq/5-6-1/developing/developmenttools/how-to-build-aem-projects-using-apache-maven.html

**AEM Samples**

*  Samples: 
    * https://github.com/Adobe-Consulting-Services
    * https://github.com/davidjgonzalez
*  Adobe: http://adobe-consulting-services.github.io/acs-aem-samples/

**Publisher:**

*  Security checklist before going live: http://docs.adobe.com/docs/en/aem/6-0/administer/security/security-checklist.html
*  Enable cache flush to the dispatcher over SSL: http://dev.day.com/docs/en/cq/current/deploying/config-ssl.html#Configure%20Replication%20Agents%20to%20Use%20Secure%20URLs
*  Enable Single Sign On (GSSSO): http://docs.adobe.com/docs/en/cq/current/deploying/single_sign_on.html
Somebody's useful list of AEM bookmarks: http://aemtips.blogspot.com/2013/05/my-huge-list-of-aem-bookmarks.html

**Author:**

*  Do we want a dispatcher in front of the authoring instance? Using a Dispatcher with an Author Server
Replication to publisher over SSL: http://dev.day.com/docs/en/cq/current/deploying/config-ssl.html#Configure%20Replication%20Agents%20to%20Use%20Secure%20URLs
*  Enable Single Sign On (GSSSO): http://docs.adobe.com/docs/en/cq/current/deploying/single_sign_on.html
Users/Groups/Permissions: http://docs.adobe.com/docs/en/cq/current/administering/security.html

**Dispatcher:**

*  Presentation on dispatcher caching: http://www.slideshare.net/andrewmkhoury/aem-cq-dispatcher-caching-webinar-2013
*  Dispatcher caching of entitled content: http://docs.adobe.com/docs/en/dispatcher/permissions-cache.html
*  Configuration guide: http://helpx.adobe.com/experience-manager/using/dispatcher-faq.html
*  SSL Communication between the Dispatcher and the Publisher: http://helpx.adobe.com/experience-manager/kb/SecureDispatcherAppServerCommunication.html
*  Setup log rotation on the dispatcher: http://helpx.adobe.com/experience-manager/kb/SetupDispatcherLogRotation.html
*  Disable caching of some pages: http://helpx.adobe.com/experience-manager/kb/DispatcherNoCache.html
*  Dispatcher topics: http://helpx.adobe.com/experience-manager/kb/index/dispatcher.html
*  Enable SSL: http://dev.day.com/docs/en/cq/current/deploying/config-ssl.html#Configure%20Replication%20Agents%20to%20Use%20Secure%20URLs
*  Enable Single Sign On (GSSSO): http://docs.adobe.com/docs/en/cq/current/deploying/single_sign_on.html

**JCR:**

*  Jackrabbit Node Naming Conventions: http://wiki.apache.org/jackrabbit/NodeNamingConventions
*  JCR Query Node Recommendation: http://www.connectcon.ch/content/dam/connectWE/Pr%C3%A4sentation_Marcel_Reutegger.pdf
*  Efficient content structures and queries in CRX (Marcel Reutegger, Adobe Systems Incorporated): http://vimeopro.com/pvvideo/adaptto2012/video/51302893

**Multi Site Manager:**

*  Adobe MSM and Translation Best Practices (PDF): http://dev.day.com/content/ddc/en/gems/msm-and-translation--best-practices/_jcr_content/par/download/file.res/20130731_Adobe_MSM%20and%20Translation_Best%20Practices.pdf

**AEM HotFixes:**

*  From Adobe: https://helpx.adobe.com/experience-manager/kb/aem6-available-hotfixes.html

**Official Adobe Experience Manager documentation**
http://docs.adobe.com/docs/en/cq/current.html

**A quick reference for things I tend to look up a lot:**
http://aemcasts.com/qr.html

**A variety of samples (They should be mostly relevant for 5.x)**
https://github.com/davidjgonzalez/com.activecq.samples/tree/master/core/src/main/java/com/activecq/samples

**Mapping domains to JCR locations**
http://helpx.adobe.com/experience-manager/kb/HowToMapDomains.html

**Sling Servlets**

* http://sling.apache.org/documentation/the-sling-engine/servlets.html
* http://dev.day.com/content/ddc/blog/2008/07/cheatsheet.html

**Query Builder**

* Lots of example and how to use the HTTP and Java APIs: http://dev.day.com/docs/en/cq/current/dam/customizing_and_extendingcq5dam/query_builder.html

* Click through the various PredicateEvaluators to see the support OOTB functions: http://dev.day.com/docs/en/cq/current/javadoc/com/day/cq/search/eval/PredicateEvaluator.html

* Query Builder Debugger: http://wcms-auth-dev-1.gir.services.gs.com/libs/cq/search/content/querydebug.html

* Search documentation: http://docs.adobe.com/docs/en/cq/current/core/developing/searching_in_crx.html

**Storage**

* Details on compaction, etc: http://docs.adobe.com/docs/en/aem/6-0/deploy/upgrade/microkernels-in-aem-6-0.html

---

**AEM Console**

* Main Admin Page: Create Projects, Sites, Publications, etc., "/projects.html"
* Crx de: AEM Web Based IDE "/crx/de/index.jsp"
* Bundles: Gives the list the bundles installed in AEM, we could verify that the current status of bundle, the version of the bundle etc. "/system/console/bundles"
* Components: Gives the list of built in and user defined components. "/system/console/components"
* Configuration Manager: The AEM configurations including purging scheduler, request filter etc. "/system/console/configMgr"
* Authentication Modules: The firms LoginModule should have highest ranking with SUFFICIENT flag. "/system/console/status-jaas"
* JCR Report Root: Document should be found based on the publication date directory "/crx/de/index.jsp#/content/research/en/reports"
* Broad Dissemination Root: The node stores the document guid waiting for replication to publishers. "/crx/de/index.jsp#/var/broadDissemination"
* Replication Queue: The message waiting in replication queue from author to publisher. "/etc/replication/agents.author.html"

---

**Adobe Recommendation for AEM instances deployment:**

**Dispatcher/Web server tier**

*  Same as the publisher

**Publish tier (Per formula)**

*  4 Cores @ 3Ghz+
   * If we use the Skybridge encryption mechanism, R/W operations will be more CPU intensive, so we may need more cores.
*  4GB Heap (8GB+ total)
*  Disk Size: TBD based on # of each asset size

**Author tier (General author sizing)**

*  Each Author Server 8-12 Cores @ 3Ghz+
*  Author scales well up to ~12 CPUs
*  1 x Master
*  1 or more x Slave
*  Depending on author traffic # of cores may be scaled back
*  4-8GB Heap (depending on DAM behavior)
*  Is faster IO is limited (ex. SSD), use on Author over Publish
*  5.6.x Authors scales vertically; Or require offloading to other non-clustered satellite Author servers.

**Storage Technology**

*  Local disks in Raid1 or Raid10; prefer SAS over SATA
*  If local disks are not possible; SAN using iSCSI or FiberChannel
   * Avoid NFS and CIFS
   * Most adobe customers use EBS on AWS and this offers sufficient performance. A few that have specific needs wrt to IO latency, use either SSD or IOPS