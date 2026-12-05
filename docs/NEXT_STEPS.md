# Xtra Hands — Smallest Actionable Steps

**Updated: 2026-12-05 (live Albany confirmed open; ~3 days remaining)**

Current state: Albany bids page still live (CatID=18). Priority remains Water/Sewer + Lead Service (both close 12/8/2026 11:59 PM, high excavation/site-prep/surplus fit). 3 days remaining. Lock one real material cost before any submit decision. Schenectady: no new high-fit open site/surplus leads.

## Live Albany bids (confirmed 2026-12-05 via https://www.albanyny.gov/Bids.aspx?CatID=18)

| Bid | Closes | Fit for XtraHands? | Notes |
|-----|--------|--------------------|-------|
| 2027 Water and Sewer Maintenance Contract (bidID=785) | 12/8/2026 11:59 PM | High (excavation, pipe, site work, maintenance) | Maintenance contract through 12/31/2027 + up to 3 extensions. Est. value ~$3–5M. Bid bond $5k. Strong surplus potential (pipe, debris, fittings). Full specs via Plan Holders Form. |
| Lead Service Replacement Project - Winter 2027 (bidID=784) | 12/8/2026 11:59 PM | High (excavation + plumbing) | Lead pipe replacement with copper; site prep + materials. Surplus: old pipe/metal. Plan Holders Form required. Est. value ~$1–3M. |
| Street Tree Planting Program (bidID=782) | 12/8/2026 11:59 PM | Marginal (labor/site prep for planting) | Trees: Amur Maackia, Bur Oak, Canada Red Chokecherry, Catalpa. Low surplus. Plan Holders Form for full qty/specs. |

Note: Full specs for construction bids require Plan Holders Form (company name, contact, phone, email) at https://www.albanyny.gov/Bids/PlanHolders/{bidID}. reCAPTCHA protected.

## Immediate (next 15–30 min) — DO THESE NOW

1. **Water & Sewer + Lead Service — decide interest & get specs**
   - Both close 12/8 (~3 days left). Best match for site prep, excavation, materials (pipe, fittings) and surplus recovery.
   - **Action (user):** Submit Plan Holders Forms immediately if interested:
     - Water/Sewer: https://www.albanyny.gov/Bids/PlanHolders/785
     - Lead Service: https://www.albanyny.gov/Bids/PlanHolders/784
   - Street Tree optional/marginal: https://www.albanyny.gov/Bids/PlanHolders/782
   - Questions deadline was 12/1 (passed).

2. **Lock one material cost (sidewalk path still valid as proxy)**
   - Use `data/sidewalk_material_list.md` (5-line core list ready).
   - Email or walk to Capital Region HD Pro Desk (Latham #1259 or Schenectady #1239).
   - Request Bid Room / VPP quote on the list. Save the written confirmation (unlocks real VPP_DISCOUNT).
   - Sample email subject: "Bid Room / VPP Quote Request — Sidewalk Restoration Materials (Xtra Hands)"

3. **Schenectady check (confirmed 2026-12-05)**
   - No new high-fit open site-prep/surplus leads. Focus stays on Albany high-fit bids. (Hazard Mitigation RFP open but not a match.)

## This week (after forms + quote)

4. Update `VPP_DISCOUNT` / `vpp_assumed` with the real Pro Desk number once quote arrives.
5. Ingest triage JSON into ledger (`watch_bids.py` in xtra-hands-ledger). Improve parsers for water/sewer once specs received.
6. For any surplus-heavy lead (especially lead service pipe or water maintenance debris), note it for surplus-capture skill (10% Tri-County tonnage).
7. Run `python3 scripts/bid_triage.py --live` again after any new forms/specs to refresh `data/triage_YYYY-MM-DD.json`.

## Constants to tune after real quote
- VPP_DISCOUNT
- MARGIN_GO = 0.35
- MARGIN_MARGINAL = 0.20

**Rule remains:** Never submit until cost is locked in writing.

**Third-party notes (for context only):** Water/Sewer ~$3–5M value range, bid bond $5,000. Lead service high excavation/plumbing fit.