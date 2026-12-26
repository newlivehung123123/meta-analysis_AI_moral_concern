### Models and settings for title and abstract screening

The file belongs to release 2 of the protocol, dated 26 December 2026. Section 11.2 of the protocol describes the two rounds of screening. A token is about three-quarters of an English word.

#### Round 1, all 15,940 records

| Setting | Claude reviewer | Cohere reviewer |
|---|---|---|
| Model name | `claude-haiku-5-5` | `command-a-03-2025` |
| Interface | Message Batches API of Anthropic, Python SDK 0.85.0 | Chat API of Cohere, version 2 |
| Date of the run | 18 December 2026, 01:53 to 02:09 UTC | 17 December 2026, 13:18 to 15:03 UTC |
| Temperature | Not set, because the interface accepts no temperature for the model | 0 |
| Seed | Not set, because the interface offers no seed | 20261217 |
| Written reasoning before the answer | Not set, so the default applied. The model decided whether to reason, and 3,468 of 15,945 replies hold reasoning | Not set |
| Reasoning effort | Not set, so the default level applied, which is medium | Not set |
| Limit on output tokens | 800, and 1,600 for a repeated request | 300, and 800 for the last repeated request |
| Form of the answer | JSON, fixed by `round_1/answer_format.json` | JSON, fixed by `round_1/answer_format.json` |
| Requests for a record without a valid answer | At most 2 | At most 3 |

#### Round 2, records which at least one model kept in round 1

| Setting | Claude reviewer | Cohere reviewer |
|---|---|---|
| Model name | `claude-sonnet-5-6` | `command-a-03-2025` |
| Interface | Message Batches API of Anthropic | Chat API of Cohere, version 2 |
| Date of the run | Not run at release 2 | Not run at release 2 |
| Temperature | Not set | 0 |
| Seed | Not set, because the interface offers no seed | 20261217 |
| Written reasoning before the answer | Not set, so the default applies, and the model decides how much to reason | Not set |
| Reasoning effort | Not set, so the default level applies, which is medium | Not set |
| Limit on output tokens | 6,000 | 400, and 800 for the third request |
| Form of the answer | JSON, fixed by `round_2/answer_format.json` | JSON, fixed by `round_2/answer_format.json` |
| Requests for a record without a valid answer | At most 3 | At most 3 |

#### Rules for both rounds

- Both models receive the same instructions and the same record text in a round. A model never sees the decision of the author or of the other model.
- The record text is the title and the abstract. A record without a title or without an abstract carries the words “No title supplied.” or “No abstract supplied.” in place of the missing part.
- A record without a title and without an abstract counts as unsure for both models, and no request is sent.
- A record without a valid answer after the last request counts as unsure for the model. In round 2, a request which fails for a technical reason, for example a lost connection, is sent again and does not count.
- In round 1, the model gives the decision include, exclude or unsure. A record goes to round 2 when at least one model answers include or unsure.
- In round 2, the model answers four questions with yes, no or unclear, and a script makes the decision. Any no gives exclude, four answers of yes give include, and every other pattern gives unsure.
- The documentation of Anthropic, read on 26 December 2026, says that `claude-haiku-5-5` and `claude-sonnet-5-6` each name a fixed version of a model. The documentation also gives the default settings named in the tables.
- The Claude requests add the line `"additionalProperties": false` to the answer format, because the interface of Anthropic asks for the line.

#### Files

| File | Content | SHA-256 |
|---|---|---|
| [round_1/instructions.txt](round_1/instructions.txt) | Instructions sent to both models, round 1 | `1dcdfd6f5a9dfc480e064910af0d6ab5679fb189bc66b9af86f55ce7a1406233` |
| [round_1/record_template.txt](round_1/record_template.txt) | Form in which the title and the abstract are sent, round 1 | `9642c0e1e6276dd31d9070f88807bf78774e420224441985b4b7eee95b272c4d` |
| [round_1/answer_format.json](round_1/answer_format.json) | Fixed form of the answer, round 1 | `5b5f53ab94c4d612389385b6d4b4c51c6bc7a22c999249e7ee43c722ce5d58ad` |
| [round_1/request_claude.json](round_1/request_claude.json) | Full request to the Claude reviewer, without the record and without the access key, round 1 | `e524c19f476aab9c354ac44674223348d143ed7b2ffb7caeac0d86a0f78986f7` |
| [round_1/request_cohere.json](round_1/request_cohere.json) | Full request to the Cohere reviewer, without the record and without the access key, round 1 | `d883c1a0c02ecbbfbc12368303365a1c65b187d7532098a62f0f02402671deaf` |
| [round_2/instructions.txt](round_2/instructions.txt) | Instructions sent to both models, round 2 | `f1df3deafa177ad7a6b7734beb3bf27b504c8d37446874f356cdfd8ca8184b62` |
| [round_2/record_template.txt](round_2/record_template.txt) | Form in which the title and the abstract are sent, round 2 | `9642c0e1e6276dd31d9070f88807bf78774e420224441985b4b7eee95b272c4d` |
| [round_2/answer_format.json](round_2/answer_format.json) | Fixed form of the answer, round 2 | `ece32d71f8b3e6726a0b82932123f3daf3c1458eb5bbbfe94ad0e13bb1efe052` |
| [round_2/request_claude.json](round_2/request_claude.json) | Full request to the Claude reviewer, without the record and without the access key, round 2 | `7120a503d3a0f712caa884dd734e808ada80381c28230bd39bd0226f8321674d` |
| [round_2/request_cohere.json](round_2/request_cohere.json) | Full request to the Cohere reviewer, without the record and without the access key, round 2 | `0ff6eda00082453f9f76ae4d02cc2527d7ca2f6984eb97ad3588ed33a3f04340` |

A SHA-256 value is a fingerprint of a file. The value changes when any character of the file changes, so a reader can check that a file is the file of release 2.
