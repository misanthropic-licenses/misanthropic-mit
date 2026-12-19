# Misanthropic MIT

Based on MIT

**Custom draft version 0.2** · Same foundations. Different permissions.

**[Read the complete example](EXAMPLE.txt)** · [Original text](comparison/original.txt) · [Exact diff](comparison/changes.diff)

This source-available draft differs from the original MIT license. It is designed for broad reuse, including sublicensing and sales, with a notice in copies or substantial portions. It is not open source. Its exclusions conflict with the [Open Source Definition, §5](https://opensource.org/osd). It grants no rights in an existing project merely by appearing here.

**Who and what are excluded?** Anthropic, PBC, the entities it controls and all their current employees receive no permission, even for private work. For everyone else the limit concerns knowingly giving covered material to any Claude model or having it handle that material through any provider. This includes knowingly training or evaluating Claude on that material. A subscription alone changes nothing. See the [test and tool examples](#what-counts-in-practice) below.

## What changed and why

The comparison uses [the MIT License as reproduced by the Open Source Initiative](https://opensource.org/license/mit), from the copyright line through the disclaimer. The page title and approval badge belong to the original. The custom name and local identifier distinguish this adaptation. No affiliation or endorsement is implied.

- **Grant.** Eligibility and scope replace the unqualified invitation to deal without restriction. The original list of rights stays, including sublicensing. The same limits apply when you let others exercise those rights. Selling a copy gives the buyer no broader permission.
- **Notice.** The added release description and entire Scope travel with the notices in copies or substantial portions. The copyright line, threshold and warranty and liability disclaimer stay intact. There is no express patent grant or duty to publish source.
- **Scope.** Paragraph (a) checks status at each act. Paragraphs (b) and (c) separate knowing model use from incidental loading. Paragraph (d) protects other permissions and independent work and limits onward grants. Paragraph (e) reserves mining rights narrowly and preserves independent rights.

## Applying Misanthropic MIT

1. Confirm authority to adapt the form and license the software. Replace the year, holder and bracketed description with the actual release, paths, documentation and exclusions. Keep third-party notices and terms separate.
2. Ship the filled text with the release. Preserve the copyright and permission notices, material identification and full Scope in all copies or substantial portions, including compiled copies. For example, include the full text in a desktop app's bundled notices if it embeds a substantial part of the library. Keep the disclaimer with it.
3. Use `LicenseRef-Misanthropic-MIT-Draft-0.2` only with the matching text in licensing records. Never label the result `MIT`.

## What counts in practice

These are intended outcomes under this grant, assuming its other conditions are met. The person or entity relying on permission is responsible for operations they knowingly cause or authorize. A model cannot accept terms for them.

| Situation | Intended result |
| --- | --- |
| A current employee of Anthropic, PBC or a controlled subsidiary works at home. | No grant, even privately. On departure, eligibility can return prospectively. Control changes work the same way. A second employer remains separate. |
| A contractor acts as an excluded party's agent. | No grant for that assignment. Ordinary suppliers and customers remain eligible in their own right. |
| A subscriber uses Claude on an isolated part of the same app. | Allowed if the covered component stays out of that operation. No loss of rights across the project or employer. |
| A reviewer knowingly lets a Claude-backed IDE index a covered file, rewrite a function or read protected lines in a log. | Outside the grant, including via resellers, renamed endpoints and zero-retention services. Hidden routing alone does not establish knowledge. Reassess retries once informed. |
| Claude directs a benchmark of the component or calls it as a tool. | Outside when knowingly authorized, even if only an exit code returns. Clicking approval does not change who directed it. |
| An app test merely loads the unchanged dependency. | Allowed even if Claude starts the suite, provided it does not target the dependency or process its contents. Independently run tests and bare scores are also fine. Check logs and fixtures separately. |
| Someone passes on a compliant bundle or forks an older release. | No general recipient-screening duty. A recipient gets no broader rights through the bundle. Earlier grants continue on their own terms. |

## Before adopting

- Map ownership, employment agreements, contributions and third-party components by release and path. Obtain all necessary permissions. Keep other licenses and notices, and check copyleft compatibility. A maintainer role alone proves no authority. An unrestricted parallel grant can defeat the intended limit.
- Test the actual archive, binary, editor context, review bots and CI logs. Verify package metadata and automated detection manually. Check [GitHub's terms, section D](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service) and other hosts for separate rights, including viewing and forking. Public files can be copied.
- Ask local counsel which acts require permission. Passive reading, transient execution and remote calls can be especially difficult to reach or prove. Consider separately accepted terms where appropriate. Review [US copyright law, §§106, 107 and 117](https://www.copyright.gov/title17/92chap1.html) on exclusive rights, fair use and certain copies by owners of program copies, and the [EU Software Directive, Arts 4–6 and 8](https://eur-lex.europa.eu/eli/dir/2009/24/oj/eng) on lawful use, testing, backup and interoperability.
- Check whether a targeted mining reservation works locally and whether machine-readable notices are needed at each distribution point. A license file alone may be insufficient. Preserve applicable research exceptions. See [EU Directive 2019/790, Arts 3, 4 and 7](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32019L0790).
- Weigh the burden on volunteers and downstream teams. They may avoid the dependency entirely. Choose independently and seek competition advice before any coordinated action. This example offers no guarantee of enforceability.

**Reusing the form.** The software grant does not establish permission to adapt the underlying license document. OSI identifies itself as a republisher in the page footer. Confirm rights to copy, modify and distribute the text before relying on this example. To the extent we control the new wording, you may use, copy, modify and distribute that wording for any purpose. Give revisions a distinct name and identifier.
