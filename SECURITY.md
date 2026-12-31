# Reporting a security or privacy problem

Thank you for looking. EF Mesh is run by volunteers, and we take reports seriously.

**Please report privately, not in a public issue.** On any EF Mesh repository, open the
**Security** tab and choose **Report a vulnerability** (GitHub private vulnerability reporting).
Only the maintainers see it.

Helpful to include: which repository and file, what you found, how to reproduce it, and what
someone could do with it. Privacy problems count too: for example, a way to learn where a
specific person is, to read a squad channel or private message, or to tie a radio to a person.

What happens next:
- We aim to answer within 7 days (sooner during the festival in June).
- We fix it in its own change, separate from feature work, and tell you when it ships.
- We credit you in the fix if you want; say how you'd like to be named.

Please don't test against other people's radios or the live EF Mesh server, and don't transmit
on the mesh to test. Our simulations (`efmesh/sim`, `efmesh/app` `sim/`) run with no radio at all.

Problems in Meshtastic itself (firmware, apps, protobufs) belong upstream:
https://github.com/meshtastic/firmware/security. Problems in Sonoran belong to its maintainers.
