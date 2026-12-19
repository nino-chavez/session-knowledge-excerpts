# Resonance

The session command saves candidates to a separate file. The publishing command sends an already prepared document. The last excerpt shows how the assistant uses the context included in that document. These separate operations do not verify that a suggested reason was the reason for a decision.

The extractor includes a local file path in its output. Review the contents and remove private material before sharing. The example upload host has been replaced with a non-routable placeholder.

## Candidate extraction

`bin/cli.js` · lines 826–899

```javascript
async function extractSessionContext(sessionPath) {
  const raw = await readFile(sessionPath, 'utf-8');
  const lines = raw.split('\n').filter(Boolean);

  const sources = [];
  const decisions = [];
  const assumptions = [];
  const rejected = [];
  const seenUrls = new Set();

  for (const line of lines) {
    let obj;
    try { obj = JSON.parse(line); } catch { continue; }

    // Walk all text content looking for patterns
    const texts = extractTexts(obj);
    for (const text of texts) {
      // Extract URLs that were fetched/cited
      const urlMatches = text.match(/https?:\/\/[^\s)"',]+/g) || [];
      for (const url of urlMatches) {
        const clean = url.replace(/[.,;:!?)]+$/, '');
        if (!seenUrls.has(clean) && !clean.includes('localhost') && !clean.includes('127.0.0.1')) {
          seenUrls.add(clean);
          sources.push({ url: clean, title: '', finding: '', fetchedAt: '' });
        }
      }

      // Look for decision language
      if (/(?:decided|decision|chose|choosing|we'll use|switched to|going with)/i.test(text) && text.length < 500) {
        decisions.push({ description: text.slice(0, 300).trim(), rationale: '', affectedSections: [] });
      }

      // Look for assumption language
      const assumptionMatch = text.match(/(?:assum(?:e|ing|ption)|hypothes[ie]s|we think|we believe|unverified|placeholder)[^.]*\./gi);
      if (assumptionMatch) {
        for (const a of assumptionMatch) {
          if (a.length > 20 && a.length < 300) assumptions.push(a.trim());
        }
      }

      // Look for rejected alternatives
      if (/(?:rejected|discarded|instead of|rather than|didn't go with|ruled out|too)/i.test(text) && text.length < 500) {
        rejected.push({ description: text.slice(0, 300).trim(), reason: '' });
      }
    }
  }

  return {
    sourcesConsulted: sources.slice(0, 50),
    decisions: decisions.slice(0, 20),
    assumptions: [...new Set(assumptions)].slice(0, 20),
    rejectedAlternatives: rejected.slice(0, 20),
    annotations: {},
    capturedAt: new Date().toISOString(),
    sessionFile: sessionPath
  };
}

function extractTexts(obj) {
  const results = [];
  if (typeof obj === 'string') {
    results.push(obj);
  } else if (Array.isArray(obj)) {
    for (const item of obj) results.push(...extractTexts(item));
  } else if (obj && typeof obj === 'object') {
    if (obj.type === 'text' && typeof obj.text === 'string') {
      results.push(obj.text);
    }
    for (const val of Object.values(obj)) {
      results.push(...extractTexts(val));
    }
  }
  return results;
}
```

## Session export

`bin/cli.js` · lines 676–700

```javascript
  else if (command === 'context') {
    const sessionFile = flag('session');
    const outputPath = flag('output') || 'session-context.json';

    if (sessionFile) {
      const context = await extractSessionContext(resolve(sessionFile));
      await writeFile(resolve(outputPath), JSON.stringify(context, null, 2), 'utf-8');
      console.log(`Extracted session context: ${outputPath}`);
      console.log(`  Sources:      ${context.sourcesConsulted.length}`);
      console.log(`  Decisions:    ${context.decisions.length}`);
      console.log(`  Assumptions:  ${context.assumptions.length}`);
      console.log(`  Rejected:     ${context.rejectedAlternatives.length}`);
    } else {
      // Generate template
      const template = {
        sourcesConsulted: [],
        decisions: [],
        assumptions: [],
        rejectedAlternatives: [],
        annotations: {},
        capturedAt: new Date().toISOString()
      };
      await writeFile(resolve(outputPath), JSON.stringify(template, null, 2), 'utf-8');
      console.log(`Session context template: ${outputPath}`);
      console.log('Tip: use --session <file.jsonl> to auto-extract from a Claude session.');
```

## Document upload

`bin/cli.js` · lines 534–565

```javascript
  else if (command === 'publish-live') {
    const inputFile = args[1];
    if (!inputFile) { console.error('Error: provide a document JSON file'); process.exit(1); }

    const inputPath = resolve(inputFile);
    const doc = JSON.parse(await readFile(inputPath, 'utf-8'));

    if (!doc.id || !doc.title || !doc.sections) {
      console.error('Error: JSON must contain id, title, and sections (ReviewDocument format)');
      process.exit(1);
    }

    const appUrl = flag('app') || 'https://example.invalid';
    const endpoint = `${appUrl.replace(/\/$/, '')}/api/documents`;

    console.log(`Uploading "${doc.title}" to ${appUrl}...`);
    console.log(`  Sections:     ${doc.sections.length}`);
    console.log(`  Claims:       ${(doc.claims || []).length}`);
    console.log(`  Annotations:  ${Object.keys(doc.annotations || {}).length}`);
    console.log(`  Context:      ${doc.sessionContext ? 'yes' : 'no'}`);

    const uploadToken = process.env.RESONANCE_UPLOAD_TOKEN || flag('token');

    try {
      const headers = { 'Content-Type': 'application/json' };
      if (uploadToken) headers['Authorization'] = `Bearer ${uploadToken}`;

      const res = await fetch(endpoint, {
        method: 'POST',
        headers,
        body: JSON.stringify(doc),
      });
```

## What the document assistant receives

`web/lib/build-system-prompt.ts` · lines 41–83

```typescript
  const ctx = doc.sessionContext
  if (!ctx) return parts.join('\n')

  // Sources consulted
  if (ctx.sourcesConsulted.length > 0) {
    parts.push('## Sources Consulted')
    for (const s of ctx.sourcesConsulted) {
      parts.push(`- ${s.title} (${s.url}): ${s.finding}`)
    }
    parts.push('')
  }

  // Decisions
  if (ctx.decisions.length > 0) {
    parts.push('## Key Decisions')
    for (const d of ctx.decisions) {
      parts.push(`- ${d.description}: ${d.rationale} (affects: ${d.affectedSections.join(', ')})`)
    }
    parts.push('')
  }

  // Assumptions
  if (ctx.assumptions.length > 0) {
    parts.push('## Assumptions Needing Validation')
    for (const a of ctx.assumptions) {
      parts.push(`- ${a}`)
    }
    parts.push('')
  }

  // Rejected alternatives
  if (ctx.rejectedAlternatives.length > 0) {
    parts.push('## Rejected Alternatives')
    for (const r of ctx.rejectedAlternatives) {
      parts.push(`- ${r.description}: ${r.reason}`)
    }
    parts.push('')
  }

  parts.push('## Behavior')
  parts.push('- When asked about a claim, cite its source tier and any evidence.')
  parts.push('- When asked "why", reference the decisions and rejected alternatives.')
  parts.push('- Flag assumptions proactively when relevant to the question.')
```
