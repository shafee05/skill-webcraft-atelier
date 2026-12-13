# Forms and Input

Copyright (c) 2026 Mohammad Shafee.

A form is where a visitor decides whether the site respects their time.
Every field must justify itself, every error must help, and success must be
unmistakable.

## Ask for less

- Every field needs a reason the owner can say out loud. If the answer is
  "nice to know", delete the field; optional fields still cost attention.
- Ask in the order people think, not the order the database stores: name,
  contact, message beats internal codes and categories.
- Split long forms into short steps with visible progress, and let people
  go back without losing what they typed.
- Never ask for information the site already has. Prefill known values and
  let the person correct them.

## Labels and guidance

- Every field has a visible label above it. Placeholder text is an example,
  never the label; it disappears exactly when the person needs it.
- Put format hints before typing ("Use the email you check daily"), not in
  an error message after failure.
- Mark optional fields as optional instead of starring everything else.
- Use the right input type (email, tel, number, date) so mobile keyboards
  and autofill help instead of fighting the person.
- Set autocomplete attributes honestly (name, email, street-address) so
  browsers can fill the boring parts in one tap.

## Validation that helps

- Validate on leaving a field and on submit, never while someone is still
  typing their first characters.
- Error messages say what is wrong and how to fix it, next to the field,
  in plain words: "Enter a valid email, like name@example.com" beats
  "Invalid input".
- Colour is never the only error signal; pair it with text and an icon.
- Keep everything the person typed after an error. Clearing a form on
  failure is the fastest way to lose the submission entirely.
- On submit with errors, move focus to the first problem and summarise how
  many fields need attention.

## Buttons and submission

- The submit button says the outcome: "Send message", "Book my seat",
  "Download the guide". Never "Submit", never "Click here".
- One primary action per form. Secondary actions (cancel, back) look
  quieter so the eye lands on the main path first.
- While sending, disable the button and show progress in place, so a slow
  network never causes double submissions.
- If sending fails, say so plainly, keep the typed content, and offer a
  retry plus an alternative contact route.

## Success and privacy

- Success is confirmed visibly on the page, not only by a silent redirect:
  what was received, what happens next, and when to expect a reply.
- State beside the form what the details are used for and what they are
  never used for. One honest line builds more trust than a policy link.
- Never pre-tick consent boxes. Consent that is not freely given is not
  consent, and visitors notice the trick.

## Failure handling

- People abandon the form: count fields first, then check mobile typing
  effort, then look for one confusing label before redesigning anything.
- Spam arrives: add a honeypot or a privacy-respecting challenge before
  reaching for a puzzle that punishes real visitors.
- Submissions vanish: test the full path end to end, including where the
  message lands and who actually reads it. A form nobody monitors is a
  broken promise.

## Verification gate

- [ ] Every field justified, labelled, and using the right input type
- [ ] Errors tested: empty, malformed, and server failure, content kept
- [ ] Keyboard-only completion tested with visible focus throughout
- [ ] Success state states what happens next and when
- [ ] One real test submission received and read by the owner
