# Demo project
The [demo project](https://github.com/magagr/adp_project) exemplifies tool usage
for the project part of the course:
  - Version control with git.
  - Remote repository on github.
      - Including use of the github issue tracker and project board for visualization.
  - Continuous integration builds with Travis CI

Content-wise, the demo project provides two things:

1. [Meta level requirements on the project](https://github.com/magagr/adp_project/blob/master/project.md)

2. [A report template](https://github.com/magagr/adp_project/blob/master/report_template.md),
  covering both the sprints and the final postmortem reflection.

These are both in written in markdown; other formats -- tex, docx, and pdf --
are created by the build,
and deployed to the [releases area](https://github.com/magagr/adp_project/releases).


# Git Primer
For an introduction to [version control](https://git-scm.com/video/what-is-version-control) in general, and git in particular, the git documentation provides a short series of [video clips](https://git-scm.com/videos). There is also an [online tutorial](https://try.github.io) covering both git, and integration with github.

The [about](https://git-scm.com/about) section of the git web site covers some noteworthy aspects of git compared to other version control systems. When learning git, consider in particular:

- [The staging area](https://git-scm.com/about/staging-area)
- [The distributed nature of git](https://git-scm.com/about/distributed)
- [Local branching and merging](https://git-scm.com/about/branching-and-merging)


# Github
Github provides quite extensive [documentation](https://help.github.com/).
For example the basics of [creating a repo](https://help.github.com/articles/create-a-repo/).

## Visualization
A [project board](https://github.com/magagr/adp_project/projects/1) visualizes the work of the team,
in terms of issues (features/stories/tasks, the terminology varies with the details),
and their status. Use the lanes in the example:
*product backlog*, *sprint backlog*, *ready for acceptance test*, and *done*,
as a starting point in your own team setup.
To populate to project board, issues need first be [created](https://help.github.com/articles/creating-an-issue/).

Further documentation from github:
- [Issue tracking](https://help.github.com/articles/managing-your-work-with-issues/)
- [Project boards]https://help.github.com/articles/tracking-the-progress-of-your-work-with-project-boards/)


# Continuous integration with Travis CI
The continuous integration builds for the demo project uses Travis CI.
There are, however, numerous comparable cloud services for continuous integration,
so any particular favorite will likely do the job.

[The basic](https://docs.travis-ci.com/user/getting-started) two things are typical:
1. Connect the service to the github repository.
2. Add a file with build instructions, `.travis.yml` for Travis, to the repository.

The Travis documentation also has a [complete beginners guide](https://docs.travis-ci.com/user/for-beginners)
to continuous integration, of the could service variety.


# Resources
- [Git web site](http://git-scm.com)
- [Pro Git](http://git-scm.com/book) (freely available book on Git)
- [Simple git guide/cheat sheet](http://rogerdudler.github.io/git-guide)
