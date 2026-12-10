# Coding time setup

1. Create a [WakaTime account](https://wakatime.com/) and install its plugin in each editor you use. Connect each plugin using your WakaTime plugin API key and code for a while to collect data.
2. Create a WakaTime **OAuth token** as described in the [waka-readme setup instructions](https://github.com/athul/waka-readme#prep-work). The editor plugin API key cannot read statistics.
3. In this GitHub repository, open **Settings → Secrets and variables → Actions → New repository secret**. Name it `WAKATIME_API_KEY` and paste the OAuth token as its value. Never commit the token.
4. In **Settings → Actions → General → Workflow permissions**, allow read and write permissions if required by the repository settings.
5. After committing and pushing these files to the default branch, open **Actions → Update coding time → Run workflow**. The workflow then runs daily at 00:00 UTC (08:00 Hong Kong time), subject to GitHub scheduling delays.

The workflow updates the section between the WakaTime markers in README.md. Its default time range is the last seven days. GitHub's repository and commit charts measure GitHub activity; WakaTime estimates active editor time. The hosted chart service and GitHub image caching can affect availability and freshness.
