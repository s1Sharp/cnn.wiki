_Main link to project https://github.com/s1Sharp/cnn_

Adhering to this process is the best way to get your work included in the
project:

1. Clone the project :

   ```bash
   # Clone your fork of the repo into the current directory
   # Make sure that your github contain ssh-rsa key-pair
   git clone git@github.com:s1Sharp/cnn.git
   # Navigate to the newly cloned directory
   cd cnn
   # Main code of project in 'cnn-winforms/' directory
   ```

2. Run the unit tests and codestyle checker. If you added new functionality, extend existing test cases or add new ones.

   install codecheck tool:
   ```bash
   dotnet tool install -g dotnet-format
   ```
   **Please, make testing and codecheck from time to time**
   ```bash
   cd cnn-winforms/
   dotnet-format './' --folder --check --verbosity diagnostic
   dotnet-format . --check # to automatic format code
   dotnet build
   dotnet test
   ```

3. If you pull changes a while ago, get the latest changes from origin:

   ```bash
   git pull origin master
   ```

4. Commit your changes in logical chunks. For any Git project, some good rules
   for commit messages are
   * the first line is commit summary, 50 characters or less,
   * followed by an empty line
   * followed by an explanation of the commit, wrapped to 72 characters.

   See [a note about git commit messages](http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html)
   for more.

5. Push your topic branch up to git origin repo:

   ```bash
   git push origin <topic-branch-name>
   ```
   or
   ```bash
   git push origin master
   ```
   **Please, avoid push with force flag**
   ```bash
   git push origin master -f
   ```
