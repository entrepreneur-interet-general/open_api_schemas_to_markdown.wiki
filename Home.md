How to upload to pip?

```sh
python3 setup.py sdist
python3 setup.py bdist_wheel --universal
# test the distributions
twine upload dist/* --skip-existing 
```
