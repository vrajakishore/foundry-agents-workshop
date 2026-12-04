# Challenge 0: Verify your setup

Time: ~5 minutes

You completed the setup before the workshop with [PREREQUISITES.md](../../PREREQUISITES.md). The finance track uses the same Foundry project and model, with its own `finance/.env` file and its own smoke test.

## Check

1. Open the [Foundry portal](https://ai.azure.com) and select **your own** project, `<your-alias>-workshop`.
2. Select **Build → Models**. Check that **gpt-5.4** is deployed. For Challenge 5, also check for **gpt-5.4-mini**. It is optional.
3. Check that `finance/.env` exists and has your **project endpoint** and, if enabled, your **Application Insights connection string**. The endpoint must end with `/api/projects/<your-alias>-workshop`. If the file is missing, create it from the template and use the same values as in your setup:

    ```bash
    cp finance/.env.template finance/.env
    ```

4. From the repository root, run:

    ```bash
    python finance/smoke_test.py
    ```

> [!NOTE]
> Application Insights not enabled in your project? Leave `APPLICATIONINSIGHTS_CONNECTION_STRING` empty in `finance/.env`. The smoke test and Challenges 1 to 5 don't need it. Only Challenge 2 uses it, and its portal steps work once you connect Application Insights.

> [!TIP]
> Already set up `factory/.env`? The finance scripts and the smoke test use it when `finance/.env` doesn't exist, so you can skip step 3's copy.

## Success criteria

- [ ] Your project opens in the Foundry portal and **gpt-5.4** is deployed.
- [ ] The endpoint in `finance/.env` points to your own project.
- [ ] `python finance/smoke_test.py` prints `Smoke test passed.`

> [!NOTE]
> **No `az login`?** If you set `FOUNDRY_API_KEY` in `.env`, the smoke test checks the model only. In Challenges 1 and 2, follow the **No `az login`?** steps.

If something fails, see **If something fails** in [PREREQUISITES.md](../../PREREQUISITES.md).
