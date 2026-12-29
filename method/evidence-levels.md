# Evidence levels

Every source card in [`references/`](../references/README.md) carries one evidence level. The level
says how much weight a claim built on that source can bear. It grades the *kind* of source, not
whether we agree with it.

| Level | Type | Examples |
|---|---|---|
| A | Standard or government body | NIST, ISO |
| B | Peer-reviewed paper | USENIX Security, IEEE S&P, ACM CCS, NDSS |
| C | Preprint, thesis or open benchmark | arXiv, master's thesis, open benchmark suite |
| D | Community framework or industry report with data | OWASP, CSA, MITRE, CoSAI, engineering blogs with numbers |
| E | Opinion, marketing, social media | vendor pages, LinkedIn posts |

## How to apply the levels

- **Grade the source, then the claim.** A level-D engineering blog can carry a level-E number:
  self-reported vendor results such as "MTTR -90%" are treated as level E until someone reproduces
  them independently. Say so in the card's *Limitations*.
- **Peer review must be confirmed.** An arXiv paper is level C even if it says "accepted at"; move
  it to B only after checking the venue's proceedings.
- **Level E never supports a claim.** E cards exist to record what circulates in the market and why
  it is not used.
- **Unverified cards never support a claim**, whatever their nominal level (see
  [research protocol](research-protocol.md)).
- **Prefer the strongest available level.** When a synthesis page states a recommendation, link the
  highest-level card that supports it; add lower-level cards as practitioner illustration.
- **Show disagreement.** When sources at similar levels disagree, the synthesis page says so instead
  of picking one silently.

## How synthesis pages show strength

When a claim rests only on level C or D sources, mark it in the text, for example: "Elastic reports
(level D, self-reported) that ...". Recommendations backed by A or B sources can be stated plainly
with the link.
