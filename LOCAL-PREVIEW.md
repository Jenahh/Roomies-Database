# Roomies local preview

Public demo: https://roomies-web-production.up.railway.app/
The deployment follows honors-public-demo in the database repository.

Open the database repository in VS Code and run:

```powershell
python web_preview.py
```

Open http://127.0.0.1:8080/demo/ . The preview uses the Python API and local SQLite
file demo-local-honors.sqlite3. The public site's database is separate. Stop the
local server with Ctrl+C. For the full Roomies interface in a fresh Git checkout,
follow the frontend build steps in README.md first. Compiled web/roomies files
are ignored by Git; the public demo already includes them.

Use the account menu to select Alex/Mia/Sam, Jordan or Taylor. Resident tabs
include Chores and Bills; Details provides announcements, history, households
and leases. Profile > Maintenance issue or Contact my RA > a category opens the
resident submission form. Staff use Requests or Concerns.

README.md contains the complete accounts, operations, CLI commands, test steps,
and rebuild instructions. The build uses a separate frontend checkout and
does not edit its tracked source.
