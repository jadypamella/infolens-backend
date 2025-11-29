# Hackathon Master Dataset

This archive contains **synthetic datasets** simulating PwC-like enterprise data sources for hackathon use. All content is fake, in English, and safe for external developers.

## Structure & Contents

### 1. hackathon_fake_mail_teams.zip
- **mail/**: `.eml` files representing email correspondence (meeting prep, newsletters, CRM reminders).
- **teams/**: JSON files simulating Teams chat threads with timestamps, users, and messages.

**Use cases:** NLP parsing, entity extraction, meeting context enrichment.

### 2. hackathon_fake_salesforce.zip
- **Accounts.csv**: Synthetic client accounts with industry, region, ESG status.
- **Contacts.csv**: Contacts linked to accounts with roles and preferences.
- **Opportunities.csv**: Pipeline data with stages, probabilities, and amounts.
- **Activities.csv**: Logged calls, meetings, tasks.
- **ChatterPosts.json**: Internal collaboration posts.
- **DataDictionary.json**: Field descriptions and relationships.

**Use cases:** CRM analytics, pipeline forecasting, relationship mapping.

### 3. hackathon_fake_sharepoint_news.zip
- **sharepoint/**:
  - `Meeting_Agenda.docx`: Agenda for client strategy meeting.
  - `Action_Log.xlsx`: Action items with owners and deadlines.
  - `Proposal_Deck.pptx`: Slide deck with recommendations and timeline.
- **news_feed/**:
  - `NewsFeed.json`: External signals (media mentions, compliance alerts).

**Use cases:** Document ingestion, summarization, external trend detection.

### 4. hackathon_extra_calendar_knowledge_regulatory.zip
- **calendar/**:
  - `Meetings.ics`: Calendar invites for client and internal meetings.
- **knowledge_hub/**:
  - Markdown guides: ESG audits, AI Act compliance.
- **regulatory_feed/**:
  - `RegulatoryFeed.json`: Compliance deadlines and summaries.

**Use cases:** Calendar integration, knowledge retrieval, regulatory alerting.

## Suggested Developer Tasks
- Build connectors to parse multiple formats (CSV, JSON, .eml, .ics, .docx, .xlsx, .pptx, Markdown).
- Implement entity linking across datasets (e.g., Account → Contact → Opportunity → Activity).
- Create dashboards for:
  - Meeting prep (agenda, emails, Teams threads).
  - Compliance monitoring (regulatory feed + news feed).
- Test AI-driven summarization and recommendation engines.

## Notes
- All names, domains, and links are synthetic.
- No real PwC data or sensitive information included.
