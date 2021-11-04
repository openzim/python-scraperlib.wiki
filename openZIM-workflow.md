openZIM products mostly fall into two categories: Scrapers producing ZIM files and internal tools to manage everything around them.

Because of this and the profile of our audience, we do not need to maintain different releases:

- Internal tools remain unreleased, and are deployed continuously. Outside users are rare.
- Scrapers are mostly used in the [Zimfarm](https://github.com/openzim/zimfarm), using pinned releases. Non-Zimfarm users are tech-savvy persons due to the nature of the tools. Should a release be problematic for their usecase, they are invited to upgrade.

Our workflow is thus **mostly trunk-based**. We keep a **single stable branch** named **`master`** or **`main`** (depending on when it was created).

Features and bug fixes should **respond to Issues** on github (open one first if there's none) and are developed on separate branches. There is no naming convention for those branches.

Pushing to main branch is usually **not permitted**.

Code is **merged-in via reviewed Pull Requests**:

- if you have access to the repository, push your code on a branch there instead of a fork. Reviewers frequently push to PRs to speed-up review.
- you probably know who's going to review your work (the repo maintainer•s). If unsure, choose [kelson42](https://github.com/kelson42) who will reassign.
- create a draft PR first, without requesting a review and check that all automated test/coverage/codefactor are passed. If you need assistance in getting that cleared, mention the maintainer in a PR comment.
- once this is OK, undraft your PR and request a review. No need to mention the reviewer, she/he will be notified. PR review is a priority for openZIM maintainers. Should you not receive feedback within 3d, mention `@kelson42` on a PR comment.
- use a concise, descriptive name for your PR.
- if the PR not straight forward or if you derived from what was proposed in the Issue, use the PR description to summarize your work.
- make sure to link the fixed Issues to the PR so those gets closed on PR merge.
- include CHANGELOG entries to your PR (if there's one).
- do not push to the branch after requesting review and before it got reviewed. If you need to, please send a PR comment first to halt the review and re-request/comment once you're done.
- mark inline-review-comments as *resolved* once handled to ease re-reviews.
- make sure to rebase off the main branch so it can be merged-in. don't merge main into your branch.
- you **may** be asked to rebase your commits to clean-up the commits history.
- merge is done by reviewer through a merge commit.


## About your code

openZIM development is tailored for low-maintenance and low entry barrier as our team is small and changing with the coming and going of volunteers.

We need our code to be easy to understand and work-with. Keeping the same code stack accross projects allows developers to work on all products and limits the skill set required to contribute. It also allows us to share bits of code, such as with [zimscraperlib](https://pypi.org/project/zimscraperlib/) and [kiwixstorage](https://pypi.org/project/kiwixstorage/).

- Docker-first. We deploy everything through docker containers:
 - Set appropriate return code.
 - Print usable logs to STDOUT
 - Handle TERM/INT/HUP signals.
 - Write to user-customizable locations so users can mount those.
- Development environments are Linux and macOS.
- Emails are sent using [Mailgun](https://www.mailgun.com/) API.
- Scrapers cache and large files are stored on S3 Buckets at [Wasabi](https://www.wasabisys.com/). See our [S3 Cache Policy](https://github.com/openzim/zimfarm/wiki/S3-Cache-Policy).
- don't include external dependencies in the repo. Repo should only contain our code. Most products include a setup script that downloads/installs such dependencies.
- Databases to use MariaDB using [databases](https://pypi.org/project/databases/)+[armar[mysql]](https://pypi.org/project/ormar/) or [SQLAlchemy](https://pypi.org/project/SQLAlchemy/). We are moving away from [MongoDB](https://www.mongodb.com/) because of its high RAM usage, complexity to use in relatively-common aggregation scenarios, limited NoSQL need and lack of support for our [backup-tool](https://github.com/kiwix/borg-backup/). Temporary (not backed-up) DB to use SQLite.
- CI is done using Github Actions. Code coverage is watched by [codecov](https://about.codecov.io/).
- We use Continuous Deployment. [docker-publish-action](https://github.com/openzim/docker-publish-action) will build and push your image.

### Python

Backend and scrapers are written in Python.

- Python 3.6+. With the introduction of 3.10 and the removal of 3.6 from GH Actions's [`macos-11`](https://github.com/actions/virtual-environments/blob/main/images/macos/macos-11-Readme.md#python) runner, we'll probably start 3.8+ where we see fits.
- Web APIs written using [FastAPI](https://fastapi.tiangolo.com/). We are moving away from [Flask](https://flask.palletsprojects.com/en/2.0.x/) to save manually maintaining [OpenAPI spec](https://spec.openapis.org/oas/v3.1.0) and benefit from perf. improvements, websockets and simpler testing.
- API access restrictions code should be permission-based, not role-based. Roles can wrap permissions though.
- HTTP communications using [requests](https://pypi.org/project/requests/). Keeping an eye on [httpx](https://www.python-httpx.org/).
- Coding style:
	- [black](https://pypi.org/project/black/), [isort](https://pypi.org/project/isort/), [Flake8](https://pypi.org/project/flake8/) are mandatory.
	- type hints and docstring unless obvious.
	- concise, useful docstrings ([PEP257](https://www.python.org/dev/peps/pep-0257/)): Short summary of block on first line, details on subsequent ones if necessary. Don't duplicate signature (already done via type hints).
	- comments on unexpected behaviors
	- 4 spaces, no-tab indentation.
- Tests written with [pytest](https://pypi.org/project/pytest/). Coverage policy depends on projects. Scrapers are usually not unit-tested but can have full ZIM-creation runs in the CI. APIs and libs should be tested as much as possible.

### Frontend

Frontend API consumers are built with Vue.js.

- [VueJS](https://v3.vuejs.org/) 3, [Vue Router](https://next.router.vuejs.org) 4, [Vuex](https://next.vuex.vuejs.org/) 4 and [axios](https://axios-http.com/) for HTTP communications.
- [Bootstrap](https://getbootstrap.com/) 5 for UI. [FontAwesome]() (via [vue-fontawesome](https://github.com/FortAwesome/vue-fontawesome/)) for icons.
- [Vuejs Coding Style](https://v3.vuejs.org//style-guide/), 2 spaces, no-tab indentation (idem for HTML and CSS).
- Public websites should be hooked to [stats.kiwix.org](https://stats.kiwix.org) via [vue-matomo](http://vuejscomponent.com/vue-matomo).
- Docker image:
 - small, alpine-based nginx serving the static build of the project (using an intermediate builder)
 - constants such as API URL should be passed via environment variables: entrypoint to write it to a JSON file read by the App.
- We are yet to do unit-tests for frontends. Want to suggest a tool set?

**Note**: our experience with Vue.js is limited. Suggestions welcome!

---

Tool stack is not a religion. We follow long-term trends to gain efficiency and match real-world available skills. **Feel free to suggest different tools and workflows**.