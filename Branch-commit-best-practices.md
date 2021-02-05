#### Branch commit best practices
To help streamline the pull request/review process AND as a manner of keeping branches clean a great practice to follow is to regularly commit branch code with brief, semantic commit messages. 

A good rule of thumb is to split the overall tasks into sections of completion, work toward a particular goal (even if it's a minor change), commit, and then move to the next section/goal of completing the task for that branch.

   ```
   $ git commit -m "updates name handler to use lower case"
   ```

To keep commit messages short & semantic consider beginning each message with a verb to describe what was completed for this commit.

   ```
   $ git commit -m "updates readme with commit practices"
   ```

_Following this practice will also help keep commits separate and clean._