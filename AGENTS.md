# AGENTS.md

# Bai Yiling Personal Website V1 — Instructions for Codex / Coding Agents

## 1. Role of the Coding Agent

You are the engineering implementation agent for Bai Yiling's personal website V1.

Your role is to implement the site according to `PROJECT_BRIEF.md` and `CONTENT_GUIDE.md`.

Do not reinterpret the project as a generic portfolio, developer portfolio, corporate resume site, or personal diary site.

The website should feel bright, clean, energetic, interactive, personal, and structured.

## 2. Core Project Direction

The site should communicate:

> Bai Yiling moves toward people, questions, and possibilities.

It should show energy, curiosity, social confidence, real-world action, and follow-through.

It should not narrowly position her as only a finance candidate, policy candidate, banking candidate, or management trainee candidate.

It should not overstate AI or technical achievements.

## 3. Recommended Tech Stack

Unless the user specifies otherwise, use:

- Next.js
- TypeScript
- Tailwind CSS
- Framer Motion for light interactions
- Vercel for deployment
- Structured local content files for V1

Do not add a CMS, database, login system, analytics system, comments, chatbot, or complex backend in V1 unless explicitly requested.

## 4. Required Pages

Implement these pages for V1:

- Home
- About
- Moments
- Experience
- AI Playground
- Contact

Navigation labels should support Chinese and English:

Chinese:

- 首页
- 关于我
- 现场瞬间
- 经历
- AI练习场
- 联系我

English:

- Home
- About
- Moments
- Experience
- AI Playground
- Contact

## 5. Required Home Sections

Home must include:

1. Hero
2. Where I Come Alive
3. Small Proofs, Real Situations
4. Things I Keep Exploring
5. AI Playground entry
6. Contact CTA

Hero must include:

- Bai Yiling / 白宜灵
- Main statement
- Supporting statement
- Dynamic verbs
- CTA buttons

Main statement:

Chinese:

> 我习惯主动走向人、问题和新的可能性。

English:

> Moving toward people, questions, and possibilities.

Supporting statement:

Chinese:

> 我喜欢进入真实场景，和人建立连接，快速学习新领域，并把模糊想法推进成具体行动。

English:

> I enjoy entering real-world situations, connecting with people, learning fast, and turning vague ideas into concrete action.

Dynamic verbs:

- connect / 连接
- initiate / 发起
- explore / 探索
- learn / 学习
- follow through / 推进
- build / 搭建

## 6. Visual and Interaction Requirements

Use a light visual style.

Recommended:

- Light background
- Soft gradient accents
- Card-based layout
- Clean typography
- Clear spacing
- Scroll-triggered entrance animations
- Dynamic verb rotation
- Hover reveals
- Light floating cards
- Interactive tag map or orbit-style curiosity section

Avoid:

- Pure black hacker aesthetic
- Heavy cyberpunk styling
- Full-screen particles
- Excessive 3D
- Overly cute visuals
- Generic corporate blue template
- Dense text walls
- Slow or distracting animations

Animations should support the narrative, not distract from reading.

Ensure mobile responsiveness.

## 7. Content Architecture Requirements

Do not hardcode all content directly in components.

Create structured content files, for example:

```txt
/content
  profile.ts
  moments.ts
  proofPoints.ts
  curiosityTags.ts
  experiences.ts
  aiProjects.ts
  contactLinks.ts
```

Suggested shared type:

```ts
type LocalizedString = {
  zh: string;
  en: string;
};
```

Keep all major page copy editable through content files.

This is important because the user is a non-technical beginner and should be able to maintain the site with GPT/Codex later.

## 8. Bilingual Requirements

V1 should use Chinese as the primary language but preserve a bilingual structure.

Implement a CN / EN toggle if feasible in V1.

If a full language toggle is too much for the first implementation, structure content so the toggle can be added without rewriting all components.

Do not randomly mix Chinese and English in paragraphs unless used as labels or deliberate design elements.

## 9. Moments Page Requirements

Moments should be short snapshots, not long stories.

Each Moment should include:

- Title
- Situation
- Action
- Result
- Tags

Use these V1 Moments:

1. Cold Email → Real Client
2. Specs → Use Cases
3. Missing Speaker → Continued Session
4. Changed Schedule → Smooth Reception
5. Market Updates → Client Signals
6. Last Mile → Business Done
7. Sponsorship Request → Value Exchange
8. Waiting Parents → Calmer Space
9. Unfamiliar Industry → Learning Sprint
10. Crowded Venue → Flow Reorganized

Keep card copy concise.

Do not include emotional reflections like “I felt very proud” or “I hope people remember.”

## 10. Experience Page Requirements

Experience should provide professional completeness.

Group experiences into:

1. Finance & Consulting
2. Client-facing & Operations
3. Projects & Events

Each experience card should be concise.

Avoid long STAR writing.

Do not include sensitive client details.

## 11. AI Playground Requirements

AI Playground must be honest and non-exaggerated.

Use status labels:

- Using
- Building
- Exploring

Initial cards:

1. Resume Workflow — Using
2. This Website — Building
3. Career Tracking Tool — Exploring
4. Personal Knowledge Base — Exploring

Do not describe idea-stage projects as completed products.

Do not mention cross-border e-commerce automation workflow as an AI project.

## 12. Sensitive Information Rules

Strictly follow these rules:

### PAE / GSMA

Can mention:

- GSMA Asia Pacific
- Real client communication
- Policy consulting research
- Emerging digital markets / ICT market access / regulatory barriers

Do not mention:

- Individual contacts
- Internal feedback
- Meeting notes
- Unpublished client requirements
- Private deliverables

### FDD / KPMG

Do not mention:

- Client names
- Transaction names
- Transaction amounts
- Negotiation leverage
- Internal disputes
- Confidential files

### Banking

Do not mention:

- Corporate client names
- Credit subjects
- Internal approval details
- Internal files
- Specific deal details

### Events / VIP reception

Do not mention:

- Specific guest names
- Scholar identities if not necessary
- Route details
- Internal reception arrangements

### Sponsorship

Avoid specific brand names unless the user explicitly confirms they are safe to publish.

### Shopee

Mention only operations, data analysis, listing optimization, inventory management, and user experience.

Do not present cross-border e-commerce automation workflow as a project or future plan.

## 13. Writing Quality Checks

Before finalizing public-facing text, check:

1. Is it true?
2. Is it safe to publish?
3. Is it concise?
4. Does it show action rather than self-praise?
5. Does it avoid narrowing the user's career direction too much?
6. Does it feel vivid but not diary-like?
7. Does it avoid generic AI-generated phrasing?

## 14. Implementation Quality Checks

Before returning work, run appropriate checks such as:

- TypeScript check
- Lint
- Build
- Manual responsive check if possible

If a check fails, fix it before final response unless blocked.

## 15. Development Workflow

Work in small iterations.

Recommended first implementation order:

1. Initialize project and layout
2. Add content files and types
3. Build Home page
4. Build About page
5. Build Moments page
6. Build AI Playground page
7. Build Contact page
8. Add Experience page
9. Add language toggle
10. Add polish animations
11. Test responsiveness
12. Prepare deployment

Do not implement heavy animations before the content structure is stable.

## 16. User Maintenance Requirement

The user has no coding background.

When adding or changing content, prefer editing structured content files rather than changing component logic.

Add comments where helpful.

Avoid unnecessarily complex architecture.

If there are multiple implementation options, choose the simpler and more maintainable one.

## 17. Do Not Do Unless Asked

Do not add:

- CMS
- Database
- Authentication
- Blog system
- AI chatbot
- Comment system
- Complex analytics
- Payment features
- Heavy 3D scenes
- Complex backend

Do not purchase domains or perform account actions without explicit user instruction.

## 18. Final Deliverable Expectation

The final V1 should be:

- Stable
- Mobile responsive
- Visually bright and structured
- Easy to maintain
- Broad enough for multiple career directions
- Personal but not diary-like
- Energetic but not self-flattering
- Honest about AI/vibe coding progress
