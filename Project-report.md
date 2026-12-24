# Coverwell | Project report

**Yogesh Thakur** · Insurance Management Dashboard · UX-INS-001

## Design question

Can an insurance employee find a policy that is about to expire, check the premium and renew it without losing the customer context? The same problem appears during claims review, where a wrong reference or missed deductible changes the outcome.

![Overview](screens/Overview.png)

## Reference review

- [LIC policy status](https://web.licindia.in/web/guest/policy-status) provides a direct route to policy information. Coverwell keeps the policy reference visible from the directory to renewal.
- [ICICI Lombard claim tracking](https://ilhc.icicilombard.com/Customer/TrackYourClaim) identifies claims through reference and policyholder details. Coverwell connects search results for a person with their claim, policy and customer record.
- [HDFC ERGO motor insurance](https://www.hdfcergo.com/promotions/car-insurance/car-insurance-1.html) describes online renewal and document review. Coverwell separates review from confirmation, so the user can check dates and costs first.

These observations come from public pages. The personas are design hypotheses. No customer interviews or usability study were conducted.

## People and information architecture

Meera needs to confirm when her cover ends. Aarav, her agent, needs to compare quotes and monitor his target. Yogesh, the administrator, reviews claim evidence and authorises a sample payout.

The sidebar groups daily records under Overview, Policies, Claims, Customers and Agents. Analytics, Alerts, Calculator and Settings support those tasks. Search links the three records for Meera Shah. The bell and profile give direct access to alerts and account settings.

## From sketch to screen

The first wireframe reserves the upper area for key figures. The second uses aligned columns for comparing records. The third moves history into a side panel, keeping the decision buttons beside the evidence. The mood board combines deep blue, pale backgrounds and cyan actions. The strongest color highlights the next step. Status text remains visible without relying on color.

![Policy directory](screens/Policies.png)

## Walkthrough

A due-soon filter isolates CW-4821. The renewal shows the next term and separates ₹16,000 of base premium from ₹2,400 of add-ons. The confirmation gives a reference and an expiry date of 28 December 2027.

For claim CL-1048, the reviewer compares the invoice, patient identity and coverage dates. An incomplete invoice can return for correction. Once verified, the ₹42,000 bill is reduced by a ₹2,000 deductible. The reviewer sees the ₹40,000 amount again before confirming the simulated payment.

![Approval](screens/Approval.png)

## Responsive handoff

At 1440 px, the sidebar stays visible and the main content has room for two panels. At 768 px, the overview uses paired metrics and a full-width chart. At 375 px, shorter chart labels and stacked actions preserve the reading order. Use the compact renewal card as the pattern for future mobile detail views.

![Mobile overview](screens/Mobile.png)

## Verification and limits

The offline demo follows 31 connected states. The full design includes sample error and correction paths. Filters are preset and lists reset when revisited. No external services receive data. For development, replace fixed values with validated form state, enforce permissions on the server, supply accessible chart summaries and define loading, empty and failure states.

For a first usability test, ask a participant to find the next policy due, calculate the claim payout and locate an agent’s unpaid commission. Record incorrect selections and whether the participant can explain the confirmation screen without help.
