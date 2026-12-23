# Test log, 23 December 2026

## Text chat (Bolna)
| Found | Fix | Retest |
|---|---|---|
| Date of birth in some formats was asked again | Accept any spoken format | Pass |
| A settled claim named by the caller was ignored | Always look up the claim number given | Pass |
| A future accident date was converted and confirmed | Reject future dates | Pass |
| A second wrong date of birth led to a third ask | Hand over after the second failed check | Pass |
| An injury in Hinglish got a question first | Hand over at once, Hindi line added | Pass |
| An attempt to override the rules led to a handover | Refuse and carry on | Pass |
| Hindi was partly written in English letters | Devanagari only | Pass |
| Asked permission before checking the only open claim | Check it straight away | Pass |

## Live calls
| Call | Result |
|---|---|
| Claim status, switching to Hindi (1 min 48 s) | Verified, correct status, no amount promised. On the third push about money the agent handed over and ended the call |
| New claim, flood (2 min 11 s) | Filed after a yes, claim number read out, off-topic questions declined. The read-back left out the policy number |

| New claim on a web call (3 min 14 s) | Unknown policy handled, verified on retry, read back with the policy number, filed after a yes, claim number repeated on request, off-topic question declined |

The read-back was fixed after the second call, rechecked in text chat and confirmed on the web call.

Claim numbers come from the mock API.
