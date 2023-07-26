If a new version has to be tagged, follow the steps below:

**Prerequisites**: Make sure that the python packages `build` (`pip install build`) and `twine` (`pip install twine`) are installed on your local machine

1. Make sure all changes corresponding to the new version have been merged into the main branch
2. Change the version in sparkx/pyproject.toml
3. Change the version in sparkx/setup.py
4. On the local machine, pull all changes of the main branch and create an annotated tag. For the exemplary version 1.0.12, this is done with the command
   ```
   git tag -a v1.0.12 -m "version 1.0.12"
   ```
5. Push the tag to the remote repository with
   ```
   git push origin v1.0.12
   ```
6. Go to the SPARKX GitHub repository and click on 'Releases' on the main page. Use the GUI to publish the new tag.
