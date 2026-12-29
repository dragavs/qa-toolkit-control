# QA Toolkit changelog

What changed in each version of the **Traction QA Toolkit (QA)**, newest first. Your version is on the extension's card in `chrome://extensions`.

**To update:** replace the files in your toolkit folder with the ones from the new zip. Then press the reload arrow on the extension's card in `chrome://extensions` and refresh Traction. Keep using the same folder, so your Email count stays.

## 1.10.0 - 29 Dec 2026

Auto QA's Role suggestion, and Replace Specific Title:

- **"CEO Office" is Staff.** It means someone working under a leader's office, with no level of their own. The same goes for "CIO Office" and "Chief Information Officer, Office".
  - Other words in the title still give the level: "Head of CEO Office" is Director, and "Manager, CFO Office" is Manager.
- **Replace Specific Title replaces the title when LinkedIn's adds a major department** (IT, HR, Customer Service, Sales, Marketing or Finance) that the default does not have. For example, "HR Data Center Manager" against the default "Data Center Manager". Before, the default was kept as "only more detail".

This update is optional for now: your current version keeps working.

## 1.9.0 - 23 Dec 2026

Auto QA's Role suggestion, and the Role that Replace Specific Title sets:

- **The owner level is the highest Job Role** ("Board Member, Owner, President, Founder"). It covers President (not Vice President), Founder, Co-Founder, Proprietor, Owner as a title of its own, and "Business Owner" as the whole title. For example, "President & CEO" and "Founder & CTO" are the owner level.
  - A product, project or process owner, an employee-owner, and an Owner beside a Manager are not. Pick those yourself.
- **An Executive Director of a department is C-Level**, for example "Executive Director, Organizational Strategy & Planning". **"Executive Director" on its own is the owner level.**
  - Beside a CEO, COO, CAO or CSO, and for Deputy and Non-Executive Directors, nothing is suggested. Pick it yourself.

This update is optional for now: your current version keeps working.

## 1.8.0 - 23 Dec 2026

Auto QA's Vertical and Role suggestions, and the Vertical and Role that Replace Specific Title sets, follow new rules:

- **The highest level is the Job Role.** The levels from lowest to highest: Staff, Manager, Director, Vice President, C-Level. Before, a title with two levels got no Role.
  - "VP Sales & Director" is Vice President, and "Vice President & CFO" is C-Level.
  - Any Chief is C-Level, for example "Chief of Staff" or "Chief Engineer", and so are short forms such as CFO, CTO, CIO, CEO, COO, CAO and CSO.
  - Owner-level titles still get no Role. Pick it yourself.
- **"Assistant" before a level is that level.** "Assistant Manager" is Manager, "Assistant Director" is Director, and "Assistant Controller" is Finance, C-Level. An assistant *to* someone, such as "Assistant to the Controller", is Staff.
- **A major department wins over Operations.** The major departments are IT, Customer Service, HR, Sales, Marketing and Finance. "IT Manager & Director of Operations" is IT, and "Director of Operations and Finance" is Finance.
- **Business Development is Sales**, unless another major department is named with it: "Marketing & Business Development Manager" is Marketing.
- **"Employee-Owner" is not the owner level.** "Employee-Owner, IT Manager" is IT and Manager.

## 1.7.0 - 22 Dec 2026

- **Replace Specific Title also sets the Job Vertical and Job Role.**
  - **When the LinkedIn title is put in,** they follow the LinkedIn title.
  - **When the Specific Title is kept,** they follow the Specific Title.
  - **If the title doesn't clearly name one department or one level,** that field is left as it is, and the message tells you, for example "Title replaced; set Role Director; Vertical left for you". Check both before you submit.
- **Risk Management and Risk Manager are suggested as Finance** when Risk is the only department in the title.
- **Replace keeps the Specific Title in fewer cases.** It now puts the LinkedIn title in for:
  - a Project, Program, Product or Account Director, Head or VP against a plain Director, Head or VP, as it already did for Managers;
  - a title for someone who works for a leader, for example "Chief of Staff / Executive Assistant to the CEO" against "CEO". Executive Assistant, Chief of Staff and Secretary count as a different job.

## 1.6.1 - 22 Dec 2026

- **Updating is easier.** When a new version is required, the "Update required" screen has a **Download** button for the new zip, with the steps to update under it.

## 1.6.0 - 22 Dec 2026

- **Auto QA's Vertical and Role suggestions are more accurate.** They use new rules and appear only when the job title clearly names one department or one level. When nothing is suggested, pick it yourself as usual.
- **Fixed:** titles with "Vice President" written out were suggested as C-Level. They are now suggested as Vice President. If you applied that suggestion before, check the Job Role on any lead you still have open.
- **Replace Specific Title keeps the Specific Title when LinkedIn only adds detail** and the highest level is the same. For example, Specific Title "IT Manager" and LinkedIn "IT Strategy & Digital Transformation Manager": the title stays "IT Manager". The box shows **Default title kept** in green.
  - A higher or different level, or a different job, is still replaced.
  - If the LinkedIn title is really another job, type it in yourself.
- "MIS" and "Management Information Systems" count as the same in the job title check.

## 1.5.0 - 12 Dec 2026

- **Replace Specific Title keeps the Specific Title when only the seniority differs.** If the LinkedIn title is the same job with a different seniority word (Senior, Junior, Lead, Principal, Staff, or a level such as II), the Specific Title is not replaced. For example, Specific Title "IT Manager" and LinkedIn "Senior IT Manager": the title stays "IT Manager".
- The LinkedIn title box shows **Default title kept** in green for these, instead of a red Conditional match.

## 1.4.0 - 1 Dec 2026

- **The toolkit can share who is using it with your team lead:** your Traction name, your Email counter and the toolkit version. It's sent at most every 10 minutes while a Traction QA page is open. Nothing about your leads is shared.
- While this is switched on, a line at the bottom of the panel says so: "Your name, Email count and toolkit version are shared with your team lead."

## 1.3.0 - 1 Dec 2026

- **The toolkit appears only on Traction's QA pages** (`traction.technologyadvice.com/qa/...`) and on LinkedIn profiles. It no longer shows on the rest of Traction.
- **A LinkedIn link you paste into the lead's record is fixed as it goes in:**
  - Company page: `/home/` or `/about/` is taken off, so `.../company/acme/about/` becomes `.../company/acme/`.
  - Lead's profile: a slash is added at the end, so `.../in/jane-doe` becomes `.../in/jane-doe/`.
  - This only happens when you paste (or drag in) a link, never while you type. Anything else about the link is left as you pasted it.
- **Auto QA says when the lead's first or last name is a single letter: INVALID: Other.** For example: `The last name is a single letter ("R") - INVALID: Other`.

## 1.2.2 - 20 Nov 2026

- "II" and "2" count as the same level in the job title check, so "Engineering Manager II" and "Engineering Manager 2" are a Match.

## 1.2.1 - 19 Nov 2026

- A Specific Title that has the company name in it is never a Match, since the company name comes off a job title. Replace Specific Title puts the clean title in.

## 1.2.0 - 19 Nov 2026

- The job title check follows the Master QA Decision Engine:
  - Another responsibility joined on with "and", "&" or "/" is Not a match.
  - The lead's company name after the LinkedIn title is set aside.
  - Other extra words, like "Regional", are a Conditional match, and the box turns red.

## 1.1.2 - 18 Nov 2026

- Clearing the Email counter's box, or typing something that isn't a number, leaves the count as it was. Use Reset to start again from 0.

## 1.1.1 - 17 Nov 2026

- A title with extra, different or broader responsibilities than the other is never a Match, for example "IT Team Manager" against "IT Manager". Replace Specific Title works on them, and the box turns red to be checked first.

## 1.1.0 - 17 Nov 2026

- The LinkedIn title is checked against the record's Specific Title: Match, Conditional match, Insufficient information or Not a match, with the reason. On a Match, Replace Specific Title leaves the record's title as it is.
- Fixed how the Specific Title field is found.

## 1.0.0 - 9 Nov 2026

- First version: Email Counter, Lead lookup (Copy), LinkedIn title, Auto QA and Start Queue, with the remote on/off switch.
