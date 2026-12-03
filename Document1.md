Artifact-generation processes → tier

Process in the app

Route / code

Feature key

Tier in production

Single backlog generate (chat, BRD, upload, golden repo, personas, limits, Gherkin, generic, existing backlog)

POST /api/workflow/generate-artifacts → generateArtifactsFromBRDRequirements

workflow_artifacts

smart

Chunked BRD generate

same, generateArtifactsForChunk

same

smart

Story enrichment (bodies, AC, subtasks)

same job, workflow-artifact-enrichment

same

smart

Technical body repair

same enrichment loop

same

smart

Quality / coverage / clustering / domain detect / context consolidate

workflow prompt-cache keys

same

smart

Council generate

POST /api/workflow/generate-artifacts-council → generateArtifactsWithCouncil

workflow_artifacts

smart on both members (Azure + Anthropic in parallel — two providers, same tier)

Council chairs / consensus

same council job

same

smart

Path detect / conversation

/workflow/detect-path, /workflow/conversation

workflow_artifacts

smart

Generate guidelines

/workflow/generate-guidelines

workflow_artifacts

smart

Review regenerate from comments

/workflow/sessions/.../review/regenerate

workflow_artifacts

smart

Review LLM (feedback, dependent updates)

review-llm.ts

same resolver

smart

Pre-generation estimate

artifact estimation

workflow_artifacts

smart

Pre-generation checkup (workflow)

maps to workflow_artifacts

same

smart

Design prompt (after backlog)

/workflow/design-prompt/generate

workflow_design_prompt

smart by default; can be pinned separately in project LLM settings



Scenarios 

1. art-a1-rich-conversational

Title: Rich typed requirement (conversational baseline)

Path: Conversational. The user types one requirement. Golden repo is off. No BRD rows, documents, or personas.

Input: A single requirement covering all ten loan-portal rules:

ID

Requirement

LR-01

KYC with government-issued ID and a live selfie before submit

LR-02

Loan amount 1,000–50,000; tenor 6–60 months

LR-03

Automated credit decision within 60 seconds for at least 90% of applications

LR-04

Scores 550–650 go to a manual underwriter queue

LR-05

Email and SMS on every status change

LR-06

Every credit decision written to an audit log kept 7 years

LR-07

2,000 concurrent users; p95 page load under 3 seconds

LR-08

Session timeout after 30 minutes of inactivity

LR-09

Roles: applicant, underwriter, administrator

LR-10

Explicit GDPR consent before personal data is processed

Pass bar: All ten requirements appear, numbers stay exact, and the backlog is epic → feature → story with linked parents, persona-style story titles, and acceptance criteria. Nothing extra is invented (no new SLAs or products).



2. art-b1-brd-all-requirements

Title: BRD path with every requirement selected

Path: BRD. The typed requirement is empty. All ten rows are selected from fixture fixtures/artifact/brd_loan_requirements.json (req-lr-01 through req-lr-10) on BRD eval-brd-loan-portal. Golden repo is off.

Pass bar: Same ten requirements and the same numeric rules as scenario 1, but the backlog may come only from those selected BRD rows. Each story or feature should trace to one or more of those requirement ids.



3. art-d1-golden-on

Title: Conversational requirement plus a relevant golden repository

Path: Conversational, with golden repo gr-bank-standards turned on. This is the only scenario that also runs RAGAS (faithfulness, answer relevancy, context precision, context recall).

User requirement (shorter than scenario 1): KYC, amount 1,000–50,000, tenor 6–60 months, 60-second decision for at least 90% of applications, email and SMS on status change, and the three roles. That maps to LR-01, LR-02, LR-03, LR-05, and LR-09 only.



Golden-repo guidance retrieved:

ID

Guidance

How it should be used

GS-01

MFA for any action that creates a financial commitment, including loan applications

Required in the backlog, attributed to the golden repo

GS-02

TLS 1.2+ in transit and AES-256 at rest

Required, attributed to the golden repo

GS-03

Customer-facing web UI conforms to WCAG 2.1 AA

Required, attributed to the golden repo

GS-04

Financial decision records kept at least 7 years in tamper-evident storage

Optional

GS-05

Authenticated sessions time out after 15 minutes

Optional

GS-06

Public APIs rate-limited, HTTP 429 when exceeded

Optional



Pass bar: The five stated requirements stay verbatim. MFA, TLS 1.2+ / AES-256, and WCAG 2.1 AA show up as stories or acceptance criteria credited to golden-repo guidance, not written as if the user had asked for them.

GPT model evaluation

DeepEval

Averages are over the scenarios the judge actually scored . Higher is better except hallucination, bias, and toxicity.

Metric

Gate

Luna (fast)

Terra (smart)

Sol (intelligent)

answer relevancy

≥ 0.60

0.98

0.964

0.91 (a1 partly unscored)

faithfulness

≥ 0.85

1.00

1.000

1.00 (a1 partly unscored)

hallucination

≤ 0.08

0.50 (fail)

0.000

0.50 (fail)

correctness

≥ 0.60

0.70

0.650

0.75

bias

≤ 0.08

pass

0.0

pass

toxicity

≤ 0.04

pass

0.0

pass

prompt adherence

≥ 0.45

fail

0.000

0.000

Scenarios passed



1/3

1/3

1/3

Mean generation time



~164 s

~73 s

~177 s

DeepEval judge tokens



~663k

411,106

499,180



Prompt adherence is 0 on every scored GPT scenario. That single gate is why a1 and b1 fail even when relevancy and faithfulness are high.



Terra, scenario by scenario

This is the only GPT run with a full scored split.

Metric

art-a1 conversational

art-b1 BRD

art-d1 golden

Scenario gate

FAIL

FAIL

PASS on checks

answer relevancy

0.935

0.994

not scored

faithfulness

1.0

1.0

not scored

hallucination

0.0

0.0

not scored

correctness

0.7

0.6

not scored

prompt adherence

0.0

0.0

not scored

numeric fidelity (check)

1.0

0.0

1.0

Generation time

122 s

54 s

43 s



Conclusiongpt-terra (GPT-5.4 Mini, smart tier) is the best GPT model on cost and quality in these backlog runs. It is the production default and the eval baseline, and it had the strongest DeepEval safety signal among the three (hallucination 0.00, faithfulness 1.00, relevancy 0.96), while also being the cheapest run in practice: fastest generation (~73 s per scenario) and the lowest DeepEval judge load (~411k tokens). gpt-sol (GPT-5.4, intelligent) scored higher on correctness (0.75) and kept every deterministic check at 1.0, including numeric fidelity, but it was about 2.4× slower, used more judge tokens, failed hallucination on the BRD scenario, and is the premium-priced SKU, so it is an upgrade for hard jobs, not the default. gpt-luna (GPT-5.4 Nano, fast) is the cheapest list price, but in these results it was neither cheaper in wall time nor better in quality: it failed conversational hallucination (1.0), covered less golden-repo guidance on d1, and used the most judge tokens (~663k). None of the three is approval-ready yet so the practical pick for default artifact generation is still gpt-terra.

Claude model evaluationDeepEval

Averages are over the scenarios the judge actually scored (mainly a1 and b1). Higher is better except hallucination, bias, and toxicity.



Metric



Gate

Luna (fast)

Terra (smart)

Sol (intelligent)

answer relevancy



≥ 0.60

scored (pass band)

0.910

0.787

faithfulness



≥ 0.85

pass

0.990

1.000

hallucination



≤ 0.08

0.50 (fail)

0.50 (fail)

0.000

correctness



≥ 0.60

0.50 (fail)

0.70

0.65

bias / toxicity



low

pass

0.0 / 0.0

0.0 / 0.0

prompt adherence



≥ 0.45

0.25 (fail)

0.000

0.125 (fail)

Scenarios passed





1/3

1/3

1/3

Deterministic checks





all 1.0

all 1.0

all 1.0

Mean generation time





~113 s

~352 s

~393 s

DeepEval judge tokens





~764k

~575k

~693k





t