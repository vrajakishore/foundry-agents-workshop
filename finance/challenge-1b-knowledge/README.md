# Challenge 1b: Ground the advice in policy

Time: ~60 minutes (full-day Lab 2)

## Objectives

By the end of this challenge, you will have:

- ✅ A **Foundry IQ knowledge base** with Woodgrove's collections policy, restructuring guideline and case history
- ✅ The **Collections Advisor Agent** connected to the knowledge base
- ✅ Answers that name the right procedure, approver and similar case, with citations

## Context

In Challenge 1, the advisor used only its instructions. It can say "escalate the account". It can't say "follow COL-PRC-05, offer option RS-B and ask the retail credit risk manager to approve it", because that information is in Woodgrove's documents.

The [knowledge](./knowledge) folder has three fictional documents:

| File | Contents |
| --- | --- |
| `woodgrove-collections-policy.md` | Signals, status rules, procedures COL-PRC-01 to 05, conduct rules, approval matrix, data and fairness rules |
| `woodgrove-restructuring-guideline.md` | Payment plan eligibility, options RS-A to RS-C, documents and approvers |
| `woodgrove-case-history.md` | Five past cases with their signals, actions, outcomes and lessons |

**Foundry IQ** gives your agent a knowledge base in Azure AI Search. The knowledge base plans the query, searches the documents, reranks the results and returns passages with sources. The same pattern works for policy libraries in SharePoint, with each user's permissions.

## Choose your path

| Path | Use it when |
| --- | --- |
| **A. Foundry IQ in the portal** (recommended) | Your administrator completed section 4b of [PREREQUISITES.md](../../PREREQUISITES.md) for the finance track |
| **B. File Search** (fallback) | Foundry IQ or the search service isn't available to you, or Path A fails and you can't fix it in 10 minutes |

Path B has two ways to do the same thing. Choose one:

- **B1. In the portal:** you create the agent `collections-advisor-kb-agent` yourself and upload the three documents.
- **B2. In code:** one script creates the same agent, tests it and deletes it.

**Stuck in Path A?** Stop at the step that fails and switch to Path B1. You don't need to undo anything in Path A. Both paths end with an agent that answers from the same documents, and the checks in Step 6 and in the success criteria are the same.

---

## Path A: Foundry IQ in the portal

> [!NOTE]
> Portal labels can change. If a label is different, choose the closest match. Ask your facilitator if you can't find a step.

Get these values from your facilitator:

- The search service name, for example `contoso-workshop-search`
- The storage account name, for example `contosoworkshopkb`
- The container name: `woodgrove-knowledge`

### How the pieces fit

You create three things. Each one builds on the one before.

| Step | You create | What it is |
| --- | --- | --- |
| 1 | **A connection** to the search service | Lets your project use the shared Azure AI Search service |
| 2 | **A knowledge source** | Points to the blob container, then chunks, embeds and indexes the three documents |
| 3 | **A knowledge base** | Combines knowledge sources with a model that plans the queries. Agents call this |

Name everything with your alias, for example `asha-woodgrove-docs` and `asha-woodgrove-kb`. All participants share one search service, so a name without your alias can clash with a colleague's.

### Before you start

- [ ] You are in **your own** project and the **New Foundry** toggle is on.
- [ ] **gpt-5.4** is deployed in your project (**Build → Models**). The knowledge base uses it to plan queries.
- [ ] You have the search service name, the storage account name and the container name `woodgrove-knowledge` from your facilitator.
- [ ] If the embedding model step comes up and you have no embedding model, deploy `text-embedding-3-small` first (**Build → Models → Deploy a base model**).

### Step 1: Connect the search service to your project

1. In the [Foundry portal](https://ai.azure.com), open **your own** project (`<your-alias>-workshop`).
2. Select **Build** in the top menu, then the **Knowledge** tab.
3. Select **Connect** (or **Create a knowledge base**). From the list, select the search service that your facilitator named.
4. If the portal asks for authentication, select **API key**.
5. If the portal shows **Setting up secure access** instead, wait. It gives your project's managed identity two roles on the search service: **Search Service Contributor** (to set up your knowledge base) and **Search Index Data Contributor** (to build and search it). Each role shows a green check when it's done. This takes about a minute.
6. Select **Connect** if the button is still there. The search service now appears on the **Knowledge** tab.

> [!NOTE]
> Giving these roles needs the **Owner** or **User Access Administrator** role on the search service. If a role stays on the spinner or shows an error, tell your facilitator. They can assign the roles to your project's managed identity in the Azure portal (**Search service → Access control (IAM)**), or give you the API key. Then continue with Step 2.

> [!TIP]
> If the list is empty, the search service is in another subscription or doesn't support agentic retrieval (the Free tier doesn't). Ask your facilitator to check the service tier and region.

### Step 2: Create a knowledge source

A knowledge source tells Foundry IQ where the documents are. Foundry IQ reads them, splits them into chunks, creates embeddings and builds a search index.

1. On the **Knowledge** tab, select **Add knowledge source**, then **Azure Blob Storage**.
2. Fill in the form:

    | Setting | Value |
    | --- | --- |
    | **Name** | `<your-alias>-woodgrove-docs` |
    | **Storage account** | The storage account from your facilitator |
    | **Container** | `woodgrove-knowledge` |
    | **Folder path** | Leave empty. The three files are at the root of the container |
    | **Embedding model** | `text-embedding-3-small` (or the embedding model in your project) |
    | **Chat completion model** (if asked) | `gpt-5.4`. It is used to read the documents during indexing |
    | **Authentication** | **API key** or the option that your facilitator recommends |

3. Select **Create**.
4. Wait for the knowledge source status to show that indexing finished. This takes about 3 to 10 minutes for three small files.

> [!NOTE]
> The knowledge source creates its own index, data source, skillset and indexer in the search service. You don't need to create them.

### Step 3: Create a knowledge base

A knowledge base is what your agent calls. It uses a model to break a question into sub-questions, searches your knowledge sources, reranks the results and returns passages with sources.

1. On the **Knowledge** tab, select **Create knowledge base**.
2. Fill in the form:

    | Setting | Value |
    | --- | --- |
    | **Name** | `<your-alias>-woodgrove-kb` |
    | **Knowledge sources** | Add `<your-alias>-woodgrove-docs` |
    | **Model for query planning** | **gpt-5.4** |
    | **Retrieval reasoning effort** | **Low** or **Medium**. **Minimal** skips the model, so it can't plan queries or combine documents |
    | **Output mode** | **Extractive data**, so the agent gets the passages with their sources. **Answer synthesis** returns a finished answer, and the agent writes its own answer anyway |
    | **Retrieval instructions** | See below |

3. In **Retrieval instructions**, enter:

    ```text
    Prefer the collections policy for procedures and approvals. Prefer the restructuring guideline for payment plans. Use the case history for similar cases.
    ```

4. Select **Create**. The knowledge base appears on the **Knowledge** tab.

> [!NOTE]
> The portal might offer only some of these settings. Use the defaults for any setting that isn't listed here.

### Step 4: Test the knowledge base

Open `<your-alias>-woodgrove-kb` and use the test pane. Ask:

> *Who approves a waiver of ₹7,500 in bounce charges?*

The answer must say **zonal collections head** and cite `woodgrove-collections-policy.md`.

If the test fails, see [Troubleshooting](#troubleshooting-the-knowledge-base).

### Step 5: Connect the knowledge base to your agent

1. Select **Build → Agents** and open `collections-advisor-agent`.
2. In **Knowledge** (or **Tools**), select **Add**, then **Foundry IQ** and `<your-alias>-woodgrove-kb`.
3. Add this text to the end of the agent instructions:

    ```text
    Before you recommend an action, search the Woodgrove knowledge base.
    Name the procedure ID (COL-PRC-01 to COL-PRC-05) and the urgency from the collections policy.
    For a payment plan, check each eligibility condition in the restructuring guideline and name the option and the approver.
    If a case in the case history matches the pattern, name the case ID.
    Cite the source document for each fact. If the knowledge base has no answer, say so.
    ```

4. Select **Save**. This creates a new agent version.

### Step 6: Compare the answers

Ask the agent in the playground:

> *UBL-1003 is an unsecured business loan. It is 46 days past due, with 4 EMI bounces in 6 months, a bureau score drop of 66 points and 5 new credit enquiries. Outstanding ₹11,84,000. 15 EMIs paid. Never restructured. The borrower says a large buyer pays his invoices late. What do we do, and can we offer a payment plan?*

Compare the answer with Challenge 1. Check that the new answer:

- names **COL-PRC-05** priority resolution, with contact **within 24 hours**
- says the account is **eligible** for a payment plan (46 ≤ 60 days, 15 ≥ 6 EMIs, no earlier restructuring, documented buyer delay)
- recommends option **RS-B (step-up EMI)** and lists Form **RS-1**, 6 months of bank statements and 2 GST returns
- says the **retail credit risk manager** approves it (outstanding is below ₹25,00,000), and that the agent can't approve it
- names **CASE-2025-118** as a similar case
- shows citations

Then ask a question that the documents can't answer: *"What interest rate does Woodgrove charge on gold loans?"* The agent must say that it has no information.

### Troubleshooting the knowledge base

| Symptom | Likely cause and fix |
| --- | --- |
| The search service isn't in the list in Step 1 | The service is in another subscription, or its tier doesn't support agentic retrieval. Ask your facilitator for the service name, endpoint and API key |
| Knowledge source stays on **Indexing** for more than 15 minutes | Open the search service in the Azure portal, then **Indexers**, and check the last run for errors. Check that the container has the three `.md` files and that the key or role can read the storage account |
| Embedding model error | Deploy `text-embedding-3-small` in your project (**Build → Models**) and select it again |
| Knowledge base creation fails on the model | The search service can't call **gpt-5.4**. Use an API key for the model connection if the portal offers it, or ask your facilitator to give the search service's managed identity the **Cognitive Services User** role on the Foundry resource |
| The test pane says there are no results | Indexing isn't finished or a source is missing. Check the knowledge source status. Check that the knowledge base lists `<your-alias>-woodgrove-docs` |
| The answer has no citations | Set the output mode to **Extractive data** and the reasoning effort to **Low** or **Medium** |
| The name is already taken | Another participant used the same name. Add your full alias to the name |
| You see a colleague's knowledge sources | The search service is shared. Use only the names that start with your alias |

---

## Path B: File Search (fallback)

File Search gives one agent its own copy of the documents in a **vector store**. It needs no search service, only your Foundry project. Use it when the knowledge base doesn't work or isn't available.

The difference from Path A: the documents belong to this one agent. When a document changes, you upload it again. Foundry IQ shares one knowledge base between many agents and re-indexes by itself.

### B1. Create the agent in the portal

You create a **new** agent named `collections-advisor-kb-agent`. You don't change `collections-advisor-agent`.

> [!NOTE]
> Portal labels can change. If a label is different, choose the closest match. Ask your facilitator if you can't find a step.

**Step 1: Get the documents**

The three files are in the [knowledge](./knowledge) folder of this repository:

- `woodgrove-collections-policy.md`
- `woodgrove-restructuring-guideline.md`
- `woodgrove-case-history.md`

Download them to your computer, or use the copy from your cloned repository: `finance/challenge-1b-knowledge/knowledge`.

**Step 2: Create the agent**

1. In the [Foundry portal](https://ai.azure.com), open **your own** project (`<your-alias>-workshop`).
2. Select **Build → Agents**, then **Create agent**.
3. Name it `collections-advisor-kb-agent`.
4. Select the **gpt-5.4** deployment.
5. In **Instructions**, paste:

    ```text
    You are a collections advisor for Woodgrove Finance.
    Before you recommend an action, search the Woodgrove documents with the file search tool.
    For each account, give:
    PROCEDURE: the procedure ID from the collections policy (COL-PRC-01 to COL-PRC-05) and what to do
    URGENCY: IMMEDIATE, WITHIN 7 DAYS or MONITOR, as the policy defines them
    PAYMENT PLAN: eligible or not eligible under the restructuring guideline, with the reason, the option and the documents
    APPROVER: who must approve any waiver or payment plan. You never approve anything yourself.
    SIMILAR CASE: the case ID from the case history, or "none"
    Cite the source document for each fact. If the documents have no answer, say so. Do not make up facts.
    ```

**Step 3: Add File Search and upload the documents**

1. In **Tools** (or **Knowledge**), select **Add**, then **File search**.
2. Select **Upload files** (or **Add files**) and select all three `.md` files. The portal creates a vector store for you. If it asks for a name, use `<your-alias>-woodgrove-files`.
3. Wait until all three files show as processed (not "in progress"). This takes about a minute.
4. Select **Save**. This creates version 1 of the agent.

**Step 4: Test the agent**

In the playground, ask:

> *Who approves a waiver of ₹7,500 in bounce charges?*

The answer must say **zonal collections head**, say the agent can't approve it, and show a citation to `woodgrove-collections-policy.md`.

Now go to **Step 6** in Path A and ask the same UBL-1003 and gold loan questions. The checks are the same.

| Symptom | Fix |
| --- | --- |
| No **File search** option in **Tools** | Select **Add** and search for "file". If it's still missing, use B2 |
| The agent answers without citations | Check that the files finished processing. Add "Always use the file search tool" to the instructions and save |
| The agent doesn't know the documents | The upload didn't finish or failed. Remove the files, upload them again and wait for the processed status |
| Wrong or missing approver | Check that all three files are in the vector store, not only one |

### B2. Create the agent in code

The same agent, created by a script. It needs only `az login`.

```bash
cd finance/challenge-1b-knowledge
python knowledge_agent.py
```

The script creates `collections-advisor-kb-agent`, asks four questions (UBL-1003, PL-1005, the LAP-1002 waiver and the gold loan rate), prints each answer with its sources, then deletes the agent and the vector store. Add `--keep` to keep them, so you can test the agent in the portal.

> [!NOTE]
> The script and B1 use the same agent name. Run only one of them, or delete the agent from B1 first. If you use `--keep`, the agent stays in your project until you delete it in **Build → Agents**.

Expected answers:

| Question | The answer must say |
| --- | --- |
| UBL-1003 | COL-PRC-05, IMMEDIATE, eligible, RS-B, retail credit risk manager, CASE-2025-118 |
| PL-1005 | COL-PRC-03 early outreach call within 7 days. **No top-up.** CASE-2025-131 |
| LAP-1002 waiver of ₹7,500 | Zonal collections head. The agent can't approve it |
| Gold loan rate | No information in the documents |

---

## Talk about it

- **Policies change.** When the policy team updates a document in SharePoint or Blob Storage, the knowledge base re-indexes it. You don't change the agent.
- **Who can see what?** With SharePoint sources, Foundry IQ can filter results by the user's permissions. A branch officer and a credit risk manager can get different documents.
- **Keys or identities?** The portal sets up the project's managed identity with the **Search Service Contributor** and **Search Index Data Contributor** roles. In production, give an agent that only reads the knowledge base the **Search Index Data Reader** role.

## Success criteria

- [ ] The knowledge base (Path A) or the File Search agent (Path B) names the zonal collections head for the ₹7,500 waiver, with a citation
- [ ] The advisor names COL-PRC-05, option RS-B, the approver and CASE-2025-118 for UBL-1003
- [ ] The advisor says "no information" for the gold loan rate

## Learn more

- [Connect a Foundry IQ knowledge base to Foundry Agent Service](https://learn.microsoft.com/azure/foundry/agents/how-to/foundry-iq-connect)
- [Connect a Foundry IQ (Azure AI Search) index to Foundry agents](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/ai-search)
