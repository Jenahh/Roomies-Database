# Start here — Roomies CSC 4402

Public demo: https://roomies-web-production.up.railway.app/

The complete application is available at the public link above. For local use,
open this repository folder in VS Code. The Python interfaces and tests need only
Python 3.10+. Run `python web_preview.py` and open http://127.0.0.1:8080/demo/ for
the database tools. To include the full Roomies interface locally, follow the
frontend build steps in README.md; compiled assets are not tracked by Git.

Run the checks:

```powershell
python roomies.py test
python -m unittest discover -v
python verify_demo.py
```

The supplied seed is preserved. Local browser edits go to
`demo-local-honors.sqlite3`; hosted edits go to the separate persistent Railway
volume. Demo account selection is for fictional classroom identities.

Read README.md for accounts, terminal menus, query results, rebuilding, and hosting.
The report and full-size E-R figures are in docs/. Submit the report PDF and a
separate PDF containing https://github.com/Jenahh/Roomies-Database to Gradescope,
as one group submission. All six participation entries are included. Verify the
final PDF layout after any edits.
