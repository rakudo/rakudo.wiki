This is a list of past and present use of Rakudo in 'real-world' situations. Feel free to add your own projects together with a short explanation of what did (or did not) work out for you.

---

### Gerdr's Ufo Clone
* __Description:__ module build automation
* __Author:__ [gerdr](https://github.com/gerdr)
* __Link:__ https://gist.github.com/gerdr/2891292
* __Status:__ DEAD

Killed by startup time due to slow parsing stage.

---

### Hexe
* __Description:__ XMPP chatbot written in Perl 6
* **Author:** [hoelzro](https://github.com/hoelzro)
* **Link:** https://github.com/hoelzro/hexe
* **Status:** STALLED

Due to my lack of interest in writing an XMPP client library for Perl 6 (at least for the time being), I use `AnyEvent::XMPP` in a helper child process to perform the actual XMPP communication.  Development is stalled due to lack of interest at the moment as well as a bug revolving around role punning, which makes developing plugins very painful.

---

### M42 Toolchain
* __Description:__ m0-inspired VM
* **Author:** [gerdr](https://github.com/gerdr)
* **Link:** https://github.com/gerdr/m42
* **Status:** ONGOING

Runtime performance is 'good enough' right now, but there are [issues with precompilation](https://rt.perl.org/rt3/Public/Bug/Display.html?id=117117). See [my take on Rakudo's production-readiness](https://gist.github.com/gerdr/5107342) based on this experience.
