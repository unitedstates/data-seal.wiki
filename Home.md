This is a project of the [U.S. Open Data Institute](http://usodi.org/) to provide a system where open data released by governments can be authenticated by end users — whether or not the data was downloaded from the official source.

Government data releases need to abide by local laws (for example, the District of Columbia Official Code) and should also abide by the [Uniform Electronic Legal Material Act (UELMA)](http://www.uniformlaws.org/Act.aspx?title=Electronic+Legal+Material+Act). Part of the UELMA provisions state that “legal material be…authenticated, by providing a method to determine that it is unaltered”.

This project aims to provide agencies with a web-based interface to provide this functionality.

---

## High-level needs

* Users must be able to upload a data file to double-check that the file was actually released by the agency and has not been tampered with.
* Advanced users should be able to retrieve [file hash](https://en.wikipedia.org/wiki/Checksum) information or PGP signatures (depending on final implementation details).
* Administrators must be able to upload data files and provide metadata about said files.
* Administrators must be able to edit file metadata and upload new versions of data files.
* Administrators must be able to remove files from the service.

Some basic sketchwork:
[[DataModel]]
[[Workflows, Routes, and Views]]