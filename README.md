# Jira API Exploration with Bruno

This Bruno collection contains sample requests for exploring the Jira REST API v3.

## Setup Instructions

### 1. Install Bruno
- **Linux**: `snap install bruno` or download from [usebruno.com](https://www.usebruno.com/)
- **macOS**: `brew install bruno`
- **Windows**: Download installer from [usebruno.com](https://www.usebruno.com/)

### 2. Get Jira API Token
1. Log in to https://id.atlassian.com/manage-profile/security/api-tokens
2. Click "Create API token"
3. Give it a name and copy the token (you won't be able to see it again!)

### 3. Configure Environment
1. Copy `environments/Local.bru.example` to `environments/Local.bru`
2. Open `environments/Local.bru` and update:
   - `jira_base_url`: Your Jira instance URL (e.g., https://your-company.atlassian.net)
   - `jira_email`: Your Atlassian account email
   - `project_key`: A project key from your Jira instance (e.g., PROJ, DEV, etc.)
   - `epic_key`: (Optional) An epic key to filter issues by parent (e.g., PROJ-123)
3. In Bruno, set the secret variable:
   - Select the "Local" environment
   - Click the lock icon or settings
   - Set `jira_api_token` to your API token

**Note**: `Local.bru` is gitignored to protect your credentials.

### 4. Open in Bruno
1. Launch Bruno
2. Click "Open Collection"
3. Navigate to this folder and open it

## Collection Structure

### Authentication
- **Get Current User** - Verify your credentials are working

### Projects
- **Get All Projects** - List all projects you have access to
- **Get Project Details** - Get detailed info about a specific project

### Issues
- **Search Issues** - Search for issues using JQL
- **Search Issues with Links** - Search for issues including their issue links (filtered by parent epic)
- **Get Issue** - Retrieve a single issue
- **Create Issue** - Create a new issue
- **Update Issue** - Update an existing issue
- **Add Comment** - Add a comment to an issue

### Meta
- **Issue Link Types** - Get all available issue link types

## API Documentation

- [Jira REST API v3 Documentation](https://developer.atlassian.com/cloud/jira/platform/rest/v3/intro/)
- [JQL (Jira Query Language) Guide](https://www.atlassian.com/software/jira/guides/expand-jira/jql)

## Tips

1. **Start with "Get Current User"** to verify authentication
2. **Use "Get All Projects"** to find your project keys
3. **Try different JQL queries** in the Search Issues request
4. **Check response status codes** - 200 is success, 401 means auth issues
5. **Read error messages** - Jira provides helpful error details in responses

## Common JQL Examples

```
project = PROJ AND status = "In Progress"
assignee = currentUser() AND created >= -7d
status changed to Done AFTER -1w
priority = High AND resolution is EMPTY
```

## Notes

- This collection uses Basic Auth (email + API token)
- Jira Cloud uses API v3 (paths start with `/rest/api/3/`)
- Description and comment fields use Atlassian Document Format (ADF)
- Some endpoints may require specific Jira permissions
