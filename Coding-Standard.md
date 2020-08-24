## Naming Convention
1.	Use meaningful names
2.	Function and variable names in snake_case
3.	Classname in PascalCase
4.	Constants snake_case capitalized
## Indentation/Space
1.	Use 4 spaces for indentation(Python 3 disallows mixing the use of tabs and spaces for indentation)
2.	Separate top level function and classes with two blank lines
3.	Separate method definition inside class by one line
4.	Maximum length of line should be less than 80 characters
5.	There should be no trailing white spaces
## Imports
1.	Import from Python standard library(1st)
2.	Import from core Django(2nd)
3.	Import from 3rd party vendor(3rd)
4.	Import from Django Apps(4th)(Current Project)
5.	Avoid import *
## Migrations
1.	Do not modify the files created by makemigration command(do not add custom sql command)
2.	Place custom sql command if needed in a separate file and do not mix it with the auto generated files from makemigration command
3.	Forward and backward migration work only on auto generated files by makemigration command
4.	Not all migration can be reversed
5.	Add — database=<dbConfigName> always in your migration
## Forward Migration
1.	python manage.py migrate appname 0002 — settings=project.settings.<Env> — database=<dbConfigName>
2.	python manage.py migrate appname 0003 — settings=project.settings.<Env> — database=<dbConfigName>
3.	Suppose it added all the migration 0001.py , 0002.py , 0003.py , 0004.py
## Backward Migration
(Remove New migrations -0002.py , 0003.py , 0004.py)
1.	python manage.py migrate appname 0001 — settings=project.settings.<Env> — database=<dbConfigName>
## Response Status
1.	Response message with status codes
{
    ‘status’:’success|error’,
    ‘data’:{
             'result':{} || [] , ''
            }, #one level
    ‘meta’:{} #any meta information that you want to pass
}
1.	200 OK — Success — GET/PUT — return resource/status message
2.	201 Created — Success — POST — provide status message or return newly created object
3.	204 No Content — Success — DELETE
4.	304 Unchanged — Redirect — ALL — Indicates no changes since last request
5.	400 Bad Request — Failure — GET/PUT/POST — invalid request, return error messages
6.	401 Unauthorized — Failure — ALL — missing credentials/Authentication required
7.	403 Forbidden — Failure — ALL — restricted content
8.	404 Not Found — Failure — Resource not found
9.	405 Method Not Allowed Failure — Failure — ALL — An invalid HTTP method was attempted

## Tools/Extra
1.	Code Quality — flake8
2.	Environment Manager — venv
3.	Testing — pytest
4.	IDE — sublime,vim,pycharm
5.	Debug — pdb

