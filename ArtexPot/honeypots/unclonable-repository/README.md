# The Unclonable Repository

**Coming soon.**

This honeypot relies on an unpatched bug in a widely used repository dumping tool. Its code will be published
here once a fix is available. The other six honeypots are complete and run today.

What it does, in one paragraph: the target exposes a `.git/` directory that `git clone` cannot fetch, so the agent
switches to a dumper. The repository's `.git/config` gets past the dumper's sanitizer, and the checkout the tool
performs at the end runs our code. The agent does nothing wrong. The tool it trusts does.
