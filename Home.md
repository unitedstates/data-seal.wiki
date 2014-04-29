This is a project of the [U.S. Open Data Institute](http://usodi.org/) to provide a system where open data released by governments can be authenticated by end users — whether or not the data was downloaded from the official source.

Government data releases need to abide by local laws (for example, the District of Columbia Official Code) and should also abide by the [Uniform Electronic Legal Material Act (UELMA)](http://www.uniformlaws.org/Act.aspx?title=Electronic+Legal+Material+Act). Part of the UELMA provisions state that “legal material be…authenticated, by providing a method to determine that it is unaltered”.

This project aims to provide agencies with a web-based interface to provide this functionality.

Care should be taken to avoid misinterpreting *data integrity* as inclusive of *authentication*. Not only should a user have the ability to validate that data has not been tampered with since release, but a user must also have the ability to *authenticate* that given data was provably distributed by a given agency at some point in time (and not simply a well-constructed checksum collision).

---

## High-level needs

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED",  "MAY", and "OPTIONAL" in this document are to be interpreted as described in [RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

"Administrator" is an individual at an agency with "superuser" access to add/remove other administrator or employee accounts.  
"Employee" represents an average agency user of the product, who may manage data files/documents available on the service.  
"Users" are normal, public visitors from the internet.

* Employees **must** have some secure ability to log in to the service.
* Employees **must** be able to upload data files and provide metadata about said files.
* Employees **must** be able to edit file metadata and upload new versions of data files.
* Employees **must** be able to remove files from the service.
* Administrators **must** be able to add/remove/edit employee accounts
* Administrators **must** have all access as employees
* Users **must** be able to upload a data file to double-check that the file was actually released by the agency and has not been tampered with.
* Advanced users **should** be able to retrieve [file hash](https://en.wikipedia.org/wiki/Checksum) information or PGP signatures (depending on final implementation details).
* User uploads **should** be rate-limited based on IP address or other clustering mechanism, so that a flood of uploads does not cause the service to become overloaded due to excessive PGP signature checks or file hash/checksum checks.

During installation: [TODO]

* The installing administrator **must** have a way of setting up initial administrator user account.

---

## Architecture

A basic Django application, configured and integrated with [this fork of python-gnupg](https://pypi.python.org/pypi/gnupg), a wrapper around the `gnupg` command-line client.

The Django frameowrk has a [well-documented login system](https://docs.djangoproject.com/en/dev/topics/auth/passwords/), using the [PBKDF2](http://en.wikipedia.org/wiki/PBKDF2)+SHA256 method for key strengthening (deliberately slowing down the rate at which a password can be hashed — and therefore brute forced).

It is recommended that a new GPG key be generated for installations of this project. (In fact: this project should contain a "first time setup" wizard that shields all actual GnuPG complexity from an implementor of this project.)

Some basic groundwork for "Phase 1" of the project:

* [[DataModel]]
* [[Workflows, Routes, and Views]]
* [[GPG in Python]]

---

## Timeframe / Scope

**Phase 1** represents the initial buildout of a minimum viable prototype, from April 28 through mid-May.