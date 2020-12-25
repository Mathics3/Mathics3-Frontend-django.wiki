# Get latest sources:

    $ git pull

# Change version in mathics_django/version.py

Update `__version__` in `mathics_django/version.py`.


    $ source mathics-django/version.py # to set in POSIX shell
    $ echo $__version__
    $ git commit -m"Get ready for release $__version__" .


# Update Changes

    $ make ChangeLog

Update `NEWS.md` from `ChangeLog`.


    $ make check
    $ git commit --amend .
    $ git push   # get CI testing going early

http://rst.ninjs.org/ can be used for checking the RsT.

# Check package from github

Todo: turn this into a script in `admin-tools`

	$ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest; pushd /tmp/gittest
	$ pyenv local 3.7.7  # Use a version that is not the most recent
	$ pip install -e git://github.com/mathics3/mathicsscript.git#egg=mathicsscript
	$ mathicsscript --version # see that new version appears
	$ mathicsscript -e "1+2"
	$ pip uninstall mathicsscript
	$ popd

# Make packages and check

    $ (cd ./admin-tools && bash ./make-dist.sh)
	$ twine check dist/mathicsscript-$__version__*

# Release on Github

Goto https://github.com/mathics3/mathicsscript/releases/new

Now check the *tagged* release. (Checking the untagged release was previously done).

Todo: turn this into a script in `admin-tools`

	$ git pull # to pull down new tag
    $ pushd /tmp/gittest
	$ pyenv local 3.7.7 # Use a version that is not the most recent
	$ pip install -e git://github.com/mathics3/mathicsscript.git@${__version__}#egg=mathicsscript
	$ mathicsscript -e "1+2"
	$ mathicsserver
	$ pip uninstall mathicsscript
	$ popd

# Upload the release to PyPI

Upload it to PyPI with twine
```bash
$ twine upload dist/mathics_django-${__version__}*
```

Move uploaded versiosn to `dist/uploaded`.

# Post-Release

* Update docker setup
* Announce release on Google-Groups pages
  * https://groups.google.com/forum/#!forum/mathics-devel,
  * https://groups.google.com/forum/#!forum/mathics-users, and
  * https://groups.google.com/g/sage-develsage-users
* Update `__version__` to `NEXT_VERSION.dev0`
