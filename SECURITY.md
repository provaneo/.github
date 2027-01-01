# Reporting a security problem

Write to **hello@provaneo.com**. You do not need an account with us, and you do not need to have worked out the impact before you write. A rough report of something that looks wrong is worth more to us than a polished one that arrives a month later.

Our published commitments, and the systems they are made about, are at [provaneo.com/legal/disclosure](https://provaneo.com/legal/disclosure/). That page is the one place they are written down and this file restates none of them, so the two cannot drift apart. Read it before you report, and read its scope: it names the systems it speaks for, and a report about the code in these repositories may fall outside it.

That is not a reason to keep quiet. It means the answer you are owed in writing is whatever that page says, and this file is promising you nothing on top of it.

The address above is published at [provaneo.com/.well-known/security.txt](https://provaneo.com/.well-known/security.txt), which is where it is authoritative. If this file and that file ever disagree, that one is right.

This file is the reporting route for every repository in this organisation:

- [provaneo-recorder](https://github.com/provaneo/provaneo-recorder)
- [provaneo-receipt](https://github.com/provaneo/provaneo-receipt)
- [provaneo-witness](https://github.com/provaneo/provaneo-witness)

## What we most want to hear about

This product exists so that a record of what an agent did can be checked by somebody who does not trust us. Anything that weakens that is the most serious thing you can find here:

- A receipt that has been altered and still passes the checker.
- A chain with a gap, a reordering or a replaced entry that the checker reports as sound.
- A signature that verifies under a key that did not make it, or canonical bytes that two correct implementations disagree about.
- A witnessed checkpoint that still matches a history that was rewritten after it.
- Anything the recorder writes into a receipt that the person who set it up did not ask for, in particular the content of a tool call's arguments.
- A way to make the recorder refuse, delay or alter a call when it is configured as a tap, which is the one thing a tap promises it cannot do.

## What is already written down, and is not a vulnerability

These are stated limits rather than defects, so a report of one is likely to come back pointing here. We would still rather read it than not.

- **A receipt proves what happened, not that it was a good idea.** Whether a call should have been allowed is your own policy, evaluated by you.
- **The name on a receipt is declared when the recorder is set up and is checked against nothing.** It says who the setup claimed was responsible.
- **An agent's identity in a receipt is the client's own declaration.** It shows what identified itself at the other end of the pipe, never proof of which program ran.
- **A signature is evidence about a key, not about a person**, and it says nothing against whoever holds that key. The witness exists because of that.
- **Withdrawing an agent's access is best effort and reaches connected systems only.**
- **A receipt that never reached the chain leaves no gap to find.** Anchoring is what would close that, and the documentation says where it stands.

## Which version

Report against the latest release of the repository concerned. Fixes go into a new release rather than into the published archives of an old one, because those archives are checksummed and signed where they stand and we do not rewrite them.

## How to reach us safely

If a report should not travel in plain mail, say so in a first message with no detail in it and we will arrange another way. Please do not open a public issue for something that would let a reader attack somebody else's records before there is a fix, and please do not test against anybody's installation but your own.
