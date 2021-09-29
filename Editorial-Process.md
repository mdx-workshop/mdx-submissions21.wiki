# The review process

A submission takes the form of a [Pull Request](https://help.github.com/articles/using-pull-requests/) which is a mechanism in GitHub to request the integration of a contribution into an existing repository. We use this mechanism for our review process because it allows an open
exchange between reviewers and authors with precise references to the submitted files. If you are unfamiliar with GitHub, do not hesitate to open an issue before submission for advice. It may also help to look at an example of a full [submission](https://github.com/mdx-workshop/mdx-submissions21/pull/2) with a completed review process.

When you start a review, the first step is to clone the author's repository to your own computer so that you can inspect and run the code that is part of the submission. Each time an author updates the manuscript or code in reaction to a reviewer's comments, you'll then have to update your local copy using the `git pull` command.


## Reviewer guidelines

The main criterion for acceptance is a clear statement by the authors explaining why their contribution would be interesting for the mdx workshop. The role of the review process is to verify if the proposed submission fits to the program of the workshop.

# The editing process

The role of a scientific editor is to manage a submission from start to end, i.e.
from the initial acknowledgment request to the final publication. As an editor, your goal is to help authors improve their
submission in order to meet the journal's quality standards and to ensure that anyone
can re-use the published code. 

## Editor guidelines

* When a pull request (PR) has been assigned to you, you have to acknowledge
   the PR (in the checkbox of the submission request comment). Depending on your decision, you
   can either **reject** and close the PR (and motivate such decision) or
   **accept** it by assigning one or two reviewers (depending if you intend to
   review the PR yourself or not). You alert the reviewers in the PR
   acknowledgment (use the @ mention syntax). If you think you cannot handle the
   submission within a reasonable delay, you should re-assign the PR to another editor
   after having obtained his or her agreement.

* You have to edit the initial PR text to add some information:

  ```
  **EDITOR**

  * [ ] Editor acknowledgment
  * [ ] Review 1 started
  * [ ] Review 2 started
  * [ ] Review 1 decision [accept/reject]
  * [ ] Review 2 decision [accept/reject]
  * [ ] Editor decision [accept/reject]
  ```

   You'll need to ask reviewers to add their GitHub login after `review 1
   started` or `review 2 started`.  For example `review 1 started (@rougier)`

* During the review, reviewers are free to interact with the authors in the PR to ask for
  clarification or change in any file that is part of the submission.

* Don't forget to update PR labels according to the status of submission

* If both reviewers agree, the paper can be accepted.

# The publication process

t.b.a.
