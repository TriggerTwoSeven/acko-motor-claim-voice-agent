# Acko motor claim voice agent

A voice agent on Bolna that verifies a caller, then registers a motor claim or reads out its status, in English or Hindi.

Mesa School case study using a mock API and mock data. Not affiliated with or endorsed by Acko.

**[Try a web call](https://triggertwoseven.github.io/acko-motor-claim-voice-agent/)**

## Call flow
1. Greet, ask for policy number and date of birth, call `verify_policy`.
2. New claim: date, damage type, what happened, read back, clear yes, call `file_claim`, read the claim number slowly.
3. Status: call `get_claim_status`, check the claim belongs to the verified policy, give status and next step.
4. Injury, dispute, request for a human or two failed checks: say a colleague will take over, then end the call.

## Guardrails
- Nothing is shared before verification.
- No claim is filed without a read-back and a clear yes.
- No amount, approval or status that the API did not return.

## Stack
Bolna, gpt-4.1-mini (temperature 0.58), Deepgram nova-3 and Bolna Syl (speech to text), ElevenLabs v4 Turbo (voice).

## Results
26 of 28 test cases passed. Live reply delay: median 0.6 s, worst 0.9 s. See [the eval set](eval_set.md) and [test log](one-pager/test_log.md).

## Known limits
- The rules live in the prompt. Ownership and confirm-before-filing checks should also be enforced in the backend.
- The tool-failure case was not run, and interruption was only partly tested.
- There is no live transfer to a person; the agent ends the call after saying a colleague will take it.

## Files
- [Prompt](one-pager/system_prompt.md)
- [Tool JSON](one-pager/tools) (replace `<CLASS_KEY>` with your own key)
- [Test log](one-pager/test_log.md)
