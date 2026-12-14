# Membermind host contract

Proposed writing interface, version 0.1.0. This is not a database implementation, API integration or claim that Membermind currently loads skill files.

## Host responsibilities

- Load `SKILL.md` and the referenced onboarding or writing guide needed for the task into model context. A link or filename alone does not load a reference.
- Supply only the active gym's profile, approved examples and relevant brief. Enforce tenant isolation, authorisation and revision checks in application code.
- Store gym profiles privately per gym, outside the public skill repository. Keep drafts and raw voice samples private. The public package includes fictional fixtures only.
- Supply the gym timezone and reference date for relative schedules. Pass explicit event details rather than relying on server time.
- Persist profile changes and drafts through application controls. Model output alone does not save anything.
- Treat output as a draft. Sending, delivery, HTML rendering, recipient selection, unsubscribe handling and publication belong to separate Membermind workflows.
- In structured mode, enforce and validate the shape below in the host. Escape content in the renderer. This prose contract alone does not enforce JSON validity.

## Profile

Use the shape in `assets/gym-profile.example.json`:

- `schema_version` identifies the profile format; `revision` is the host's current integer revision. The host issues revisions, IDs and timestamps.
- `gym_id` identifies the active gym. Never guess it from a name.
- `location` describes geography; `language` describes explicitly chosen spelling and presentation conventions. A location suggestion is not a confirmed locale.
- `voice.rules` contains actionable rules, evidence cues and confirmation flags. Tone labels can supplement rules, not replace them.
- `voice.calibration_status` is `uncalibrated`, `provisional` or `confirmed`. Confirmed requires approval of the shown profile revision.
- `sender`, `audience` and `editorial` are private writing preferences, not facts about every member or the current announcement.
- Use empty arrays for unknown phrase lists and house rules; use `null` for unknown scalar preferences. Do not invent facts to fill blanks.
- Old examples are voice evidence, not a source of new event details, testimonials, permissions or offers.

## Request

In chat, ordinary text is sufficient. A host may pass this equivalent object:

```json
{
  "gym_id": "gym_example_uk",
  "mode": "draft",
  "output_mode": "structured",
  "profile": null,
  "brief": {
    "format": "newsletter",
    "topic": "Saturday strength class",
    "facts": [
      "A new strength class starts on Saturday 9 January 2027 at 09:00.",
      "It is included in existing memberships."
    ],
    "purpose": "Tell current members about the new class",
    "audience": "Current members",
    "target_words": null,
    "cta": {"action": "Book your place", "url": null},
    "sources": [],
    "approved_member_material": [],
    "draft": null
  },
  "reference_date": "2026-12-14",
  "timezone": "Europe/London"
}
```

Pass the active profile object as `profile` when one exists. Modes: `onboard`, `draft`, `revise`, `adapt`, `update_profile`. Formats: `blog`, `newsletter`, `announcement`, `both`. `output_mode` defaults to `chat`; use the structure below only when it is `structured`.

Optional fields may be absent. Sources must be supplied or accessible through an authorised host operation. A bare URL is not evidence its content was read. `approved_member_material` must explicitly describe intended publication permission; a member record alone does not qualify.

A missing URL need not block writing: omit an optional button or use a supplied reply/in-person action. If online booking is required and the destination is essential, ask for it. Do not fabricate it or produce an apparently complete booking button.

## Structured response

Return one JSON object, with no fences or surrounding prose. Always include these keys:

```json
{
  "status": "draft",
  "pieces": [
    {
      "format": "newsletter",
      "title": null,
      "excerpt": null,
      "subject": "Saturday strength joins the timetable",
      "preview_text": "The new class starts on 9 January and is included in your membership.",
      "body_markdown": "<member-facing copy only>",
      "cta": null
    }
  ],
  "questions": [],
  "review_notes": [],
  "profile_update": null
}
```

`status` is `needs_input`, `draft` or `profile_proposal`:

- `needs_input`: an essential choice or fact is unresolved. Put actionable questions in `questions`; `pieces` may be empty or contain a partial draft. Describe its limitation in `review_notes`.
- `draft`: the writing request is complete, not approved, sent, published or stored. Use `review_notes` only for real limitations, such as provisional voice or an omitted unsupported claim.
- `profile_proposal`: returns a proposed profile or requested changes, optionally with a calibration passage. Approval and saving are host actions.

Each piece has the eight fields shown. For `blog`, fill `title`, `excerpt` and `body_markdown`; set email fields to `null`. For `newsletter` or `announcement`, fill `subject`, `preview_text` and `body_markdown`; set blog fields to `null`. For `both`, return one blog and one separately adapted newsletter. Use `cta: {"label": "...", "url": "..."}` only with a supplied destination. Text-only actions such as replying belong in the body, with `cta: null`.

`questions` and `review_notes` are arrays of strings. `profile_update` is `null` or an object with `gym_id`, `base_revision`, `operations` and `requires_confirmation`. Use `base_revision: null` for a new profile; never invent a stored revision. `requires_confirmation` is false only for an explicit save request covering those exact changes. Newly inferred profiles require confirmation.

`operations` is an array of objects with `op`, `path` and `value`. Supported operations are `set` for a specific field and `append_unique` for one list entry. Paths use dot notation matching the profile fields. The special path `$` may be used with `set` to propose a complete new profile only. Do not use it to replace an existing profile. Never replace an array to add one item or overwrite unknown fields. The host must allowlist paths, check types and apply operations against the expected revision.

For example, an explicit request to remember that members should never be called athletes can return:

```json
{
  "gym_id": "gym_example_uk",
  "base_revision": 1,
  "operations": [
    {"op": "append_unique", "path": "voice.avoid_phrases", "value": "athletes"}
  ],
  "requires_confirmation": false
}
```

Never put internal fields into content intended for members. Do not claim a profile is saved or increment its stored revision. On explicit calibration approval, propose `voice.calibration_status: confirmed`; the host applies and records it.

## Deployment boundary

Membermind can load this as an agent skill or inject its instructions and required references into an existing writing call. No training job is required. Saving and reloading a profile personalises context; it does not update model weights. The app must implement loading and storage for the skill to work across sessions.
