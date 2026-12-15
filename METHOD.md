# How the work was done

The method is the part worth examining, and it can be stated without describing any implementation.
Each rule below exists because its absence produced a specific, expensive failure during development.
Each is now enforced by a test, not by intention.

---

## Evidence decides, not inference

- **A finding is only a finding if the request that proves it was executed.** A keyword match proves a
  string exists. It does not prove the code runs, or that anything reaches it.
- **The deterministic engine alone decides whether a weakness exists.** The language model reasons
  *about* evidence the engine produced and never produces a verdict. This follows from measurement, not
  taste: models score near zero on authorisation reasoning while scoring well on injection classes, so
  the one class where a model is useless is precisely the class that pays.
- **Severity follows what was disclosed:** the sensitivity of the data, whether the action was read or
  write, and whether the identifier was reachable at scale. Never the ingenuity of the method.
- **Precise vocabulary.** An observation is not a hypothesis, a hypothesis is not a potential
  vulnerability, and a potential vulnerability is not a proven weakness. Collapsing those steps invites
  a reader to assume proof that does not exist.

## Absence of evidence is not evidence of absence

- **A failed precondition reports NOT TESTED.** It never reports a clean result. Telling a
  client their authorisation is sound on the strength of a test that never ran is the most damaging
  thing a platform of this kind can do.
- **Controls must be able to fail.** Every guard is tested against the exact defect it exists to
  catch, because a guard that cannot fail is worth nothing. A guard that fires on a run which
  demonstrably worked is equally worthless, since it teaches the reader to ignore it.
- **A finding that disappeared because the target disappeared is not remediated.** If a run lost its
  target or skipped a check, the result is *not re-observed*, not *resolved*.
- **Nothing is called fixed.** An external tester cannot see a patch. The strongest honest claim
  is that a weakness was not rediscovered using the original method and a stated set of variants.

## A declared gap is a receipt, not a result

Being able to report NOT TESTED is the floor, not the goal. A gap that is reported honestly has
still not been closed, and a report full of them is a record of work that did not happen. The
question worth asking of each one is not whether it was stated, but why it arose.

Sorted by cause, they fall into three kinds, and only one of them is about the target:

- **A missing input.** A second account, a privileged and an unprivileged identity, an object the
  tester legitimately owns, a way to recognise a successful action. These are the large majority.
  They are not facts about the client's security at all: they are facts about how the assessment
  was set up, and they belong to the tester to supply.
- **A limitation of the check.** The question was answerable and the method did not answer it.
  That is a defect to fix, not a caveat to print.
- **A property of the target.** A header the server does not implement, a protection that inspects
  the content of a request rather than its shape, a documented interface that does not exist. These
  are the only ones that are genuinely about the engagement, and they are stated and left.

The consequence is that readiness is now settled **before** an assessment begins rather than
reported after it. Each check states what it needs, whether that need is met, and precisely what
would meet it. An assessment that cannot answer a question is a decision to be taken knowingly at
the start, not a discovery at the end.

The cost of not doing this is measurable. Two full assessments of one target reported the same
whole class of authorisation testing as NOT TESTED because a single piece of setup had not been
supplied. Nothing errored, nothing failed, and every other part of the configuration was correct.
Both runs simply could not do the thing they had been launched to do, and nobody learned that until
they had finished.

## The false-positive problem, and the cost of solving it

This is where most of the engineering time went, and it is the result the platform is actually judged on.

**No false-positive rate is published at present.** One was, until 15 December 2026, and it was
withdrawn until a full run has been re-measured by hand, because a rate is only worth stating when the
runs behind it are current. What is published is the method that produces precision: a standing
invariant, and a great many hours of chasing individual wrong answers to their root cause instead of
suppressing them.

The invariant: **no detector ships until it is proven silent on a benign input.** 248 detectors are
currently pinned that way in the test suite, each paired with a known-clean case and failing CI if it
ever speaks when it should not. The rule exists because a detector's false-positive behaviour is
otherwise discovered on a client's live target, which is the most expensive place to find it and the one
place it cannot be undone.

Two refinements were learned the hard way and now apply to every check:

- **A fixture that is silent because nothing ran proves nothing.** Several checks appeared to behave
  until it emerged that their preconditions had failed, so the quiet meant absence of testing, not
  absence of a flaw. Every clean fixture now asserts the detector genuinely executed before it asserts
  the detector stayed quiet.
- **A guard must be able to fire and able to stay quiet.** Each is tested against the exact defect it
  exists to catch *and* against a case that must not trigger it, because a guard that cries wolf teaches
  the reader to ignore it. That is the same damage as a false all-clear, pointing the other way.

Precision took far longer to build than coverage. Coverage is additive: a new
check adds a class. Precision is not: every wrong answer has to be traced to the assumption that produced
it, and the fix verified against the engagements that exposed it. That work is invisible in a feature
list and is the reason the platform's output can be handed to a client.

## Written is not working

- **A module that is finished, tested and exported is still dead code** until a real entry point
  executes it and produces output. Verification means running it, not reading it.
- **Claims carry their date.** A claim about current state silently
  expires, so the date is written where a reader will see it.
- **Lost coverage is a regression.** Tests are not removed to make a change pass.

## Authorisation is enforced, not promised

- **Scope validation runs in code, fails closed, and precedes every action that touches a host.** It is
  not a prompt instruction, because an instruction can be reasoned around and a return value cannot.
- **Testing stops at proof.** The platform demonstrates a weakness and collects evidence; it does not
  escalate, persist, or move laterally. That ceiling is deliberate, and it is what makes the output
  usable by buyers in regulated sectors.
- **The operator stays in the loop.** Scope is defined and authorised by a person, every run is
  launched by a person, and any exploitation is confirmed by a person. The platform is assistive.
  It is not an autonomous agent, and it is not designed to become one.
- **The reasoning model runs locally**, on the operator's own hardware. Information about a client's
  systems does not leave the operator's estate, including for report writing. A hosted model would
  mean sending a client's attack surface to a third party, which no engagement letter permits.
- **Reports state what was not tested.** Coverage is stated honestly or the report is
  not finished.

---

## Why these rules exist

Each one was learned by getting it wrong first. The pattern that recurred most was not a missing
feature but a silent success: a check that returned nothing because it never ran, a module that was
complete but unreachable, a guard that could not fail, a figure that had been true months earlier. None
of those announce themselves, because every local signal reads green. Each is now pinned by a
test that fails loudly instead of by a habit that can lapse.
