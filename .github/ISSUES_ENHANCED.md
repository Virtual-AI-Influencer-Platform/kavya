# Enhanced Issue Descriptions & Acceptance Criteria

## Phase 0 — MVP: Persona Content Generator

### Issue #2: Define persona card (YAML schema)
**Goal:** Create a single source of truth in git for the AI influencer's persona.

**Description:**
The persona card is a YAML file that defines every aspect of the AI influencer's identity and voice. This schema will be:
- Loaded by Claude for caption generation
- Used as a reference for image generation (visual rules)
- Maintained in version control for easy iteration and history tracking

**Acceptance Criteria:**
- [ ] YAML schema defined with sections for:
  - **Identity:** name, age range, background, current role
  - **Backstory:** origin story, values, personal mission
  - **Tone & Voice:** vocabulary, formality level, humor style, communication preferences
  - **Visual Rules:** preferred aesthetics, color palette, fashion style, makeup preferences
  - **Niche Boundaries:** specific to skincare/healthcare (e.g., "no medical claims," "focus on wellness tips")
  - **Non-negotiables:** hard lines (e.g., "never endorse harmful products")
- [ ] Example persona card created and committed to `personas/example.yaml`
- [ ] Schema validated with a JSON schema or Pydantic model
- [ ] Documentation explaining each field and how downstream systems use it

**Exit Criteria:** Schema is stable, example is realistic, and team agrees it's the SSOT.

---

### Issue #3: Claude API caption generation
**Goal:** Generate on-brand captions that sound like the persona.

**Description:**
Using the persona card defined in #2, this feature will:
- Call Claude API with persona context
- Generate caption variations for different content themes (wellness, lifestyle, product mentions)
- Ensure consistency across tone and voice

**Acceptance Criteria:**
- [ ] Prompt engineering: persona context + content brief → caption
- [ ] Generate 10 test captions covering:
  - General wellness post
  - Product mention (skincare)
  - Engagement/question post
  - Behind-the-scenes/personal story
  - Educational/tip post
- [ ] All 10 captions reviewed by team: consistent voice, on-brand, engaging
- [ ] Prompt + persona config tracked in git
- [ ] Error handling for API failures (rate limits, timeouts)
- [ ] Cost tracking/optimization (use cheaper models if viable)

**Exit Criteria:** 10 captions generated, all pass voice consistency review.

---

### Issue #4: Image pipeline spike: Nano Banana vs Flux+LoRA
**Goal:** Identify the best image generation approach for face consistency.

**Description:**
This is a **research spike** (time-boxed) to evaluate two candidate models:
1. **Nano Banana:** lightweight, possibly less consistent
2. **Flux + LoRA fine-tuning:** more parameters, likely better consistency

**Acceptance Criteria:**
- [ ] Generate 20 images with each approach (40 total)
- [ ] Evaluation grid:
  - Face recognition: do all images show the same person?
  - Quality/aesthetics: alignment with persona visual rules
  - Generation speed: time per image
  - Cost per image
  - Ease of integration into pipeline
- [ ] Document findings in `research/image-pipeline-spike.md`
- [ ] Team votes on winner (or hybrid approach)
- [ ] Clear recommendation for #5 (Build face-consistent)

**Exit Criteria:** Winner selected, documented, ready for implementation sprint.

---

### Issue #5: Build face-consistent image generation
**Goal:** Implement chosen pipeline from spike (#4) to reliably generate same-person images.

**Description:**
Build the production image generation service using the winning approach from #4.

**Acceptance Criteria:**
- [ ] LoRA model (or chosen approach) fine-tuned on persona reference images
- [ ] API endpoint that accepts:
  - Pose/setting description
  - Background/aesthetic keywords
  - (Optional) specific outfit/styling
- [ ] Generate 10 test images; all show the same person
- [ ] Face verification: use face embedding library to measure consistency
- [ ] Logging: track seed, parameters, generation time, cost per image
- [ ] Caching/deduplication: avoid re-generating identical images
- [ ] Error handling: graceful failures, retry logic

**Exit Criteria:** 10 images pass consistency check (same face verified), ready for approval queue.

---

### Issue #6: Notion content + approval queue
**Goal:** Set up a manual approval workflow for Phase 0.

**Description:**
Create a Notion database + workflow to:
1. Accept captions & images from generators
2. Route to approver for review
3. Mark approved posts for manual posting to social

**Acceptance Criteria:**
- [ ] Notion database schema:
  - Post content (caption text)
  - Image (upload or link)
  - Status: `Draft` → `Needs Review` → `Approved` → `Posted`
  - Reviewer notes/feedback
  - Post date/time (optional)
  - Platform destination (Instagram, TikTok, etc.)
- [ ] Manual workflow:
  - Generator uploads caption + images
  - Approver reviews, provides feedback or approves
  - Approved posts marked with metadata for manual sharing
- [ ] No API integration yet; all manual (pure Notion UI)
- [ ] Archive completed posts (avoid clutter)

**Exit Criteria:** Approvers can view, review, and mark posts approved in Notion.

---

### Issue #1: Phase 0 exit gate
**Goal:** Validate that MVP ships a usable, on-brand AI influencer.

**Description:**
This is a **milestone check**, not a feature. It confirms Phase 0 is complete.

**Acceptance Criteria:**
- [ ] All 5 prior issues (#2–#6) are closed
- [ ] 10 posts exist in the Notion approval queue, marked `Approved`
- [ ] All 10 posts verified for:
  - Visual consistency (same face across all images)
  - Caption consistency (same tone/voice, on-brand)
  - No compromises on persona values or non-negotiables
- [ ] All 10 posts manually posted to production social media
- [ ] Screenshots/links to live posts archived in repo (`posts/phase-0-launch/`)
- [ ] Retrospective meeting: document learnings, rough roadmap to Phase 1

**Exit Criteria:** 10 live posts, team has confidence in persona, ready to add automation.

---

## Phases 1–4 (Outline)

### Phase 1: Memory + Voice + Orchestration
- LangGraph orchestration skeleton
- mem0 memory integration (MCP-exposed)
- Qdrant Cloud + PostgreSQL infrastructure
- ElevenLabs voice integration
- LiteLLM model routing

### Phase 2: Engagement (Human-Gated)
- Meta Graph API integration
- Reply drafting node (with queuing, no auto-send)
- FastMCP servers for Graph API, Notion, mem0
- Next.js approval dashboard
- Kill-switch policy definition

### Phase 3: Feedback Learning + Brand Collaboration
- Temporal durable workflows
- Engagement analytics pipeline
- Feedback loop to memory
- DSPy prompt optimization
- Brand collaboration via Creator Marketplace
- Paid partnership + AI disclosure enforcement
- Graduate low-risk auto-replies

### Phase 4: Observability + Multi-Persona Scale
- Langfuse LLM tracing
- Promptfoo regression testing
- Multi-persona architecture
- Neo4j + Graphiti evaluation
- Kafka event streaming

---

## Notes
- **Column flow:** Backlog → Ready → In Progress → Review → Done
- **Phase structure:** Each phase ships working features; nothing is removed in later phases
- **Personas are dynamic:** The YAML card evolves; version control preserves history
