# Contributing to Awesome AI Infrastructure

Thank you for helping build an architecture-first reference for AI infrastructure engineers.

## Scope

The catalog covers the engineering infrastructure behind AI systems: agent runtimes, durable execution, interoperability, isolated execution, model access and serving, compute, training, retrieval, storage, observability, evaluation, and governance.

We prefer concrete, reusable infrastructure over general AI applications, vendor directories, marketing-only pages, and collections of unrelated tools.

## Inclusion criteria

A proposed entry should:

1. Have a public, canonical upstream repository with accessible documentation and a clear purpose.
2. Make a meaningful contribution to an existing architectural layer, or justify a genuinely missing layer.
3. Be usable or technically inspectable; do not submit a placeholder, unpublished roadmap, or an archived project without explicitly justifying its historical relevance.
4. Describe the project's capabilities accurately and neutrally, without unverifiable performance or security claims.
5. Have its license or usage terms available upstream. Public source and open-source licensing are not synonymous. If licensing is unclear or restricted, note it in the PR.
6. Be distinct from existing entries. Prefer one canonical entry for each project, classified by its primary responsibility.

Project maintainers and vendors are welcome to contribute; disclose affiliation in the pull request. Inclusion is not endorsement, and no paid placement is offered.

## Adding an entry

1. Look for the project's canonical name and URL in the README.
2. Choose the most relevant section based on its primary architectural responsibility.
3. Confirm the upstream repository exists, is not archived, and documents the capability you describe.
4. Insert the entry alphabetically within that section, using the following format:

```markdown
- [Project name](https://github.com/owner/repository) - One factual sentence explaining what it does.
```

Avoid tracking parameters, promotional adjectives, star counts, screenshots of badges, duplicate links, or claims that cannot be independently checked.

If classification is disputed, explain the architectural boundary in the PR rather than duplicating the entry across sections. If adding a new top-level section, update the table of contents and architecture map.

## Pull request checklist

- [ ] Checked the canonical upstream URL and project status.
- [ ] Checked that the project is in the appropriate category.
- [ ] Verified the description against upstream documentation.
- [ ] Reviewed licensing or usage restrictions.
- [ ] Confirmed the entry does not duplicate another one.
- [ ] Disclosed any affiliation with the project.
- [ ] Explained significant changes to classifications or architecture.

## Updating and removing entries

Please open a pull request for moved repositories, broken links, archived projects, misleading descriptions, or significant changes in project scope. Include relevant upstream evidence.

The catalog is intentionally not a ranking or a recommendation to deploy a particular system. Compatibility, security posture, maintenance, license suitability, and cost must be evaluated for each workload.

## Contribution terms

By submitting a contribution, you agree to dedicate the original catalog text you contribute under [CC0 1.0 Universal](LICENSE), to the extent that you have the authority to do so. Do not submit copyrighted descriptions, proprietary source code, secrets, or confidential information.

Be respectful, substantive, and constructive in issues and pull requests.
