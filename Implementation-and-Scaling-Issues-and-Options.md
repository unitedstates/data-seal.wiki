Use of GPG for signing and authentication of legal documents is an attractive, light-weight approach to an important element of establishing information security and process integrity.  Some of the issues to be addressed to independently confirm and establish the reliability and scalability of this authentication solution include:

## Suitability Issues:

1) Binding the private signing key used to encrypt the message digest resulting from a hash process with the authoritative publisher of the legal materials that were signed;

2) Ensuring ease of use and reasonable cost and management over the lifecycle of the legal materials; and

3) Providing routine and provable methods to validate the underlying processes and mechanisms used, such as in the event of a spot-check audit or a dispute over the authenticity of legal materials. 

Much can be said in favor of using GPG as a base technology to accomplish each of the above needs.  More background on the authenticity requirement (the first of three requirements posed for UELMA compliant electronic legal materials) is available in the DC Council's "Cranch" project repository, at: (https://github.com/DCCouncil/Cranch/blob/master/documentation/authenticity.md).  GPG directly addresses the top underlying authentication requirements for electronic records that are "legal materials" under UELMA and possesses many advantages over use of X.509v3 certificates, third party certification authorities and Public Key Infrastructure overhead in general.  

As good a fit as GPG appears to be in general, an important next steps toward honing a production-ready solution would clarify or specify in more detail various business/operations, legal/policy and technical/security aspects of use and performance from the vantage point of each key stakeholder and relying party. 

A narrow "mimimum-viable-compliance" measure to establish colorable satisfaction of the few and vague requirements established by UELMA can be stated as necessary success metrics. These requirements are necessary, but not sufficient to warrant or likely to achieve broad scale and sustainable adoption, use and longer term survival.  Initial conceptual hacks and prototypes need not and should not be burdened by the weight of satisfying longer term, bigger picture adaptability, performance and strategic needs.  Nonetheless, the best design phase practices include informed and intelligent awareness of the relevant broader context and whether or how the program is intended to solve for and suit an entire population or a defined segment of users.  

The open source, open standards and light-weight features of this GPG solution for addressing UELMA authentication strongly suggest this approach can achieve a potential ubiquitous usage scenario just as plausibly as it could achieve a strong plurality of total usage or a low ceiling of small usage footprint.  By pursuing the design phase with awareness of the actual 

This legal materials authentication solution has a very rare and important design-phase advantage that can, if managed and executed properly, result in a correspondingly disruptive and valuable end-state success. Namely, the project has the following advantages:

1) The time is right for a solution: A timely and significant problem statement exists, as demonstrated by the broad range and fast growing number of governmental entities and other stakeholders are already independently concluding the requirement of paper volumes as the only authoritative source of state and local legal materials is a current, serious and worsening problem that will soon become untenable; 

2) The right rubric exists for a solution: A clear, complete and coherent underlying rubric exists in the form of UELMA which serves well to focus, frame and constrain design parameters for the proposed authentication solution.  The rubric is sufficient to derive enumerated traceable requirements, provable performance benchmarks, testing protocols and assessment criteria as the basis for UELMA compliance approval or other determination for open source, vendor provided or other implementations of authentication solutions.  Such approval or determination processes can form the basis of future certification, accreditation and audit programs that would be needed in the event the solution was in fact broadly adopted and therefore became a crucial part of the foundation of legal practices, judicial systems and government processes for the country.  

3) Addressing the rubric is of high value: The rubric, if independent of the mere value (or cost avoidance) associated with compliance, because the cost savings, new revenue/business models and deep structural innovations enabled by transition of official government legal materials to electronic records openly accessible by apps and services)  design pattern and  and  usability, scalability and performance factors, 


4) The An immediate achievable large scale adoption path apparently exists 
  
The existing adoption path can be materially refined and improved during the design-phase by anchor to the known operating environments of the actual adopters and other key stakeholders 

installation in, interoperability with and integrations for the actual operating environments, processes and tools referencing, testing for and describing adoption or use scenarios reflecting  to the operating environments

carefully and effectively combined, sequenced and integrated

existing components and processes that are  b

maintaining, testing and documenting how the authentication solution is comprised of 

ccareful orchestration of multiple components that are

that directly solves the problem by directly addressing the rubric's elements  is articulable by reference solely to 
 components of low or no direct cost

ealize the rubric and solve the problem  



5) GPG is the heart of an elegant, powerful solution. The insight that authoritative source and provenance  of electronic records and communications is achievable using public key cryptography to encrypt a message digest with a private "signing" key is at this point well established.  Application of this simple and essential design pattern of public key cryptography and hash functions is the basis of many systems and methods including the initial PGP, as well as industry and transaction specific solutions (eg: the [Account Authority Digital Signature](http://www.garlic.com/~lynn/draft-wheeler-ipki-aads-01.txt).)  Moreover, the specific capability needed for this scenario is precisely what GPG does best when used for "signing" as distinct from the context of a scenario requiring encryption of content to keep it secret from anybody but the intended recipient.  GPG also gracefully avoids, by design, all of PKI's needlessly complex, bloated and misaligned business, legal and technical models, rules, roles, relationships, rights and responsibilities.

To succeed, this authentication solution would ideally have a small group of heterogenous and dedicated  emerging group of cities and states that is now emerging to develop a common approach toward publishing the law of their jurisdiction as authoritative open data. 

There are many creative and very lightweight ways to associating the signing key of the authoritative governmental publisher of legal materials with the corresponding public key in order to meet the UELMO authentication criteria.  the most rapid adoption rates would afford much more time and new resources than are needed to evaluate and adopt appropriate ways to address this need.


The applicable context of UELMA authentication (as well as access and other requirements) can be described and defined so as to derive design requirements mentioned in advantages section.  This can be done by reference to each key stakeholder's respective 1) drivers and inhibitors, 2) requirements and constraints, and their 3) expectations and motivations. Awareness of these dimensions and characteristics of genuine success at achieving the vision and goals (for instance, a graceful transition of legal materials in the US to a simple yet powerful authoritative existence as electronic records in open architectures of services and apps).  and  by earning integration into future platform, application and core services of governmental legal publisher enterprise architecture and supported IT.  

The  legal materials authentication solution and cross-systems suitability of this authentication solution in the context of the intended purposes and outcomes.  

## Next Steps 

Some immediate next steps for this project include implementing the Python library and code (https://pythonhosted.org/python-gnupg/) and doing some basic initial assessment and high level evaluationtion  of readiness for production environment usage by governmental entities acting as authoritative publisher of  UELMA compliant legal materials. Once the library and GPG capabilities are successfully installed and configured (which was not completed during the DC Code Legal Hackathon on May 10th, 2014), the following items are recommended:

* Confirm and document private key management "out of the box" (ie: key generation, storage, protection, access and destruction) and note any gaps between the unrefined/default processes and the expected minimum expectations of implementing governmental entities and other stakeholders.

* Confirm and document the process by which and location where the message digest resulting from SHA hashing of the legal material being "signed" is stored. Then verify that the same message digest results when the same legal materials are hashed using SHA in the same way on an independent system.

* To assess and evaluate proof-of-concept level business/operations, legal/policy and technical/security aspects of the solution if is valuable to attempt a "normal" usage by two or more different independent but collaborating governmental legal entities acting as authoritative publisher of UELMA compliance legal materials and as "relying party" (aka "user" of such materials by an external entity).  

The evaluation should be focused upon an agreed simple and base-case scenario implementation such as conducting the following steps: 1) Install, configure and apply the authentication method to sign legal materials for which each entity is the authoritative publisher and 2) publish the signed legal materials on a web server, and 3) Verify and validate whether legal materials purporting to be signed and published by one or more OTHER collaborating governmental entities are in fact authentic, and 3) Document and share the results.  When staff or consultants of a single legal entity create two installations of a solution such as this, it is predictable that a range of business, legal and technical usability, reliability, interoperability and scalability issues may go unrevealed due to operation within the same business, legal and technical environments, networks and other systems. 

When assessing and evaluating GPG for UELMA signing in independent installations, gaps and other open questions should be noted as issue tickets or wiki documentation, as appropriate and proportional to the gap identified.  For additional value, at least one deliberately erroneous condition can be tested, such as publication of legal materials with a knowingly erroneous signature or other basic error.  The results of verification and validations attempts should be noted.  

An initial evaluation of the type suggested above should be simple, quick and very low cost ideally carried out in the course of a few hours from start to finish.  However, despite the light-weight nature of the exercise, such an evaluation is designed to surface and harvest a "punch list" of high value needed functionality, significant high priority errors and other problems including potential systemic, transactional, data management or other risks.  For this evaluation exercise, it is important that the entities in fact be different and not peer or superior/subordinate units of the same legal entity.  Legal counsel, library or legislative staff at city #1 and at city #2 or at any state government, county government or regional authority (eg water resource authority, regional school district, etc) would very likely be from different legal entities.  By contrast, legal office staff and public library staff of the same city, county or state would likely be from the same legal or unduly intermeshed legal entities and would not qualify to conduct the evaluation. 

## Exploring Subkeys and Model Governmental Key Registry Pages

Potentially, the use of GPG "subkeys" (see informal discussion at (http://superuser.com/questions/466396/how-to-manage-gpg-keys-across-multiple-systems)) could be appropriate for government publishers that are comprised of many lesser included authoritative publishers (eg a state government that includes different agencies and publishing operations for various types of legal materials) or potentially for a consortium approach that includes many different participating cities or towns that wish to share resources and operational load without making the mistake of also sharing private signing keys.  The Debian project makes use of subkeys in a relevant manner: (https://wiki.debian.org/Subkeys?action=show&redirect=subkeys).

It is noteworthy that the Colorado was the first state to enact UELMA (http://www.ncsl.org/research/telecommunications-and-information-technology/uniform-electronic-legal-material-legislation.aspx), given it has also established a very similar method to achieve simple yet secure electronic notarization.  The Colorado "Document Authentication Number" (DAN) is the basic design pattern for electronic notarization, and is defined in Colorado Regulation 8 CCR 1505-11 as follows: 

". “Document authentication number” means a number issued by the Secretary of State that includes the 
Secretary of State’s accounting system validation number issued to each notary upon 
commissioning and a randomly generated number that when used together may constitute the 
notary’s electronic signature and identify both the individual notary and the document to which the 
document authentication number has been affixed." (http://www.sos.state.co.us/CCR/GenerateRulePdf.do?ruleVersionId=3508&fileName=8%20CCR%201505-11)

In addition, opportunities should be provided for governments that wish to use this approach to easily publish their public keys associated with signing keys.  For example, there may be a web page hosted by an umbrella group - or many groups - that bind the keys to the names of the publishing governments.  Whether block chains (as used by BitCoin but in a novel way tailored for transactions that constitute the act of signing legal materials by the authoritative government publisher). 

# Summary and Conclusion

The insight that GPG can provide a good solution to achieve the aims of UELMO is sound and with appropriate design work can provide high value and enable deep innovation. Accomplishing short term and achievable objectives while maintaining awareness about and ample paths for longer term realization of the big goal to transition United States law from paper to electronic records in open data and service accessible formats.