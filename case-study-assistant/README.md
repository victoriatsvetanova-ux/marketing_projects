# Case Study Assistant

A tool that turns a customer interview transcript into a case study built around its strongest moments, with a social post and carousel ready to promote it. The customer's approval is built into the process.

All companies, people and figures in the examples are fictional.

## Why I built this

I'm Victoria Tsvetanova, a B2B marketer with nearly nine years of experience across finance and SaaS companies. In every role, case studies were part of my work: reaching out to the customer, preparing the questions, running the interview and turning it into a written story.

I love this part of the job. Talking to customers and showing the difference our product or service has made for them is some of the most rewarding work in marketing. But it takes a long time from start to finish, and it gets overwhelming when several case studies are running at once.

Two parts slow me down the most. One is hunting through a long transcript for the most impactful moment. The other is chasing the customer for sign-off. This tool doesn't remove the chasing, but it makes the first send quick: one PDF and a ready-written approval email.

I like using AI to find ways to make my work easier and more efficient, as long as I keep the final say. So the Case Study Assistant does the slow work around the conversation, not the conversation itself. Quotes and figures are checked against the transcript, and nothing can be published until the customer's approval is recorded.

It's designed for customer and product marketers at B2B companies.

## How it works

Four steps, each on its own screen with Back and Next buttons.

1. **Interview.** Paste the transcript and enter the customer and the product. If the transcript has no figures showing impact, performance or results, a pop-up offers to go back and add metrics or continue as it is.
2. **Story.** See what to lead with and the strongest moments, each with a short reason why it works. Edit the case study text.
3. **Social.** Edit the social post and the carousel. The last slide is a call to action with an editable button and an optional link. The first slide's colour can be changed, as can the text font (Montserrat, Helvetica, Arial or Times New Roman) and text colour. A logo can be added, and an optional visual can go below, above or beside the text, which can be moved to line up with it.
4. **Approval.** Download one review PDF with the case study, post and carousel wording. Copy the approval email, whose subject reads "For approval: [customer] x [product] Case Study". Record the customer's reply. The final downloads unlock once it's approved.

## Decisions I made

These came from my experience, and in several cases changed what Claude first suggested.

- **Approval covers the whole piece.** Claude first proposed approving each quote and claim separately. In my experience customers review the whole piece, and item-by-item approval takes more of their time for little benefit.
- **No follow-up questions for the customer.** Claude first proposed rating the interview and drafting follow-up questions. Customers have already given their time, so I changed it to highlight what the interview already does well.
- **A clear email subject.** When several case studies are running with different vendors, the customer and product in the subject line make each one easy to tell apart.
- **A warning when there are no metrics.** A case study without results is much less convincing, so the tool says so before it starts, but leaves the decision to the user.
- **Every carousel ends with a call to action.**

## How it protects accuracy

- Highlighted quotes must appear word for word in the transcript, or they are flagged.
- Figures that don't appear in the transcript are flagged before the customer sees them.
- Downloads of the final post, case study and carousel stay locked until approval is recorded, and any change to the wording resets it.

These checks catch mismatches in wording and numbers. They can't judge whether something is fair or in context, so a person still needs to read everything.

## Responsible use

The demo uses fictional data only. Real customer interviews are sensitive. When the tool generates a draft, the transcript is sent to Claude, so anyone using it for real work should check their company's policy and the customer's consent first.

The copy in this repository doesn't send anything anywhere. It can't generate new drafts, because that step only runs inside Claude. Progress, the logo and the visual are saved in the browser only.

## Try it

Download `index.html` and open it in a browser (it needs internet for fonts and PDF export). It opens with a prepared fictional example that you can click through.

Two sample transcripts are included:
- `sample-transcript.txt` has measurable results.
- `sample-transcript-no-metrics.txt` has none, so it triggers the warning.

## How I built it

I built it by working with Claude over a conversation: I described the problem and the workflow, Claude wrote the code, and I tested it and decided what to change. The design decisions above are mine.

### Testing so far

I checked the steps, the approval lock, the no-metrics warning, the PDF downloads and the logo, visual and text controls in a browser. The AI step was tested with a stand-in response, not yet with a range of real-style transcripts. That is the next thing to do, and I'll record what Claude gets wrong.

## Limits

- The code checks quotes and figures only.
- The approval email isn't sent by the tool. The PDF is attached by hand and the reply recorded by hand.
- The no-metrics warning is a simple pattern check, so it can miss unusual wording.
- Only the first slide's colour can be changed, and dragging the text works with a mouse, not touch.
- Live generation only works when the page is run inside Claude.

## Next improvements

- Run more fictional transcripts through it, including vague and unhappy customers, and record where it fails.
- Track several case studies at once, with the approval status of each.
- Create other assets from the same interview, such as a sales one-pager or a nurture email.
- Let all slide colours be edited.

## Feedback

Suggestions are welcome. Open an issue at https://github.com/victoriatsvetanova-ux/marketing_projects/issues/new.
