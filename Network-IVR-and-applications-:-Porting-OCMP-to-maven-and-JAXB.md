<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  <span>[Network IVR and applications](index.html)</span>
2.  <span>[Network IVR Software implementation](Network-IVR-Software-implementation_311918902.html)</span>
3.  <span>[Moonshot for Network apps](Moonshot-for-Network-apps_883043181.html)</span>

</div>

# <span id="title-text">Network IVR and applications : Porting OCMP to maven and JAXB</span>

</div>

<div id="content" class="view">

<div class="page-metadata">Created and last modified by <span class="author">alcom</span> on Jan 27, 2014</div>

<div id="main-content" class="wiki-content group">

#### Maven

Maven provides a default layout for the source tree. This helps new developers to easily understand what is built, and where. Lots of common java features are also well integrated: junit, sonar, eclipse, etc. Dependencies are handled with no extra burden to the developper.

The msemp branch of the OCMP subversion project is maven-enabled for OCMP-base: Out of the various jars/wars entering the OCMP base classpath, 10 of them are built with maven:

<div class="preformatted panel" style="border-width: 1px;">

<div class="preformattedContent panelContent">

<pre>core/pom.xml                                    master pom building OCMP core packages
core/ocmpcore-jar/pom.xml                  sub-project building OCMPCore.jar
core/oam-jar/pom.xml                           sub-project building hpocmp-oam.jar
core/oam-war/pom.xml                         sub-project building OCMPOAM.war

core/clustermgt/pom.xml                            master pom building the cluster management packages
core/clustermgt/doclet-jar/pom.xml                   sub-project for Doclet.jar
core/clustermgt/ocmpmgmt-jar/pom.xml           sub-project for OCMPMgmt.jar

common/pom.xml                             master pom building OCMP common packages
common/spawner-jar/pom.xml            sub-project for spawner.jar
common/common-jar/pom.xml            sub-project for common.jar
common/littleb-jar/pom.xml                  sub-project for littleb.jar
common/unix_jni/pom.xml
common/log4c_jni/pom.xml

</pre>

</div>

</div>

Benefits:

*   no need for a dependency zip, OCMP core built in a minute.
*   easy development with eclipse: checkout sources, "Import/Maven/Existing Maven Project", build, done.

The project uses the sonatype repository [http://cmsgvm02.gre.hp.com:8081/nexus/content/groups/public](http://cmsgvm02.gre.hp.com:8081/nexus/content/groups/public)

sonar is included in the build.

**Remaining work:** other jars

##### JAXB

Maven does not cope easily with external command-line tools, and the _XMLConfigLoader_ and _castor_ were replaced by plain JAXB marshalling/unmarshalling.

The 3 "legacy" configuration files (Network/Global, Services/Global, Resources/Global) were reverse-engineered to build the regular xml schema, using the DTD and the descriptions at the top of each file.  
(the 3 additional config files: rtp_xxx, ccxml_xxx and tdm_xxx already had schemas).

All these schemas are now integrated in a single namespace: _com.hp.opencall.media.config_. The schema elements are grouped by functions in a few schema files, all stored in _src/main/resources_. OCMPCfg.xsd is the master file, including all the other ones:

<div class="preformatted panel" style="border-width: 1px;">

<div class="preformattedContent panelContent">

<pre>ccxmlsvcconf.xsd
ChannelBankCfg.xsd
DestinationSetsCfg.xsd
IAMsCfg.xsd
Iphase.xsd
ISDNCfg.xsd
ISUPVirtualTrunkgroupCfg.xsd
MediaManagerCfg.xsd
OCMPCfg.xsd
ResourcesCfg.xsd
RoutingPlanCfg.xsd
RTPTPProviderCfg.xsd
ServicesCfg.xsd
SIPCfg.xsd
SS7Cfg.xsd
</pre>

</div>

</div>

To simplify further, the new code stores all this in a single xml file (compared to 6 previously), with single-shot load/save/copy operations (see _hp.opencall.media.config.Configurator_).

The package com.hp.opencall.media.config also contains a _ConfigConverter_ utility class, that reads old configuration files, and converts them to the new format.  
The _Configurator_ class automatically attempts to convert all configs when it starts. Every config file that is sucessfully converted, is renamed xxx_.converted_. If all configs are converted sucessfully, the directory _Services/Global_ is renamed _Services/Global_Converted_, thus stopping any further attempt to run conversions. No old config file is removed (just renamed). The new configurations are all stored in _/etc/opt/OC/ocmp_.

Note: when reading old config files, the description items must be removed and replaced by the new namespace. This is done by the XSL transformation files (also in src/main.resources)

**Class names:** Due to lack of flexibility in JAXB, it was not possible to keep the name of the generated classes same as with XMLConfigLoader: the Xxxx_cfg suffix is replaced by XxxxCfg. This is easy to understand, but causes many changes in the code. However the errors are reported immediately by the continuous-compiling feature of eclipse, so the fix is trivial.

**Implementation of collections**: JAXB uses List<Item>, while XMLConfigLoader and castor use arrays Item[] . The code was changed to either run a conversion, or when possible, to run natively on the List, using java 6 loops. The latter results in much smaller code, and no type casting.

**Implementation of "choice"**: unlike castor, JAXB does not provide a "getChoice" method. Each of the possibilities must be tested for null. However no cast is required, so in the end the code is smaller.

OAM code: the code in the oam war had to be changed as well.

MediaGroup ConfigSpec, OCMPSupportedCodecs. smil-oclet-engine : converted from castor to JAXB (specific namespaces). Schemas also in src/main/resources.

JUnit tests: a few tests for ConfigConverter in src/test/java, using a sample of old config files in src/test/resources.

Current state: OCMP starts and converts the configs. The OAM runs, configs are listed, load/save works, items can be displayed and changed.

**Remaining work:**

*   complete non regression, especially the OAM
*   configuration CLIs (no attempt yet)
*   support of "external config-spec" in "external config dir" (is this actually used ?)

</div>

</div>

</div>

<div id="footer">

<section class="footer-body">

Document generated by Confluence on Jul 27, 2016 17:25

</section>

</div>

</div>