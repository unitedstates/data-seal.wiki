Still very much TODO.

url | url state | description 
--- | --- | ---
`^/$` | | Landing page
`^/upload/$` | GET | Show "check a file by uploading it" form
`^/upload/$` | POST | Check file being uploaded
`^/search/$` | | Search known files (GET parameters)
`^/file/<id>/$` | | Info on given file (redirected here via `/upload/` or linked to via `/search/` result)
`^/admin/$` | Not Logged In | Login page
`^/admin/.*` | Not Logged In | Redirect to `/admin/`
`^/admin/$` | Logged In | List of documents in the system, other basic account management
`^/admin/add/$` | Logged In | Add a document
`^/admin/<id>/$` | Logged In | Edit/replace/delete a document