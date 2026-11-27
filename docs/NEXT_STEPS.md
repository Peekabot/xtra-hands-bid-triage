# Xtra Hands — Smallest Actionable Steps

**Updated: 2026-11-27 (live Albany refresh + Schenectady check)**

Current state: Albany live parser confirmed working. As of 2026-11-27 10:12 AM EST, open Albany bids refreshed. Bath house RFP closes today 2 PM (low fit, likely past action window). Priority: evaluate water/sewer + lead service (better excavation/site-prep/surplus fit) + lock one real material cost.

## Live Albany bids (confirmed 2026-11-27 via https://www.albanyny.gov/Bids.aspx)

| Bid | Closes | Fit for XtraHands? | Notes |
|-----|--------|--------------------|-------|
| 2027 Water and Sewer Maintenance Contract (bidID=785) | 12/8/2026 11:59 PM | High (excavation, pipe, site work) | Maintenance contract; likely pipe/fitting/fill. Full specs via Plan Holders Form. Strong surplus potential (pipe, debris). |
| Lead Service Replacement Project - Winter 2027 (bidID=784) | 12/8/2026 11:59 PM | High (excavation + plumbing) | Lead pipe replacement; site prep + materials. Surplus: old pipe/metal. Plan Holders Form required. |
| Street Tree Planting Program (bidID=782) | 12/8/2026 11:59 PM | Marginal (labor/site prep for planting) | Trees: Amur Maackia, Bur Oak, Canada Red Chokecherry, Catalpa. Low surplus. Plan Holders Form for full qty/specs. |
| RFP 2025-15 Purchase of 96 4th St Bath house NO.2 | 11/27/2026 2:00 PM | Low (property purchase) | Closes today — action window essentially closed. |
| RFP 2026-18 Comprehensive Plan Update Services | 12/18/2026 2:00 PM | Low (consulting) | — |

Note: Full specs for construction bids require Plan Holders Form (company name, contact, phone, email) at https://www.albanyny.gov/Bids/PlanHolders/{bidID}.

## Immediate (next 15–30 min)

1. **Water & Sewer + Lead Service — decide interest**
   - Both close 12/8. Better match for site prep, excavation, materials (pipe, fittings) and surplus recovery than tree planting.
   - Action: If interested, submit Plan Holders Forms:
     - Water/Sewer: https://www.albanyny.gov/Bids/PlanHolders/785
     - Lead Service: https://www.albanyny.gov/Bids/PlanHolders/784
   - Street Tree remains optional/marginal (https://www.albanyny.gov/Bids/PlanHolders/782).

2. **Lock one material cost (sidewalk path still valid)**
   - Use `data/sidewalk_material_list.md` (5-line core list ready).
   - Email or walk to Capital Region HD Pro Desk (Latham #1259 or Schenectady #1239).
   - Request Bid Room / VPP quote on the list.
   - Save the confirmation (this unlocks real VPP_DISCOUNT).

3. **Schenectady check (done)**
   - Open: only Hazard Mitigation Plan consulting (low fit). Prior RFBs (Technical Rescue, Waste Removal) closed.
   - No new site/surplus leads this week.

## This week

4. Update `VPP_DISCOUNT` / `vpp_assumed` with the real Pro Desk number once quote arrives.
5. Ingest triage JSON into ledger (`watch_bids.py` in xtra-hands-ledger). Improve parsers for water/sewer if forms submitted.
6. For any surplus-heavy lead (especially lead service pipe or water maintenance debris), note it for surplus-capture skill.
7. Run `python3 scripts/bid_triage.py --live` again after any new forms/specs to refresh `data/triage_YYYY-MM-DD.json`.

## Constants to tune after real quote
- VPP_DISCOUNT
- MARGIN_GO = 0.35
- MARGIN_MARGINAL = 0.20

**Rule remains:** Never submit until cost is locked in writing.
