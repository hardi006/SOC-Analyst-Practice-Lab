# SOC Analyst Practice Lab | The Second Sign-In

[Launch the live lab](https://soc-lab-second-sign-in.unitedmorningglory16.chatgpt.site/) · [Read the case PDF](SOC-Analyst-Practice-Lab.pdf) · [Explore the event log](events.csv)

Two sessions use the same finance account. A new rule tries to forward invoices outside the company. Can you identify which session created the rule and determine whether an invoice actually left?

This 15-minute exercise introduces Security Operations Center (SOC) analysts to alert triage. All nine events are fictional. The lab runs in a browser and uses no live account data.

[![The live lab with its sign-in timeline, event log and triage questions](soc-lab-preview.jpg)](https://soc-lab-second-sign-in.unitedmorningglory16.chatgpt.site/)

## Try the investigation

1. Click **Start here** and compare the devices in E01 and E03. Which one does the owner usually use?
2. Find the rule creation event. Search for its session ID and pin related records. Clear the filters to see the full timeline.
3. Check the recipient and delivery status of each message. Read the owner's callback before deciding whether to escalate.
4. Answer the six questions in **Triage**. Select **Check answers** to see your score and the reasoning behind each answer.
5. Open **Handoff** and write a short incident note. Download it before refreshing the page. Your pinned evidence appears in the text file.

After writing your note, compare it with the [sample incident report](incident-01.md). The PDF answer key begins on page 6.

## Run locally

Choose **Code** and **Download ZIP**, extract the archive, and open `index.html` in a browser. Keep the PDF in the same folder so the **Case PDF** link works. No installation, account, or API key is needed.

## How it works

- [index.html](index.html) contains the HTML, responsive CSS, JavaScript, simulated records, and quiz explanations.
- [events.csv](events.csv) contains all nine records for spreadsheet practice. You can also export filtered results directly from the lab.
- Answers and notes stay in the browser tab. The lab does not send them to a server. The quiz is intended for self-study and its answer key is visible in the source.

## Further reading

[Microsoft Learn on investigating suspicious inbox forwarding rules](https://learn.microsoft.com/en-us/defender-xdr/alert-grading-playbook-inbox-forwarding-rules)
