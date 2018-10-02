How to upload to pip?

```sh
# Should not be in venv (why?)
python3 setup.py sdist
python3 setup.py bdist_wheel --universal
# Go back to venv
source venv/bin/activate
twine upload dist/* --skip-existing 
```
