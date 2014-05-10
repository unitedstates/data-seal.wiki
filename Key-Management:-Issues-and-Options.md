Use of GPG for signing and authentication of legal documents is an attractive, light-weight approach to an important element of establishing information security and process integrity.  Some of the issues to be addressed in order to scale this approach include:

1) Binding the private signing key used to encrypt the message digest resulting from a hash process with the authoritative publisher of the legal materials that were signed;

2) Ensuring ease of use and reasonable cost and management over the lifecycle of the legal materials; and

3) Providing routine and provable methods to validate the underlying processes and mechanisms used, such as in the event of a spot-check audit or a dispute over the authenticity of legal materials. 

Much can be said in favor of using GPG as a base technology to accomplish each of the above needs.  There is a need to clarify how GPG and other elements of the implementation in fact operate and the implications for authentication.  

Some next steps for this project include implementing the Python library and code (https://pythonhosted.org/python-gnupg/) to establish where the signing keys are stored and how they are protected.  In addition, the implementation should confirm that a recommended version of SHA is used and identify where the resulting encrypted message digest is stored to verify that the same message digest results when the same legal materials are hashed using the relevant version of SHA on an independent system.

In addition, opportunities for governments that wish to use this approach to publish their public keys associated with signing keys is recommended.  For example, there may be a web page hosted by an umbrella group - or many groups - that bind the keys to the names of the publishing governments.  Whether block chains (as used by BitCoin but in a novel way tailored for transactions that constitute the act of signing legal materials by the authoritative government publisher). 