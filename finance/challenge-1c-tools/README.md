# Challenge 1c: Tools, MCP and approvals

Time: ~60 minutes (full-day Lab 3)

## Objectives

By the end of this challenge, you will have:

- ✅ An agent that analyses 12 months of account history with **Code Interpreter** and returns a chart
- ✅ The same agent connected to a remote **MCP server**
- ✅ A **human approval** step before every MCP tool call
- ✅ A clear view of which tools run in your code and which run in Foundry

## Context

One snapshot shows that UBL-1003 is CRITICAL today. The risk team asks a better question: **which signal warned us first, and how early?** That needs data analysis over time.

[account_history.csv](./account_history.csv) has one row per account per month, from December 2025 to November 2026. The last row for each account matches `loan_accounts.json` in Challenge 1.

The team also wants guidance on connecting Foundry agents to SharePoint and to remote MCP servers, for example a data warehouse. That guidance is in Microsoft Learn, and Microsoft Learn has an MCP server.

## Tools in this challenge

| Tool | Where it runs | Approval |
| --- | --- | --- |
| `check_account_signals` (Challenge 1) | In your Python code | Your code decides |
| **Code Interpreter** | In a sandbox in Foundry | Not needed. The sandbox has no network access |
| **MCP** (`microsoft_learn`) | On a remote server that someone else operates | `require_approval="always"` |

> [!IMPORTANT]
> Treat tool descriptions and results from a remote MCP server as untrusted input. They can contain hidden instructions. Allow only the tools you need with `allowed_tools`. Require approval for tools that write data or send data out. Never send customer data to an MCP server that you don't control.

## Choose your path

| Path | Use it when |
| --- | --- |
| **A. Run the script** (Steps 1 to 4) | `az login` works and you want to see the code |
| **B. Build it in the portal** (below) | You can't run `az login`, or you prefer to click. You build the same agent in the Foundry portal and get the same results |

Both paths use the same data, instructions, tasks and checks.

## Path B: Build the agent in the portal

> [!NOTE]
> Portal labels can change. If a label is different, choose the closest match. Ask your facilitator if you can't find a step.

### B1: Create the agent

1. In the [Foundry portal](https://ai.azure.com), open **your own** project (`<your-alias>-workshop`).
2. Select **Build → Agents**, then **Create agent**.
3. Name it `portfolio-analyst-agent` and select the **gpt-5.4** deployment. If you already kept this agent from Path A, open it instead. Saving creates a new version.
4. In **Instructions**, paste:

    ```text
    You are a portfolio risk analyst for Woodgrove Finance, a retail lender.
    - For questions about loan accounts, use the code interpreter and the file account_history.csv.
      It has one row per account per month. The columns are snapshot_date, account_id, product, days_past_due,
      emi_bounced (1 if the EMI bounced that month), bureau_score, credit_enquiries_90d and outstanding_inr.
      Show the numbers you used. Save every chart as a PNG file.
    - For questions about Microsoft products, use the microsoft_learn MCP tool. Give the link for each fact.
    - Never send account data to the MCP tool.
    Be concise.
    ```

### B2: Add Code Interpreter with the data

1. In **Tools**, select **Add**, then **Code Interpreter**.
2. Select **Upload files** and select [account_history.csv](./account_history.csv) from this folder.
3. Wait until the file shows as uploaded, then select **Save**.

### B3: Add the Microsoft Learn MCP server with approval

1. In **Tools**, select **Add**, then **Custom** (or **MCP server** or **Remote MCP**).
2. Enter these values:

    | Setting | Value |
    | --- | --- |
    | **Name** (server label) | `microsoft_learn` |
    | **Remote MCP server endpoint** | `https://learn.microsoft.com/api/mcp` |
    | **Authentication** | **None**. The server is public |
    | **Allowed tools** | Only `microsoft_docs_search` (clear the other tools if the portal lists them) |
    | **Approval** | **Always require approval** |

3. Select **Connect** (or **Add**), then **Save**. This creates a new agent version.

> [!IMPORTANT]
> Don't allow every tool and don't turn approval off. A remote MCP server is someone else's code.

### B4: Run Task 1 (Code Interpreter)

In the playground, paste:

> *Analyse account_history.csv for UBL-1003. Plot three panels over the 12 months: bureau score, credit_enquiries_90d and days_past_due. Draw the limits as dashed lines: 3 enquiries and 0 days past due. Then find the first month in which each signal broke its limit: credit_enquiries_90d above 3; EMI bounces in the last 6 snapshots (including this one) above 1; the bureau score more than 40 points below its value 3 snapshots earlier; days_past_due above 0. How many months of warning did the first signal give before days_past_due first went above 0? Save the chart as ubl1003_early_warning.png.*

The agent writes and runs Python. The chart appears in the chat, or as a file to download. Save it. Compare the answer with the table in Step 2.

### B5: Run Task 2 (MCP with approval)

Paste:

> *Search Microsoft Learn: how can a Microsoft Foundry agent search SharePoint documents and respect each user's permissions, and how does a Foundry agent connect to a remote MCP server? Give three short bullet points, each with a link.*

The playground stops and shows an approval card with the tool `microsoft_docs_search` and its arguments. Read the arguments. Check that they contain **no account data**. Select **Approve**. The answer has links to Microsoft Learn.

### B6: Reject a call

Ask the same question again. This time select **Reject** (or **Deny**). The agent must say that it couldn't search. It must not make up links.

### B7: Check the traces

Open **Traces** and find the approval request and the Code Interpreter call. Then ask: *"Which account has no days past due but broke its limits anyway, and in which months?"* The answer is **PL-1005** (see Step 4).

| Symptom | Fix |
| --- | --- |
| No **Code Interpreter** in **Tools** | Select **Add** and search for "code". If it's missing, Code Interpreter isn't available in your region. Ask your facilitator |
| The agent says it can't find `account_history.csv` | The file isn't attached to the Code Interpreter tool. Open the tool, upload the file again and save |
| No approval card appears | Open the MCP tool and set approval to **Always**. Save and start a new chat |
| The MCP tool shows an error | Check the endpoint `https://learn.microsoft.com/api/mcp`. Your network may block it. Ask your facilitator |
| No chart in the answer | Ask: "Save the chart as a PNG file and give me the download link" |

---

## Path A: Run the script

### Step 1: Review the code

Open [tools_agent.py](./tools_agent.py) and find:

- **`code_interpreter_tool()`**: attaches `account_history.csv` to a Code Interpreter sandbox.
- **`MCPTool(...)`**: connects to `https://learn.microsoft.com/api/mcp`. `allowed_tools` allows only `microsoft_docs_search`. `require_approval="always"` stops the agent before each call.
- **`INSTRUCTIONS`**: the rule *"Never send account data to the MCP tool."*
- **`run_with_approvals()`**: shows each `mcp_approval_request` and sends your decision back as an `mcp_approval_response`.
- **`save_generated_files()`**: downloads the chart that Code Interpreter makes.

### Step 2: Run the agent

```bash
cd finance/challenge-1c-tools
python tools_agent.py
```

**Task 1** asks which signal warned first for UBL-1003. The agent writes and runs Python in the sandbox. The chart is saved to `output/ubl1003_early_warning.png`. Check the answer:

| Signal | First month above its limit |
| --- | --- |
| `credit_enquiries_90d` above 3 | **July 2026** (4 enquiries) |
| EMI bounces in 6 months above 1 | September 2026 |
| Bureau score more than 40 points below 3 months earlier | September 2026 (694, against 741 in June) |
| `days_past_due` above 0 | October 2026 |

The credit enquiries gave about **3 months of warning** before the first unpaid EMI. Woodgrove's case history (CASE-2025-118) shows the same lesson.

**Task 2** asks a Microsoft product question. The agent stops and asks for approval:

```
[APPROVAL NEEDED] MCP tool call
  Server:    microsoft_learn
  Tool:      microsoft_docs_search
  Arguments: {"query": "..."}
  Approve? [y/N]
```

Read the arguments. Check that they contain **no account data**. Type `y`. The answer has links to Microsoft Learn.

### Step 3: Reject a call

Run the script again. At the approval prompt, type `n`. The agent must say that it couldn't search. It must not make up links.

### Step 4: See it in the portal

Run `python tools_agent.py --keep`. In the [Foundry portal](https://ai.azure.com), open **Build → Agents → portfolio-analyst-agent**:

1. Look at the **Tools** list. You see Code Interpreter and the MCP server.
2. Open **Traces**. Find the `mcp_approval_request` and the Code Interpreter call.
3. Ask in the playground: *"Which account has no days past due but broke its limits anyway, and in which months?"* The answer is **PL-1005**: credit enquiries went above 3 in September 2026 and the bureau score drop went above 40 in October 2026. This is the kind of account that an early-warning system exists to find.

Delete the agent when you finish, or keep it for the wrap-up demo.

## Extend it (optional)

- **Status heat map:** ask the agent to apply the status rules to every account for every month and draw a heat map. UBL-1003 turns WATCH in July and CRITICAL in September, before any EMI was unpaid.
- **Your own API:** add an **OpenAPI** tool for your loan management system, for example a read-only "get repayment schedule" call.
- **Your data platform:** connect a managed or self-hosted MCP server for your data warehouse. Keep `require_approval="always"` until you trust it.

## Talk about it

- Which tools would you allow without approval in production? Which tools must always need approval?
- Who approves? The person who chats with the agent, or a collections manager? Challenge 4 shows a manager approval in a workflow.
- How do you keep an audit record of approvals? Look at the traces from this challenge.

## Success criteria

- [ ] The chart shows the three panels and the limit lines (`output/ubl1003_early_warning.png` in Path A, or the chart in the playground in Path B)
- [ ] The agent reports that credit enquiries crossed their limit first, about 3 months before the first unpaid EMI
- [ ] The MCP call runs only after you approve it, and its arguments contain no account data
- [ ] When you reject the call, the agent doesn't make up an answer

## Learn more

- [Code Interpreter tool](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/code-interpreter)
- [Connect agents to MCP servers](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)
