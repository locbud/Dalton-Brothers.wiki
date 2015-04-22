In this section we summarize key points about Github flow which our team will follow to make sure that the our personal and team use of Github will be consistent, effective, efficient and importantly simple enough to carry out (More details with thorough explanations about GitHub flow can be found in articles listed in references)
* Master is always deployable.
* Branch whenever working on a new feature, a new enhancement or a new fix. New branch must be created off of master. Branch name must be descriptive.
* Commit locally and push your work to the server regularly (**to the branch you are working on, not to master**). 
* Make pull requests with the following reasons ..
.. 1. Needing feedbacks..
.. 2. Needing helps or discussions ..
.. 3. Being ready to merge, needing QA review from peers in team ..

(Vote with ⅔ majority for common consensus - important ones should be discussed with our supervisor or client).

Once:

1. the pull request review has been complete with all problems being correctly resolved,
2. the change or feature has been signed off by the product owner,
3. and the branch passes Continuous Integration (CI),

the one who worked on that branch is allowed to merge his work to the master for a deployment.

**Note:** This GitHub flow is applied to all research/documenting and project development works, except that we do not have CI for research work, prototyping or documenting stuff (instead we have checklists for them). This GitHub flow must be applied to all of these kinds of work to ensure master branch is always safe under any circumstance.

**References:**

[http://scottchacon.com/2011/08/31/github-flow.html/ ](https://guides.github.com/introduction/flow/ )

[https://guides.github.com/introduction/flow/ ](https://guides.github.com/introduction/flow/ )