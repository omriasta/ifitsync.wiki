Google has updated the required scopes to read/write HR data.
If you were already running the script prior to the change:
* Run git pull to retrieve the new scopes in the script.
* Delete token.pickle file
* Run the script again to reauthorize with google (you will need to do this on a machine that has a web browser).
* Once you have the new token.pickle file which includes the new permissions, you can copy that to a headless server if needed.

If you have never run this before, you are not affected, just make sure you have the latest commit.