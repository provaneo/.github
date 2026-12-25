## Provaneo

An audit trail for AI agent actions.

When an agent moves a file, sends a message or changes a setting, the tool it called
probably wrote a log line. That line says what the tool did. It does not say which agent
asked, who that agent was acting for, what it was allowed to do at that moment, or whether a
word of the record has been changed since.

Provaneo records the call instead of the consequence. Connect it to your agent, and it
writes a signed receipt for each tool call that goes through it. Anyone can check that
receipt offline, with no account.

### The repositories

| | |
| --- | --- |
| [provaneo-recorder](https://github.com/provaneo/provaneo-recorder) | Stands in the path of your agent's tool calls and writes the receipts. Start here. |
| [provaneo-receipt](https://github.com/provaneo/provaneo-receipt) | The `receipt/v1` format: the specification, the JSON schema, the conformance vectors, and the offline checker. |
| [provaneo-witness](https://github.com/provaneo/provaneo-witness) | Countersigns a tenant's checkpoints, so that a rewritten history stops matching the one that was witnessed. |

All three are Apache-2.0. The format is written so that an implementation never has to read
our code, and two implementations, one in Rust and one in JavaScript, agree byte for byte on
the published vectors.

### What a receipt does not do

A receipt proves what happened. It does not prove that what happened was a good idea.
Whether a call is allowed is your own policy, evaluated by you, and the receipt records what
your policy decided alongside what the tool actually returned, including the case where
those two disagree.

The name on a receipt is the one declared when the recorder was set up. It is not checked
against anything, and leaving it out records that nobody was named.

Signatures are evidence about a key, not about a person. That is why the witness exists: a
signature proves that nobody else altered a record, and says nothing about the one party it
cannot be used against, which is whoever holds the key.

### Elsewhere

[provaneo.com](https://provaneo.com) carries the worked example, a reader that checks a
receipt in the browser, and the incident reports.
