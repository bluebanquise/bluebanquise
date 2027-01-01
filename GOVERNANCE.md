# BlueBanquise Governance

This document describes how the BlueBanquise project is run and how decisions are made.
It is intentionally short, and will grow with the project.

## Mission

BlueBanquise is a free and open source stack to deploy and manage clusters of hosts.
The project aims to remain:

* **Open**: developed in public, under open source licenses, usable by anyone for any purpose.
* **Generic**: adaptable to any kind of cluster (HPC, AI, enterprise, education, etc.),
  not tied to a specific use case.
* **Vendor neutral**: independent of any hardware vendor, integrator or service provider.
* **Simple**: easy to understand, install and maintain, even for small teams.

Every decision about the project should serve this mission.

## Roles

### Users

Anyone who uses BlueBanquise. Users are encouraged to report issues, ask questions,
and share feedback.

### Contributors

Anyone who contributes to the project: code, documentation, tests, bug reports,
reviews, or help to other users. No formal membership is required.

### Maintainers

Maintainers review and merge contributions, and take care of the project's day-to-day health.
They are listed in the [MAINTAINERS](#current-maintainers) section below.

New maintainers are proposed by an existing maintainer, based on a sustained record of
quality contributions, and approved by the Project Lead.

A maintainer may step down at any time. A maintainer inactive for more than one year may
be moved to an "emeritus" status, with thanks for their work.

### Project Lead

The Project Lead is the founder of BlueBanquise. The Project Lead:

* sets the technical direction of the project,
* has the final say when consensus cannot be reached,
* approves new maintainers,
* is responsible for the project's name, logo and infrastructure (website, repositories,
  package repositories).

The Project Lead may appoint a successor. If the Project Lead steps down without appointing
one, the maintainers choose a new Project Lead by majority vote.

## Decision making

Most decisions are made through **lazy consensus**: a proposal (issue or pull request) is
accepted if no maintainer objects within a reasonable time.

Significant changes (data model changes, breaking changes, new collections, changes to this
document) should be discussed in a public issue before implementation.

When consensus cannot be reached, the Project Lead decides.

Technical decisions are made on technical merit only, in the interest of all users of the
stack.

## Companies and sponsors

Companies and organizations are welcome to use, contribute to, and sponsor BlueBanquise.
To protect the independence of the project:

* Financial support, sponsorship or membership **does not grant any decision power** over
  the code, the roadmap, or the project's name.
* Sponsors may share needs and propose roadmap items, like any other user.
  These proposals follow the normal decision process.
* When maintainers vote, the maintainers employed by a single organization together
  count for at most 25% of the votes, whatever their number.
* Once the project has 5 or more maintainers, no single organization may employ more
  than 25% of them.
* Features specific to one organization are welcome only if they stay optional and do not
  reduce the generic nature of the stack.

## Contributions and licensing

BlueBanquise code is distributed under the MIT license. The documentation is distributed
under the license stated in the repository.

Contributors keep the copyright of their contributions. **No copyright assignment and no
Contributor License Agreement (CLA) is required.**

Contributions are accepted under the [Developer Certificate of Origin (DCO)](https://developercertificate.org/):
each commit must be signed off (`git commit -s`), certifying that the contributor has the
right to submit it under the project's license.

## Name and logo

The "BlueBanquise" name and logo are held by the Project Lead, on behalf of the project,
to ensure that they always designate the official, independent stack.

Anyone may use the name to refer to the project, to state that a product or service uses
or supports BlueBanquise, or in community events and documentation. Using the name or logo
in a way that suggests an official endorsement, or for a modified version distributed as
"BlueBanquise", requires the Project Lead's permission.

## Changes to this document

Changes to this document are proposed through a public pull request, left open for at least
two weeks for discussion, and require the Project Lead's approval.

## Current maintainers

| Name | GitHub | Role | Affiliation |
|------|--------|------|-------------|
| oxedions | [@oxedions](https://github.com/oxedions) | Project Lead | Independent |
| santos-lucas | [@santos-lucas](https://github.com/santos-lucas) | Maintainer | [Sesterce](https://www.sesterce.com/) |

## Contact

Questions about governance can be asked in a public GitHub issue, or privately to the
Project Lead.
