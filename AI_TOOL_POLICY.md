# Inkdex AI Tool Use Policy

## Policy

Contributors may use whatever tools they would like to craft their contributions, but there must be a human in the loop. Contributors must read and review all LLM-generated code or documentation before they ask other project members to review it. The contributor is always the author and is fully accountable for their contributions. Contributors should be sufficiently confident that the contribution is high enough quality that asking for a review is a good use of scarce maintainer time, and they should be able to answer questions about their work during review.

All communication, on GitHub and any other Inkdex platform, **MUST** be written by humans. This includes pull request titles and descriptions, issues, comments, and reviews. Reviewing AI-generated text before posting it is not enough. Tools may be used to translate text you wrote yourself, as long as you include the original.

Commit messages are the only exception: tools may draft them, but contributors must review every message, and edit it where needed, before opening a pull request. They should be short, technical, and accurate, and follow the [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0) specification.

We expect that new contributors will be less confident in their contributions, and our guidance to them is to start with small contributions that they can fully understand to build confidence. We aspire to be a welcoming community that helps new contributors grow their expertise, but learning involves taking small steps, getting feedback, and iterating. Passing maintainer feedback to an LLM doesn’t help anyone grow, and does not sustain our community.

As a consequence of our position that the contributor proposing changes is fully accountable for their contributions, contributors aren't required to explicitly mention the use of any tools, AI or otherwise. If a contributor thinks there is value in highlighting tool use, they *may* do so in their pull request description, commit message, or using a commit message trailer like `Assisted-by: <tool>:<model>`. They **MUST NOT**, however, list any tool, AI or otherwise, as a co-author: only human contributors can be authors and take on the accountability that comes with it.

This policy includes, but is not limited to, the following kinds of contributions:
 - Code, usually in the form of a pull request
 - Design proposals
 - Issues or security vulnerabilities
 - Comments and feedback on pull requests

This policy only applies to work intended for Inkdex. What you do in your own fork or copy is entirely up to you. If you decide to contribute that work, make sure that all of it, including the existing commits, complies with this policy.

## Details

To ensure sufficient self review and understanding of the work, contributors must write PR descriptions themselves (if needed, using tools for translation). The description should explain the motivation, implementation approach, expected impact, and any open questions or uncertainties to the same extent as a contribution made without tool assistance.

An important implication of this policy is that it bans agents that take action in our digital spaces, such as the GitHub [@claude agent](https://github.com/claude/). Similarly, automated review tools that publish comments are not allowed. However, an opt-in review tool that **keeps a human in the loop** is acceptable under this policy, as long as that human writes the comments themselves. As another example, using an LLM to generate documentation, which a contributor manually reviews for correctness, edits, and then posts as a PR, is an approved use of tools under this policy.

AI tools must not be used to fix GitHub issues labelled good first issue. These issues are generally not urgent, and are intended to be learning opportunities for new contributors to get familiar with the codebase. Whether you are a newcomer or not, fully automating the process of fixing this issue squanders the learning opportunity and doesn’t add much value to the project. **Using AI tools to fix issues labelled as “good first issues” is forbidden**.

## Extractive Contributions

The reason for our “human-in-the-loop” contribution policy is that processing patches, PRs, and comments to Inkdex projects is not free – it takes a lot of maintainer time and energy to review those contributions! Sending the unreviewed output of an LLM to open source project maintainers extracts work from them in the form of design and code review, so we call this kind of contribution an “extractive contribution”.

Our **golden rule** is that a contribution should be worth more to the project than the time it takes to review it. These ideas are captured by this quote from the book [Working in Public](https://press.stripe.com/working-in-public) by Nadia Eghbal:

> “When attention is being appropriated, producers need to weigh the costs and benefits of the transaction. To assess whether the appropriation of attention is net-positive, it’s useful to distinguish between extractive and non-extractive contributions. Extractive contributions are those where the marginal cost of reviewing and merging that contribution is greater than the marginal benefit to the project’s producers. In the case of a code contribution, it might be a pull request that’s too complex or unwieldy to review, given the potential upside.”
> – Nadia Eghbal

Prior to the advent of LLMs, open source project maintainers would often review any and all changes sent to the project simply because posting a change for review was a sign of interest from a potential long-term contributor. While new tools enable more development, it shifts effort from the implementor to the reviewer, and our policy exists to ensure that we value and do not squander maintainer time.

## Handling Violations

Contributions and communication that don't comply with this policy may be ignored or closed, and may result in you being banned from the Inkdex organization.

If a maintainer judges that a contribution doesn’t comply with this policy, they can paste the following response to request changes:

> This contribution doesn't appear to comply with our policy on AI tool use, so we won't
> review it as is. Please see our policy for what is and isn't allowed:
> https://github.com/inkdex/.github/blob/master/AI_TOOL_POLICY.md

The best ways to make a change less extractive and more valuable are to reduce its size or complexity or to increase its usefulness to the community. These factors are impossible to weigh objectively, so the determination is left up to the maintainers of the project, i.e. those who are doing the work of sustaining the project.

If or when it becomes clear that a GitHub issue or PR is off-track and not moving in the right direction, maintainers should close it with an appropriate explanation.

If a contributor repeatedly fails to make their changes meaningfully less extractive, maintainers may ban them from the Inkdex organization.

## Copyright

Artificial intelligence systems raise many questions around copyright that have yet to be answered. Inkdex's policy on AI tools is that contributors are responsible for ensuring that they have the right to contribute code under the terms of our license, typically meaning that either they, their employer, or their collaborators hold the copyright. Using AI tools to regenerate copyrighted material does not remove the copyright, and contributors are responsible for ensuring that such material does not appear in their contributions. Contributions found to violate this policy will be removed just like any other offending contribution.

## Exceptions

While this policy captures the general rules on using AI tools in Inkdex, there are circumstances in which a more nuanced approach is needed. The Inkdex maintainers might grant exceptions explicitly, or implicitly allow practices to continue that don't fully align with the requirements described here.

Project maintainers who identify use cases for AI tools that don't fit this policy are encouraged to reach out to the Inkdex maintainers to seek clarification. The Inkdex maintainers will provide feedback and might suggest changes to the intended practices. In approving a practice, the Inkdex maintainers might choose to explicitly document an exception granted to a project, but might also communicate to the project that it'll allow the project's intended practices without further documentation.

## References

This policy is an adapted copy of the [Bytecode Alliance AI Tool Use Policy](https://github.com/bytecodealliance/governance/blob/2f2030ce081b1193ed13a10132020cf9697b4ebc/AI_TOOL_POLICY.md) (fetched 2026-12-23), licensed under the [Apache License 2.0](LICENSES/Apache-2.0.txt) with the [LLVM exception](LICENSES/LLVM-exception.txt), itself a lightly adapted copy of the [LLVM Project's AI Tool Use Policy](https://github.com/llvm/llvm-project/blob/347dc1321ed50578bb09da6fa10ccec581d8a2b6/llvm/docs/AIToolPolicy.md) (fetched 2026-04-21), licensed under the same license and exception, itself based on the [Fedora Council's Policy on AI-Assisted Contributions](https://communityblog.fedoraproject.org/council-policy-proposal-policy-on-ai-assisted-contributions/) (fetched 2025-10-01), licensed under the [Creative Commons Attribution 4.0 International License](LICENSES/CC-BY-4.0.txt). These links serve as attribution.
