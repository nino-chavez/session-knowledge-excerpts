# Docrocles

This prototype uses simulated input. The most important assertion is in the middle of the test. Once the old record is retired, the reader gets a safe absence until the replacement is published.

## The same question before, during and after a correction

`prototype/substrate/test/substrate.test.mjs` · lines 255–324

```javascript
test('same-question loop separates record retirement from answer publication', () => {
  const log = logWithVerifiedRecord();
  const verified = buildRecords(log).records.get('rec-1');
  publishRecordAnswer(log, {
    question: QUESTION,
    recordId: verified.record_id,
    at: '2026-07-12T10:05:00Z',
    version: 1,
    title: 'Keep the middleware shim.',
    body: 'The verified record says server-side filtering is unavailable.',
  });
  const before = askReference(log, {
    question: QUESTION,
    runId: 'run-before',
    at: '2026-07-12T10:06:00Z',
    asker: 'Priya',
  });
  assert.equal(before.kind, 'answer');
  assert.equal(before.answer_state_version, 1);

  const [capability] = ingestChangelog(log, {
    items: [{
      guid: 'g-answer',
      title: 'July 23, 2026',
      published_at: '2026-07-23T00:00:00Z',
      url: 'https://example.test/release',
      html: '<h2>Filter webhook events with data filters</h2><p>Subscriptions accept filters.</p>',
      topics: { 'filter-webhook-events-with-data-filters': 'webhook-event-filtering' },
    }],
  });
  const [impact] = runInvalidationJoin(log);
  const invalidated = buildRecords(log).records.get('rec-1');
  const retirement = disposeInvalidation(log, invalidated, 'retire', {
    verifier: 'Sam',
    at: '2026-07-24T09:00:00Z',
    rationale: 'Capability shipped.',
  });

  const gap = askReference(log, {
    question: QUESTION,
    runId: 'run-gap',
    at: '2026-07-24T09:01:00Z',
    asker: 'Priya',
  });
  assert.equal(gap.kind, 'safe-absence');
  assert.match(gap.body, /no longer active/);

  publishCapabilityAnswer(log, {
    question: QUESTION,
    capabilityEventId: capability.event_id,
    invalidationEventId: impact.invalidation_event,
    retiredRecordId: 'rec-1',
    retirementEventId: retirement.event_id,
    at: '2026-07-24T09:02:00Z',
    version: 2,
    title: 'Use server-side webhook data filters.',
    body: 'The release says subscriptions accept filters.',
  });
  const after = askReference(log, {
    question: QUESTION,
    runId: 'run-after',
    at: '2026-07-24T09:03:00Z',
    asker: 'Priya',
  });
  assert.equal(after.kind, 'answer');
  assert.equal(after.answer_state_version, 2);
  assert.equal(after.citations[0], capability.event_id);
  assert.equal(after.why_changed.at(-1).event_id, retirement.event_id);
  assert.equal(buildAnswerStates(log).rejected.length, 0);
});
```

## Limits of the experiment

`prototype/substrate/FINDINGS.md` · lines 3–9

```text
Architecture Decision Record (ADR) 0003 consequence: Docrocles is the first initiative in this workspace to
run Blueprint's review-loop contracts (`tools/lib/review-loop.mjs`) through an
executable product fixture. The substrate is real code; the transcript,
verifier, and dispositions are simulated. No human adoption or production use
has occurred. Friction lands here as fixture findings, not as adoption proof.
Candidates may move to `METHODOLOGY-AMENDMENTS.md` once a pattern repeats in
independent evidence.
```
