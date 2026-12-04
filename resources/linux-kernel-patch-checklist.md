---
title: Linux Kernel Patch Submission Checklist
description: A practical pre-submission checklist for sending Linux kernel and device-driver patches upstream – tree selection, checkpatch, maintainers, tags, versioned series and review etiquette.
---

# Linux Kernel Patch Submission Checklist

A practical checklist our Linux team runs through before sending a patch or patch series to a kernel mailing list. It complements, and does not replace, the official [Submitting patches guide](https://docs.kernel.org/process/submitting-patches.html) and the [kernel development process documentation](https://docs.kernel.org/process/index.html).

Why bother upstreaming at all? We cover the business case in [why upstreaming embedded Linux work pays off](https://mpiricsoftware.com/embedded-linux-upstreaming/).

Hardening the kernel you ship? See our companion [Linux kernel hardening checklist](https://mpiricsoftware.com/linux-kernel-hardening-checklist/) – Kconfig options, boot parameters, sysctls and CI verification.

---

## 1. Base your work on the right tree

- [ ] Find the subsystem in `MAINTAINERS` and use the tree listed on its `T:` line, not just Linus's tree.
- [ ] Rebase onto the latest branch of that tree (or `linux-next` for cross-subsystem work) right before sending.
- [ ] Check the mailing list archive at [lore.kernel.org](https://lore.kernel.org/) – someone may already be working on the same change.

## 2. One logical change per patch

- [ ] Each patch does exactly one thing (refactor, fix, or feature – not all three).
- [ ] Every patch in a series builds and boots on its own, so `git bisect` keeps working.
- [ ] Pure code moves and whitespace changes are in separate patches from functional changes.

## 3. Build and static checks

- [ ] `scripts/checkpatch.pl --strict` on every patch – fix or consciously justify each warning.
- [ ] Build with extra warnings: `make W=1` for the files you touched.
- [ ] Run sparse: `make C=1` (or `C=2` to force-check all files).
- [ ] Build-test at least `allmodconfig` and the architectures your driver supports (cross-compile if needed).
- [ ] Device tree bindings changed? Run `make dt_binding_check` and `make dtbs_check`.
- [ ] Kernel-doc comments for new exported functions; `scripts/kernel-doc -none` reports no errors.

## 4. Write a commit message reviewers can act on

- [ ] Subject follows the subsystem's prefix style – check `git log --oneline -- <path>` (e.g. `net: phy: ...`, `iio: adc: ...`).
- [ ] Subject in imperative mood ("Add", "Fix", not "Added"/"Fixes").
- [ ] Body explains **why** the change is needed and what problem it solves, not only what the diff does.
- [ ] Bug fix? Add a `Fixes: <12-char sha> ("original subject")` tag.
- [ ] Fix needed in stable kernels? Add `Cc: stable@vger.kernel.org`.
- [ ] `Signed-off-by:` line from every author (Developer Certificate of Origin) – `git commit -s`.

## 5. Find the right recipients

- [ ] Run `scripts/get_maintainer.pl` on the patch files – send To: maintainers, Cc: reviewers and the listed mailing lists.
- [ ] Don't Cc everyone in `git log`; stick to the output plus anyone who discussed the issue.

## 6. Format and send the series

- [ ] Multi-patch series gets a cover letter: `git format-patch --cover-letter -o out/ <base>..`.
- [ ] Resends use a version number: `git format-patch -v2 ...` → `[PATCH v2 0/3]`.
- [ ] Per-version changelog goes **below the `---` line** so it is not committed.
- [ ] Send plain text only – `git send-email` or [b4](https://b4.docs.kernel.org/) (`b4 prep` / `b4 send`). No attachments, no HTML, no corporate disclaimers.
- [ ] Send the series to yourself first and apply it with `git am` / `b4 am` to prove it applies cleanly.

## 7. During review

- [ ] Reply inline, below the quoted text, trimming what you don't answer.
- [ ] Wait for feedback before resending – typically at least a week unless a maintainer asks sooner.
- [ ] Carry `Reviewed-by:`, `Acked-by:` and `Tested-by:` tags into the next version only for patches that didn't materially change.
- [ ] Be aware of the merge window: many maintainers don't pick up new features while it is open.

## 8. After it lands

- [ ] Note the upstream commit IDs and drop the out-of-tree copies from your BSP.
- [ ] Keep watching the list for regression reports against your code – maintainership doesn't end at merge.

---

Long-term ownership of upstream code is a topic of its own – see our notes on [driver upstreaming and long-term maintainability](https://mpiricsoftware.com/upstreaming-and-long-term-maintainability/).

*Maintained by the Linux engineering team at [Mpiric Software](https://mpiricsoftware.com/). Spotted an error? Open an issue or pull request on [GitHub](https://github.com/mpiricsoftware/mpiricsoftware).*
