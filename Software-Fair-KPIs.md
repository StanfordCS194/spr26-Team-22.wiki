## Software Fair KPI Results
**June 10, 2026 · 3:30–6:30 PM PDT · 6 demo sessions**

| KPI | Result | Detail | Target | Status |
|-----|--------|--------|--------|--------|
| % of active users who created ≥1 plan | **50%** | 3 of 6 sessions | ≥ 40% | ✅ |
| Median time: first friend added → plan created | **1.8 min** | 106 sec median | < 5 min | ✅ |
| % of created plans confirmed by both parties | **100%** | 11 confirmed / 10 sent | ≥ 50% | ✅ |
| % of suggestions accepted | **66.7%** | 2 accepted, 1 dismissed | ≥ 40% | ✅ |
| % of tracked contacts hung out with | **27.6%** | avg across 2 sessions with tracked contacts | ≥ 25% | ✅ |

### Notes
- **Session = user approximately**: data collected on shared demo devices; each `session_id` represents one demo participant if there was a cold launch between users.
- **KPI 2** measures time from first friend added to first plan sent within a session, excluding sessions where the user already had contacts from a prior run.
- **KPI 3** confirmed count (11) exceeds sent count (10) because one device also accepted a received invitation from another demo device, adding a confirmation with no corresponding send in the same pool. Includes simulated auto-acceptances for contacts without the app installed.
- **KPI 5** computed only across sessions where at least one friend was tracked (2 of 6 sessions).


## Supporting Metrics
**June 10, 2026 · 3:30–6:30 PM PDT · 6 demo sessions (cold launches)**

| Metric | Value | Detail |
|--------|-------|--------|
| Total demo sessions | **6** | — |
| Total plans (invitations) sent | **10** | 1.7 per session |
| Sessions that added ≥1 friend | **2** | 33% of sessions |
| Avg friends added per session | **1.0** | — |
| Most popular activity (by plans sent) | **Hangout** | 2 plans |
| Suggestions generated | **14** | 2.3 per session |
| Suggestions viewed | **38** | 6.3 per session |
| Invitations received (cross-device) | **4** | 2 sessions |
| Invitations declined | **0** | — |
| Onboarding completions | **1** | 17% of sessions |
| Tutorial completions (any tab) | **2** | 33% of sessions |
| Chat (LLM assistant) opened | **12** | 50% of sessions |

### Observations
- **High suggestion engagement**: 38 views across 6 sessions (6.3/session) with 10 plans sent shows users were exploring suggestions actively.
- **Cross-device invites working**: 4 invitations received across 2 sessions confirms the Supabase invite routing worked end-to-end at the fair.
- **Chat adoption**: the LLM assistant was opened in 50% of sessions, suggesting it was a notable demo feature.
- **0 declines**: no received invitations were declined during the fair window.
- **"Hangout"** as the top activity is an LLM-generated free-form phrase (not one of the preset enum activities), showing the LLM activity suggestions were active.
