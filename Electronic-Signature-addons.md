_**Note:**_ Since NPAPI lack of support in Google Chrome last September 2015 no applet based addon will run on this browser. Mainly X509 Certificate (Client) addons are affected by this restriction.
## Classification criteria
* **X509 Certificate (Client)** Electronic Signature operation is performed on client machine, by using a certificate physically owned by the user. It produces an attached (e. g. PAdES format) or detached (e. g. XAdES format using .xsig extension) electronic signature file.
* **X509 Certificate (Server)** Electronic Signature operation is performed on server machine (Alfresco), by using a certificate physically stored on this server. User allows the operation by identification mechanisms (e. g. user / password). It produces an attached or detached electronic signature file.
* **Handwritten** Signature operation is performed by the user as an image of their physical signature. It can include biometric verification. It produces an image that can be attached to the document.
* **External service** Signature operation is performed by a third-party service outside of Alfresco. 
* **License** Addon license declaration.

||  X509 Certificate (Client) | X509 Certificate (Server) | Handwritten | External service | License |
|---|:---:|:---:|:---:|:---:|---|
|[1]|     |     |  X  |  X  | Propietary |
|[2]|  X  |     |     |     | GPL |
|[3]|  X  |     |     |     | Propietary |
|[4]|     |     |  X  |     | GPL |
|[5]|  X  |     |     |     | Propietary |
|[6]|  X  |     |     |     | GPL |
|[7]|     |  X  |     |     | CC |
|[8]|  X  |     |  X  |     | Propietary |
|[9]|     |  X  |     |     | Public domain|
|[10]| X  |     |  X  |  X  | AGPL
|[11]|    |  X  |  X  |  X  | Propietary
|[12]|    |  X  |  X  |     | AGPL

[1] SKYTIZENS Advanced Electronic Signature
https://addons.alfresco.com/addons/skytizens-advanced-electronic-signature

[2] Sinadura PDF digital signature client for Alfresco ECM
https://addons.alfresco.com/addons/sinadura-pdf-digital-signature-client-alfresco-ecm

[3] Queres Digital Signature Alfresco Share
https://addons.alfresco.com/addons/queres-digital-signature-alfresco-share

[4] GroupDocs Signature
https://addons.alfresco.com/addons/groupdocs-signature

[5] Digital Signature via applet for Alfresco Share
https://addons.alfresco.com/addons/digital-signature-applet-alfresco-share

[6] Alfresco Share electronic signature (using Applet)
https://addons.alfresco.com/addons/alfresco-share-electronic-signature-using-applet

[7] Digital signing
https://addons.alfresco.com/addons/digital-signing

[8] Online PDF Signer
https://addons.alfresco.com/addons/online-pdf-signer

[9] Add Digital Signatures to pdf files
https://addons.alfresco.com/addons/add-digital-signatures-pdf-files

[10] .be eID Sign (RedTree)
https://addons.alfresco.com/addons/be-eid-sign-redtree

[11] DocuSign Connector for Alfresco
https://addons.alfresco.com/addons/docusign-connector-alfresco

[12] CounterSign for Alfresco
https://addons.alfresco.com/addons/countersign-alfresco