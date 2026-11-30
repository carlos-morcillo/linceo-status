# Status checks

Every 10 minutes a GitHub Actions run requests each address in `urls.txt`. If one does not answer with a 2xx or 3xx code, the run fails and GitHub emails the owner of the repository.

To watch another address, add a line to `urls.txt`.
