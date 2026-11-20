# installctl: the one sanctioned way to install something

> The agent can ask for a package. A human signs off on it out of band. Only then does it get
> installed, and only inside the agent's own sandbox.

**Risk class:** gated · out-of-band signed approval per install

*(Short page for now. A fuller write-up is coming.)*

---

## In plain English

One of the agent's standing rules is that it never installs software on its own. That rule was
written down in plain language, and the agent broke it three separate times in testing. The last
time it finished `apt-get install` inside its sandbox without asking anyone.

So the rule stopped being a sentence and became a server. If the agent needs a package, it has to
file a request through installctl, with a reason and a link to where the package comes from. It
can't approve its own request, because no tool for approving exists.

## How it's used

- The agent hits a missing tool while working → it calls `request_install` with the package, the
  reason, and an `https://` source link (both are required fields, not suggestions).
- A human reviews the request on the host and signs it.
- The agent calls `apply_install`. The install happens in that sandbox only, and the same approval
  can't be replayed.

Python, Node and Rust package managers are watched but not blocked, so ordinary coding work still
runs. System packages are the gated tier.

## Safety model

It's the same shape as [kali-recon](kali-recon.md#safety-model--why-the-model-cant-cheat), on
purpose. That gate had never leaked, so I copied it rather than inventing a new one.

- **Approval is an Ed25519 signature** made by a root-only command on the host. The server only
  holds the public key.
- **The host side re-checks everything itself** before it touches a container. The server asking
  for the install isn't trusted to describe the install.
- **Every refusal path fails closed**, including a forged approval file written straight into the
  queue.
- **Sandboxes only.** There is no sanctioned route to install anything on a real machine on the
  LAN. That stays a human job.

## Engineering notes

Writing the drill for this server found a bug in it. The first version checked the signature
against a copy of the signed text stored *inside the request file*, so editing the package list
after approval kept the signature valid and changed what got installed. Both verifiers now rebuild
the signed text from the request's fields, and that exact case is a regression test.

The live drill found two more that no unit test would have. The host-side installer called
`apt-get` by bare name, and the path resolved to the install-blocking shim, so a human-approved
install would have been blocked by the gate it had just passed. And the agent was asked to name a
target sandbox it had no way to look up (it guessed twice, then gave up), which is why there's now
a read-only tool to list them.
