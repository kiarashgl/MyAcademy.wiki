If you use the following command to run the tests, the `Coverage.py` package will keep track of code coverage:
```
coverage run --source='.' manage.py test
```
Then, you can get the coverage report by running:
```
coverage report --omit="venv/*"
```
The `--omit` argument receives a list of patterns separated by `,` and removes any module with an address that follows any of those patterns. Here we use it to filter out all source codes of our dependencies and get an exclusive report of our own code. 

For a nice HTML formatted version of the coverage report, you can use the `coverage html` command instead, which accepts the same arguments, including `--omit`. This command will create a folder called `htmlcov` and you can open `htmlcov/index.html` in your browser. Notice that `htmlcov/` is already ignored in our `.gitignore`, so you won't need to worry about removing it from the root directory.