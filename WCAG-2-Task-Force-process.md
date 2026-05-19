Contents:
- [Overview](#Overview)
- [Weekly tasks](#Weekly-tasks)
  * [Facilitators](#Facilitators-manage-incoming-issues-and-the-board)
  * [Participants](#Participants-review-the-board)
  * [Meetings](#Meetings)
    - [Standing Agenda](#Standing-Agenda)
- [Project board](#Project-board)
- [Approval process for changes](#Approval-process-for-changes)
  * [Levels/labels of issue/change](#levelslabels-of-issuechange)
  * [Errata changes](#Errata-changes)
  * [Email template](#Email-template)
- [GitHub issue triage](#GitHub-issue-triage)
- [Post-WG review](#Post-WG-review-actions)
  * [Quarterly errata update actions](#Quarterly-errata-update-actions)

# Overview

The [WCAG 2.x Backlog Task Force](https://www.w3.org/WAI/about/groups/task-forces/wcag2x-backlog/) (TF) predominantly works on informative supporting material for the [Web Content Accessibility Guidelines](https://www.w3.org/WAI/standards-guidelines/#wcag2) 2.0, 2.1, and 2.2.  The TF supports the deliverables of the [Accessibility Guidelines Working Group](https://www.w3.org/WAI/about/groups/agwg/) (AGWG).  TF members are drawn from the AGWG, but feedback, drafts, and other contributions are welcome from all.

Compared to other task forces, substantially more issues exist, and a greater number of new issues are created, so we have tried to optimize the process for efficient and transparent working. 

Most of the work gets done on GitHub; if there is an impasse, or decisions needed by AG, it will be escalated to a WG meeting.

![Process overview diagram, explained below.](https://github.com/w3c/wcag/assets/216630/4e36093d-82d0-4b18-bb70-400cac6d908e)

As a very brief overview:
- Issues or Pull Requests (PRs) are raised.
- Members may personally comment on issues.
- Someone takes on issue/PR as an assignment.
- When drafted, the Task Force reviews it and typically makes suggestions that are reviewed asynchronously and at TF meetings.
- If  there is not general support, it goes back to Draft (and where there is no clear direction, may go back to In progress.
- When agreed by TF, it goes into a queue for the WG to review it.
- The TF attempts to address feedback, while resisting scope creep; new issues may be raised in response.
- If approved by the WG, it is merged or closed; if there is not sufficient support, it may be revised by the TF and put through another review period.

# Weekly tasks

## Facilitators manage incoming issues and the board

1. Review the new issues (both), PRs (Patrick?), and discussions (co-facilitator?) opened during the week, perform a light triage, add labels or comments as appropriate. See [Issue triage](#github-issue-triage) for a breakdown.
1. Monitor stale items on the board and encourage the progression of issues, both in emails to the group and direct contact with individuals, either in the meeting or asynchronously.
1. Assess the items in **Draft**. Where a PR is commented as closing an issue (e.g., “Closes #issueNumber”) the PR should be add to the Project, and the Issue should be removed.  If the PR does not close the issue, both the PR and Issue remain on the Project board.
1. For new techniques, ensure the filenames do not include a suffix and number. For instance, if someone creates aria26.html about using aria to do X, rename it to something like using-aria-to-do-X.html.
1. Prepare and distribute agenda for Friday call, which typically does not deviate from the [Standing agenda](#standing-agenda) outlined below.
1. Handle the merging of WG-approved PRs, and the recording of errata (see [Post WG-review actions](#post-wg-review-actions)).
1. Periodically review GitHub Issues, typically outside the Project, labelled with certain criteria (e.g., “Inactive, close soon”).  Issues that do have not been replied in over a year may be closed _without_ adding labels.
1. Check that issues closed on the repo are properly captured in the project (i.e., Add the project), where effort of TF members was involved (e.g., search for “is:issue is:closed no:project”, and where no PR is in milestone column).

## Participants review the board:

1. Examine the **To Do** issues on the project board.
   1. If they see one they are interested in, self-assign it.
   1. When they begin working on it, change its status to **In Progress**.
1. Shepherd PRs they created to completion, including incorporating feedback from WG review.
   1. When ready to be reviewed by the group, change status to **Drafted**
   1. Label them as _Bug Fix_, _Editorial_, or _Substantive_.
1. Review and comment on other’s items with a **Drafted** status, including self-assigning as a Reviewer.

## Meetings

1. Appoint a scribe (typically a TF facilitator or staff).
1. TF facilitators will follow a prepared agenda, or where there is not one prepared, use the following standing agenda.
1. Consider time-boxing each issue, with an objective to arrive at an action (e.g., incorporate minor changes and move to **Ready for approval**, incorporate feedback and revisit next week, outline plan, etc)

### Standing Agenda

1. Announcements
   1. Poll TF members if need to reserve time on call (for items not in ‘For Discussion‘ or at top of ‘Drafted’) 
1. Review ‘For discussion’ items.
   1. Generally, top to bottom
1. Review ‘Drafted’ items (45 min), either:
   1. Move back to **In progress**, with more work to do; or
   1. Move to **Ready for approval**, if there is general agreement the issue is sufficiently resolved; or
   1. Leave in **Drafted**, if only minor tweaks exist and are being undertaken, or discussion was not concluded satisfactorily.
1. ‘In progress’ items flagged at top of call.
1. Review [issues closed](https://github.com/w3c/wcag/issues?q=is%3Aissue+is%3Aclosed+sort%3Aupdated-desc+no%3Aproject) and [project items closed](https://github.com/w3c/wcag/issues?q=is%3Aissue+is%3Aclosed+sort%3Aupdated-desc+project%3Aw3c%2F56+).
1. Time permitting, review ‘To do’, and other items of interest to participants, including open discussions.

[Meeting information](https://www.w3.org/groups/tf/wcag2x-backlog/calendar/)

## Post TF meeting

1. Scribe distribute notes from meeting to TF list: [public-wcag2-issues@w3.org](mailto:public-wcag2-issues@w3.org).
1.  Biweekly on Mondays, compile and distribute **Ready for approval** items and **Fully reviewed** Bug fixes for AG information (see Approval process for change, below); move “Ready for approval” items to “Sent for WG approval”.

# Project board

The Project board (board) uses the following columns for managing the status of issues/PRs:
- **To do:**  Items picked by the facilitators to prioritize items from the backlog.
- **In progress:**  Items being worked-on; should already be assigned to someone.
- **Drafted:**  Items ready for TF review (i.e. Issues and PRs ready to discussed at a synchronous meeting).
- **Ready for approval:**  Items queued for AG approval.
- **Sent for WG approval:**  Items added to the email to the working group for approval.
   * Items stay in this column for two weeks, and are moved during the two week window or when finished.
- **For discussion:**  Critical WG member feedback, to be discussed at a synchronous meeting.
- **Fully reviewed:**  Items ready to be merged (or, the in case of _Response Only_, to be modified to “Official Working Group Response”).  These items will be listed in bi-weekly mail out, and then moved to Done.  This includes:
   * Issues/PRs reviewed by the AG.
   * Bug fixes agreed on by the TF.
   * Response-only items that are considered non-controversial
- **Errata for quarterly refresh:** Class 1 and 2 w3c changes, or class 3 changes which the WG supports for corrections (typically published on a semi-annual basis).
- **Future version updates:** Substantive normative errata that will accumulate until the the WG releases a new WCAG 2 version
- **Done:**  Everything merged or completed.

Generally issues/PRs go from left to right, but may go back one or more steps if they need adjustment.

# Approval process for changes

- Send a summary email every two weeks (generally on a Monday).  See [Email template](#email-template).
  * Email the [AG list](mailto: w3c-wai-gl@w3.org).
  * Any follow-up discussion should be on the TF list only.
  * Each email contains all the items up for approval, and all the items merged since the last email (both Bug Fixes and approved Editorial and Substantive changes).
- Each change is categorized into one of the five “Levels of issue/change” below.
- The non-normative ‘bug fixes’ category and the TF Response-only issues are listed under 'Resolved'. Such bug fix PRs and TF responses can be closed as each is added to the email.
- AG has two weeks to comment on the other PRs and issues.
- We will aim to deal with as much as possible asynchronously.
- The Friday meeting may be time-boxed to discuss initial feedback.  The TF may make updates to improve the chance of approval.
- Issues/PRs which have had at least three people give a thumbs-up or review (either through the GitHub assign/review process or discussed on a Task Force call), and for which no concrete objections remain, will be considered to have consensus.
- Anything which cannot be resolved (get consensus) in the GitHub thread will be placed on the **For discussion** column and addressed in a TF meeting.
- Any proposed changes to the specification will be tagged as ErratumRaised.

## Levels/labels of issue/change
The Task Force conceives of changes at various levels, and use a number of labels in github to categorize proposed changes.

- **Normative invisible bug fix:** Any proposed change to the TR space that does NOT cause any visible change to the wording or presentation of the specification itself is tagged as both "Bug Fixes" and "Normative". However, it is not tagged with "ErratumRaised", because the change is not presented to users. As such it does not need to be included in the errata list for WCAG, and these changes can be incorporated without delay. These are fairly rare, and almost exclusively motivated by resolving technical debt.

- **Errata:**  Any proposed change to the wording or presentation of the specification itself is tagged as "ErratumRaised". Normative and non-normative parts of the specification can both be tagged as errata.  An obvious typo in the normative text that does not alter meaning is an erratum (and so labelled both "Normative" and "ErratumRaised").  Changes to examples or notes within the technical standard are tagged with "Erratum Raised", but do not constitute normative changes, so also get the "Non-Normative" tag.  They still go through a specific adoption and merge process, and also need to be added as errata (see Errata changes, below).

  - **Normative:**  Changes to the normative text of the specification, as defined in [5.1 Interpreting Normative Requirements](https://www.w3.org/TR/WCAG22/#interpreting-normative-requirements), which would individually be escalated to the chairs as a Normative change and go through a CFC process.  The working group recently worked through a process to differentiate the scope of when a normative change is classified and reported as an erratum versus the scope when the change exceeds an erratum and is queued to be part of a new version of the specification (see Errata changeds, below).

  - **Non-Normative:** Changes to the non-normative text of the specification. **Introductory material, appendices, sections marked as “non-normative”, diagrams, examples, and notes are _not_ normative.** Such changes are still listed as errata and go through a separate process than informative guidance that is not part of the specification (e.g., understanding documents, techniques).

- **Substantive informative:**  Changes that meaningfully add or alter existing _informative_ guidance are labelled as "Substantive".  New techniques, new sections in documents, concepts being added or emphasized.  This includes if there is a total restructuring of an informative document so that it might not be obvious to a casual observer that meaning has not changed.  As well, any previously proposed substantive changes which received divergent feedback and have been redrafted.

- **Editorial informative:**  Improvements to informative guidance that are not intended to alter interpretation are labelled as "Editorial".  This covers re-phrasing that clearly does not change meaning, but aims to improve readability or understanding of informative documents.  Examples include adding headings, minor changes to sentences, or reordering existing sentences or paragraphs.  This includes previously proposed substantive or editorial changes approved by AG and for which only minor changes were needed to be resolved.

- **Bug fix:**  For informative documents, trivial editorial corrections (e.g., typos, spelling, subject-verb agreement, punctuation), style consistency, code syntax corrections, broken links, technical debt changes (changes made to reduce maintenance overhead), etc., will be labelled as "Bug fixes" and reported in the review period, but the work will be done as the fixes are okayed by the task force.

- **Response-Only:**  Draft comment on an issue that does not result in a change to non-normative content or interpretation. The item is given a label of "Response-Only". We now have two tiers of response-only actions:
  - **Draft Working Group Response** for items more likely to need WG response. The established process for this is that the words "Draft Working Group Response" appear in bold at the top of the comment that contains the proposed response.  Typically the response is not in the first person, but is written as if coming from the working group. We are now providing a single-line conclusion, plus a Rationale section.
  - **TF Response** for items that should be reviewed by the task force. These are kept brief, and are labelled in "Proposed TF response". Once the TF agrees, it is changed to "TF response", and the larger working group is only be notified of the closed issue, in the same way as resolved bug fixes.

## Errata changes

The W3C divides its erratum process (see [6.2.3. Classes of Changes](https://www.w3.org/policies/process/#correction-classes)) between what it terms “editorial” and “substantive”.  These closely match the [WCAG errata document](https://www.w3.org/WAI/WCAG22/errata/), and fairly closely match the labels used on the Project Board _when used in combination with the Errata or ErratumRaised labels_.

- Editorial changes are those that involve either “No changes to text content” (fixing broken links, style sheets, or invalid markup) or “Changes that do not functionally affect interpretation of the document” (such as fixing and clarifying non-normative content, and fixing typos and grammatical errors that would not alter someone's interpretation of the requirement).

- Substantive changes are those that _may_ affect conformance, by making something more or less ambiguous, or altering whether a specific situation is or is not in conformance.  (The W3C process also includes the addition or removal of requirements under substantive; however, this is completely out of scope for the TF.)

Beyond the W3C and WCAG process, it is important to emphasize that the TF contemplates changes in three scenarios:
1. Changes to non-normative documents (Understanding, General and Sufficient Techniques).
1. Non-normative changes to normative documents (“Introductory material, appendices, sections marked as ‘non-normative‘, diagrams, examples, and notes”, see [5.1 Interpreting Normative Requirements](https://www.w3.org/TR/WCAG22/#interpreting-normative-requirements)).
1. Normative changes to normative documents.

Taking these two concepts together helps understand which changes are listed on the Errata page, and how they become approved and published.

| Errata section | Informative docs | Informative parts of normative docs | Normative parts of normative docs
| ------------- | ------------- | --- | --- |
| Editorial | Not listed in errata  | **Listed** in errata | **Listed** + CFC |
| Substantive | Not listed in errata | **Listed** + CFC | **Listed** + CFC |

All perceivable changes to the [TR specification](https://www.w3.org/TR/WCAG22) will be added to the [Errata](https://www.w3.org/WAI/WCAG22/errata/) document. Changes to informative documents, such as [Understanding](https://www.w3.org/WAI/WCAG22/Understanding/) and [Techniques](https://www.w3.org/WAI/WCAG22/Techniques/) are not listed in the Errata document.

Items in the 'Errata for refresh' project column will be incorporated into the editor's draft quarterly, after a CFC. Small editorial changes to informative parts of normative documents do not actually need to be included in the CFC process, but generally we do out of an abundance of caution. Any kind of change to the TR except clear technical gaffs (broken links, broken CSS, broken code) can only be published as part of a date-stamped re-publish. This includes non-normative changes to the TR document. Going forward, the intention is to do a semi-annual republish of the document.  Where substantive corrections exist, they are held in the Future version updates column.
> Substantive corrections are ... not to be considered normative until a new Recommendation is published following the [process to revise a Recommendation](https://www.w3.org/policies/process/#revising-rec).

Any form of correction for the normative document will be listed in its appropriate category on the errata page as soon as it is approved by the working group (through a CFC for most of these changes).  It has not been clarified whether these appear in the editor’s draft.

***Important:***  The “Substantive” label, when used alone (i.e, without “errata“ or “normative”) in the Task Force GitHub process is _not_ intended to equate to [Substantive Errata](https://www.w3.org/WAI/WCAG22/errata/#substantive) in the errata document, nor what the [W3C Process Document](https://www.w3.org/policies/process/) describes as [substantive changes](https://www.w3.org/policies/process/#revised-rec-substantive).  This is because we use the same classification for informative documents.  So “Substantive” with “Understanding” or “Technique” denotes a change that can be implemented as soon as it receives WG approval.

## Email template

Subject: `WCAG 2 proposed changes (review by [DATE])`

```
This email outlines the updates proposed and implemented by the
WCAG 2 Task Force. It provides a two-week window for Working Group
members to review non-normative WCAG 2 updates, and consists of
changes in several categories.

# How to provide feedback on the following changes

1. Give a thumbs up on the Pull Request description to agree.
   We are looking for at least four +1 votes (activating the 👍 emoji)
   for substantive or errata changes.

2. Or provide feedback in the conversation thread to request changes.

* Based on feedback, changes will be merged or brought back for another review
* For proposed draft responses to issues, give a thumbs up or comment
* If you spot a problem with an implemented bug fix, open a new issue



## Proposed normative changes

The Task Force has identified the following normative changes
(including both substantive and editorial changes).

These are listed here to initiate a normative review process.
They will be added to an upcoming call, and if the attending working group
members are in general agreement, they will go through a formal
Call for Consensus (CFC) process.

* [Issue name] #1234 [Link to issue in github]

[OR: None this cycle]




## Proposed substantive non-normative changes
(changes that meaningfully add or alter existing non-normative 
guidance)

* [Issue name] #1234 [Link to issue in github]

[OR: None this cycle]




## Proposed editorial non-normative changes
(small improvements to language intended to clarify existing guidance)

* [Issue name] #1234 [Link to issue in github]

[OR: None this cycle]




## Proposed responses to issues (for which we are not going to create a PR)

* [Issue name] #1234 [Link to issue in github]

[OR: None this cycle]



# Implemented bug fixes

The following fixes - including trivial editorial and technical corrections
such as typos and broken links - have been incorporated since the last
email to the group.

* [Issue name] #1234 [Link to issue in github]

[OR: None this cycle]



# How to participate in future task force work

- Attend the Friday call https://www.w3.org/groups/tf/wcag2x-backlog/calendar/
- Participate asynchronously in GitHub discussions https://github.com/w3c/wcag/discussions
- Self-assign issues on the project board https://github.com/orgs/w3c/projects/56/views/1
- Subscribe to Listserv:  public-wcag2-issues@w3.org

# Completed changes

A table showing all merged changes by date: https://github.com/orgs/w3c/projects/56/views/7
```


# GitHub Issue triage

Any member of the TF can triage new or existing [Issues on GitHub](https://github.com/w3c/wcag/issues).

This entails one or more of the following:
1. Adding an issue to the project.
1. Deciding if an issue can be closed directly.
1. Deciding if task force attention is needed.
1. Adding an initial (maybe generic) response.

## 1. Adding an issue to the project

In all cases, our process is to assign the issue to the project, to capture the fact a TF member acted on the issue.  So the first step is always:

- Click on the “Projects” gear icon and select “WCAG 2.x” (if it is not already selected).  This step adds the Issue to the Project Board with ‘No status’.

![Screenshot of the Projects field in the sidebar of a GitHub issue page, showing the WCAG 2.x project in the list](https://github.com/w3c/wcag/assets/14298245/00ab17f3-5628-4f0e-915a-963e2e18ba13)

## 2. Closing issues directly

There are a number of situations where it may be determined that an issue does not require changes to any documents in order to be resolved.  

### Issue is not an issue

Some issues are obviously opened by accident, or contain nothing that needs to be acted on.  For anything of this nature, choose the dropdown beside the ‘Close’ button and select “Close as not planned”.

![Screenshot of the Close issue button near the bottom of a GitHub issue page, with the adjoining arrow expanded to show the menu items Close as completed and Close as not planned.](https://github.com/w3c/wcag/assets/14298245/a7a18321-e8ca-46a2-95dd-49f5b403287b)

### Issue appears resolved (skip if new issue)

Some older issues may have been effectively resolved but not closed.

#### Issue contains “Official Working Group response” (not “draft”)

1. Ensure it is labelled with ‘Response-Only‘ if appropriate.
1. Choose the ‘Close’ button (the default option is Completed).

#### Issue appears to be addressed

1. If an Issue has a related PR that has been merged (e.g., the PR is cited in the Issue):
  1. Validate that the PR addresses the issue (and not just part of it).
  1. Validate that the change has been published on WCAG 2.2.
  1. Click ‘Close’.
1. If the issue appears to be resolved:
  1. Write a comment such as “This issue is resolved (no longer exists) in WCAG 2.2”
  1. Click ‘Close‘.

### Unclear if resolved (skip if new issue)

Sometimes it’s unclear if the informal responses of participants have fully resolved the issue, either from lack of response by opener/owner, or by the passage of time.  If in doubt, we recommend closing with an option for the user to reopen.  But if on balance you consider the issue may be unresolved, give the owner a chance to respond.

1. If the issue seems addressed, comment: “@[owner], the issue appears to be addressed in the comments, so we are closing this issue.  Feel free to reopen and add additional information if you feel this is not resolved.”
1. If the issue is just stale or the status seems unclear:
   1. “@[owner], is this still an issue?  Please provide any update, or close if it is no longer an issue.”
   1. Set label as ‘Inactive, close soon’.

### Issue is dupe, stale or will not be acted on

If an issue is a duplicate of another issue, is old and seems to have no point (stale), or will otherwise not be acted on:
1. Write a short comment (e.g., “Duplicate of #”).
1. Choose ‘Close as not planned’ as in prior case.

### Issue thread is very stale

Issues that have not had any active conversation may be closed directly.  Anyone in the issues thread is welcome to reopen or create a new issue.

## 3. Deciding if task force attention is needed

In most situations, the issue will need action by the Task Force.

1. Categorize the issue with labels, using the following:
  1. If it is specific to a success criterion, add that SC’s label.
  1. Add labels for the kind of content (e.g., “Understanding”, “Techniques”).
    - At this stage, it is better _not_ to label for the nature of the change (e.g., ‘bug fix’, ‘editorial’, ’substantive’), since these label tends to get added after something has been drafted.
1. Under the ‘Projects’ gear icon select ‘WCAG 2x’ (if it was not already selected).  This adds the issue to the Project Board as ‘No status’.)

![Screenshot of labels field in the sidebar of a GitHub Issue page.  Labels pertaining to WCAG success criteria are visible in the list below the textbox.](https://github.com/user-attachments/assets/152be2a8-4d55-47c5-9d7f-16fb9aeefa8d)

## 4. Adding an initial response

Adding the labels to an issue provides some indication to the issue opener that the issue has been seen.  It may also be useful to add a generic response, such as:  “Thank you for opening the issue. It has been added to the WCAG 2 TF project for consideration.”

If you do not feel the issue is clear enough, feel free to request clarity from the issue opener.

If the issue seems timely and in your opinion needs action by the working group, you may immediately change ‘No status’ to ‘To do’, under ‘Projects’ (in the issue listing, below ‘WCAG 2.x’) by using the Board.

If you are interested in the issue, you can also assign it yourself.

# Post WG-review actions
Once the review period for the WG has elapsed, the following occurs:
1. Review all issues and PRs in the Sent for WG Approval column a final time, looking for comments or missed problems. Either resolve or move to For Discussion for additional consideration
1. Confirm if any are errata, which do not get merged yet, and move those to the appropriate column.
1. For any new techniques, confirm the appropriate number and adjust both the technique name and the pointer from Understanding documents.
1. Merge each supported PR and delete the branch.
1. Edit any Reponse Only issues to make them "Official" instead of "Draft", and close issue, where appropriate.

## Quarterly errata update actions
1. Create a new PR to update the 2.2 and (where applicable) 2.1 errata documents with each of the items in the quarterly errata column (and re-assess the categorization of each item visa vis the w3c change levels).
1. Prompt Alastair to issue a CFC covering the items in the column
1. Once the CFC has passed, double check with Ken before beginning the process of merging each of the items (he may request a delay on the errata document update itself)
