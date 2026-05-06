# Looker Conversational Analytics MCP Server

This repository contains the source code for a Model Context Protocol (MCP) server that enables AI agents to query Looker data using natural language. It uses Google's Conversational Analytics API to translate natural language questions into LookML queries and return insights.

## Features

*   **Tool**: `looker_conversational_analytics` - Ask questions about your Looker data.
*   **Transport**: Supports the standard MCP **Streamable HTTP** transport protocol, making it compatible with clients like Claude web app and Gemini Enterprise.
*   **Environment Independent**: Does not require active session management if configured correctly.

## File Structure

*   `remote_mcp_server.py`: The main FastAPI application implementing the MCP endpoints (`/mcp`).
*   `looker_conversational_analytics_mcp.py`: The core logic for interacting with the Looker API.
*   `Dockerfile`: Used to build the container image for Cloud Run.
*   `requirements.txt`: Python dependencies.

## Prerequisites

*   A Google Cloud project with billing enabled.
*   Looker instance URL and API credentials (Client ID and Secret).
*   `gcloud` CLI installed and authenticated.

## Deployment to Cloud Run

To deploy this server to Google Cloud Run, follow these steps:

### 1. Build and Push the Container Image

You can use Cloud Build to build the image and push it to Artifact Registry:

```bash
# Set your project ID
PROJECT_ID="YOUR_PROJECT_ID"

# Create a repository in Artifact Registry if you don't have one
gcloud artifacts repositories create mcp-servers \
    --repository-format=docker \
    --location=us-central1

# Build and push the image
gcloud builds submit --tag us-central1-docker.pkg.dev/$PROJECT_ID/mcp-servers/looker-mcp:latest .
```

### 2. Deploy to Cloud Run

Deploy the container and set the required environment variables. It is recommended to store your Looker Client Secret in **Secret Manager** and reference it here.

```bash
gcloud run deploy looker-mcp \
    --image us-central1-docker.pkg.dev/$PROJECT_ID/mcp-servers/looker-mcp:latest \
    --region us-central1 \
    --allow-unauthenticated \
    --set-env-vars="LOOKER_BASE_URL=https://your-looker-instance.looker.app" \
    --set-env-vars="LOOKER_CLIENT_ID=your_client_id" \
    --set-env-vars="GOOGLE_CLOUD_PROJECT=$PROJECT_ID" \
    --set-secrets="LOOKER_CLIENT_SECRET=looker-client-secret:latest"
```

*Note: Adjust the `--allow-unauthenticated` flag based on your security requirements. If you secure it with IAM, clients will need to send an OIDC token.*

---

## How to Register in Vertex AI Agent Platform (MCP Inventory)

To register this MCP server in the Vertex AI Agent Platform inventory:

1.  Go to the [Vertex AI Agent Builder](https://console.cloud.google.com/vertex-ai/generative/ai/agent-builder/tools) page in the Google Cloud Console.
2.  Click **Tools** in the left navigation menu.
3.  Click **+ Create** at the top of the page.
4.  Select **MCP Server** as the tool type.
5.  Fill in the tool details:
    *   **Tool name**: `looker_conversational_analytics`
    *   **Description**: Ask natural language questions about Looker data.
    *   **MCP Server URL**: `https://<your-cloud-run-url>/mcp`
6.  Configure **Authentication** (if your Cloud Run service is secured):
    *   Select the appropriate authentication method (e.g., OIDC) to allow the platform to call your server.
7.  Click **Create**. The tool is now registered in your project's MCP Inventory and can be used by your AI agents.

---

## How to Register in Gemini Enterprise

To make this server available to your agents in Gemini Enterprise:

1.  Go to the **Gemini Enterprise** page in the Google Cloud Console.
2.  Click **Data stores** in the navigation menu.
3.  Click **Create data store**.
4.  Search for and select **Custom MCP Server**.
5.  Fill in the configuration fields:
    *   **MCP Server URL**: `https://<your-cloud-run-url>/mcp`
    *   **Authorization URL**: `https://accounts.google.com/o/oauth2/v2/auth`
    *   **Token URL**: `https://oauth2.googleapis.com/token`
    *   **Authorization URL Parameters**: `&access_type=offline&prompt=consent` (Required to get a refresh token).
    *   **Scopes**: `https://www.googleapis.com/auth/cloud-platform` (Or specific scopes required by your identity provider).
6.  Click **Login** and complete the authorization.
7.  Click **Continue** and save the configuration.

### Organization Policy Note
If you are blocked from creating custom MCP data stores, an administrator may need to override the organization policy constraint named `Disable custom mcp server connector for gemini enterprise` by setting it to **Not enforced**.
