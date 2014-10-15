This outlines the technical criteria concerning inclusion of addons into our managed list of Alfresco addons. Non-technical criteria are outlined in the corresponding [wiki article](https://github.com/OrderOfTheBee/addons/wiki/General-rules-for-addon-inclusion).

## General Guidelines

For the sake of clarity, the following sections use vocabulary based on [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt) to clearly state the relevance / strictness of individual rules.

Any rule that uses "must" or "must not" is an absolute inclusive / exclusive requirement that leads to an addon not being included.
Rules with "should" and "should not" are either qualitative or quantitative requirements that an addon may choose not to fulfill completely provided a reasonable argument can be made. An example may be "An addon should be compatible to at least one supported version of Microsoft Internet Explorer" which can be reasonably argued not to apply to an addon explicitly making use of functionality only supported in modern browsers (e.g. Web RTC).
Any requirements defined using "may" are optional and do not exclude an addon from inclusion. Those requirements are to be understood as recommendations or best-practices aggregated from the committees experience in terms of developing, maintaining, administering or working as a user with Alfresco-based systems and addons.

As sure as development practices are ever changing, so are the requirements outlined on this page or any sub-page(s). Already accepted addons will retain their status even if they no longer fulfill all requirements. We will support and work with the author of an accepted addon to comply with updated rules when the next [re-evaluation](https://github.com/OrderOfTheBee/addons/wiki/Rules-for-addon-re-evaluations) is due.

## Packaging / Artifacts

* An addon that provides extensions to the Repository-tier, Share-tier or both must be available in packaged form that can be installed via command line or build tooling (AMP / JAR), dropped into the application server hosting Alfresco (JAR) or uploaded into the data dictionary of a running Alfresco instance (ACP).
* An addon that provides tooling to work with an Alfresco installation must be available as an installable package (depending on the platform), an extractable archive or an automated installer.
* Users must not be required to build the addon themselves and should find a versioned release of the addon on the homepage of the addon or a site being linked to. Optional elements of the addon may be provided in separate artifacts.
* Installation and configuration of an extension addon must not require manual copying of individual files or editing existing configuration files in the Alfresco web application(s) other than alfresco-global.properties or share-config-custom.xml.
* The addon must be accompanied with documentation on how to install, configure and use it in a sufficient manner. An unfamiliar user should require only one (step-by-step) pass of the documentation to succeed in these aspects without encountering noticable errors, requiring multiple restarts or asking for support/help in a public forum or mailing list.
* The addon documentation must list any dependencies on other addons, third-party components or environments with the respective version range(s) of supported releases. The documentation must clearly state which minimal version of Alfresco is required / supported.
* Those parts of the addon that are available in source artifact form should have build tooling in place to allow re- or custom building. This tooling must produce a result that matches the pre-built variant when no changes have been made to the source artifact form. The build tool should be based on community accepted standard technology, e.g. Maven for extension addons in JAR/AMP form.