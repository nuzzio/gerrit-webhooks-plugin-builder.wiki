# Simple Guide: Gerrit 2.13.12 Basic Auth + Webhooks Setup

## Overview
This guide walks you through three simple tasks:
1. Enable Basic Authentication for REST API access
2. Install the webhooks plugin
3. Configure a webhook for All-Projects

**Time required**: ~15 minutes

## Step 1: Enable Basic Authentication

### 1.0 Check Current Authentication Settings
First, let's see what authentication is currently configured:

```bash
# Check current auth type
grep -E "^\s*type\s*=" $GERRIT_SITE/etc/gerrit.config | grep -A1 "\[auth\]"

# Check if gitBasicAuthPolicy is already set
grep "gitBasicAuthPolicy" $GERRIT_SITE/etc/gerrit.config
```

Common auth types you might see:
- `type = OPENID` - Using Google/Yahoo login
- `type = LDAP` - Using corporate LDAP
- `type = OAUTH` - Using GitHub/GitLab
- `type = HTTP` - Using web server authentication

### 1.1 Stop Gerrit
```bash
cd $GERRIT_SITE
bin/gerrit.sh stop
```

### 1.2 Edit Configuration
Edit `$GERRIT_SITE/etc/gerrit.config` and add ONE of these options:

**Option A: HTTP Password Only** (most common)
```ini
[auth]
    gitBasicAuthPolicy = HTTP
```

**Option B: HTTP Password OR LDAP Password** (if using LDAP)
```ini
[auth]
    gitBasicAuthPolicy = HTTP_LDAP
```

> **Which to choose?**
> - Use `HTTP` if you want users to only use generated HTTP passwords
> - Use `HTTP_LDAP` if you have LDAP authentication and want users to be able to use either their LDAP password OR a generated HTTP password

### 1.3 Start Gerrit
```bash
bin/gerrit.sh start
```

### 1.4 Generate Your HTTP Password
1. Open Gerrit in your browser: `http://gerrit.example.com:8080`
2. Log in with your account
3. Click your username (top right) → **Settings**
4. Click **HTTP Password** in the left menu
5. Click **Generate Password**
6. **Copy the password** - you'll need it for REST API calls

### 1.5 Test Basic Auth
```bash
# Replace USERNAME and HTTP_PASSWORD with your values
curl -u USERNAME:HTTP_PASSWORD http://gerrit.example.com:8080/a/config/server/version

# Should return: "2.13.12"
```

✅ **Basic Auth is now enabled!**

## Step 2: Install Webhooks Plugin

### 2.1 Download the Plugin
```bash
cd /tmp
wget https://gerrit-ci.gerritforge.com/job/plugin-webhooks-bazel-stable-2.13/lastSuccessfulBuild/artifact/bazel-bin/plugins/webhooks/webhooks.jar
```

### 2.2 Install the Plugin
```bash
cp webhooks.jar $GERRIT_SITE/plugins/
```

### 2.3 Restart Gerrit
```bash
$GERRIT_SITE/bin/gerrit.sh restart
```

### 2.4 Verify Installation
```bash
ssh -p 29418 admin@gerrit.example.com gerrit plugin ls | grep webhooks
# Should show: webhooks
```

✅ **Webhooks plugin is now installed!**

## Step 3: Configure a Webhook for All-Projects

### 3.1 Create the Webhook
Replace the values in this command and run it:

```bash
curl -X PUT \
  -u USERNAME:HTTP_PASSWORD \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://your-webhook-endpoint.com/gerrit",
    "events": [
      "patchset-created",
      "change-merged",
      "comment-added"
    ],
    "maxTries": 3
  }' \
  "http://gerrit.example.com:8080/a/config/server/webhooks~projects/All-Projects/webhooks/my-webhook"
```

### 3.2 Verify Webhook Creation
```bash
curl -u USERNAME:HTTP_PASSWORD \
  "http://gerrit.example.com:8080/a/config/server/webhooks~projects/All-Projects/webhooks/"

# Should show your webhook in the list
```

✅ **Webhook is now configured for All-Projects!**

## Step 4: Test Everything Works

### 4.1 Create a Test Change
```bash
# Clone any project
git clone ssh://gerrit.example.com:29418/test-project
cd test-project

# Make a change
echo "test" > test.txt
git add test.txt
git commit -m "Test webhook"

# Push for review
git push origin HEAD:refs/for/master
```

### 4.2 Check Your Webhook Endpoint
Your webhook endpoint should receive a POST request with JSON data like:

```json
{
  "type": "patchset-created",
  "change": {
    "project": "test-project",
    "branch": "master",
    "subject": "Test webhook",
    "owner": {
      "name": "Your Name",
      "email": "your.email@example.com"
    }
  }
}
```

## Quick Reference

### Basic Auth Test
```bash
curl -u USERNAME:HTTP_PASSWORD http://gerrit.example.com:8080/a/config/server/version
```

### List All Webhooks
```bash
curl -u USERNAME:HTTP_PASSWORD \
  http://gerrit.example.com:8080/a/config/server/webhooks~projects/All-Projects/webhooks/
```

### Delete a Webhook
```bash
curl -X DELETE -u USERNAME:HTTP_PASSWORD \
  http://gerrit.example.com:8080/a/config/server/webhooks~projects/All-Projects/webhooks/my-webhook
```

### Update Webhook Events
```bash
curl -X PUT \
  -u USERNAME:HTTP_PASSWORD \
  -H "Content-Type: application/json" \
  -d '{
    "events": [
      "patchset-created",
      "change-merged",
      "change-abandoned",
      "comment-added",
      "reviewer-added"
    ]
  }' \
  "http://gerrit.example.com:8080/a/config/server/webhooks~projects/All-Projects/webhooks/my-webhook"
```

## Common Webhook Events

- `patchset-created` - New code pushed for review
- `change-merged` - Code merged to branch
- `change-abandoned` - Review abandoned
- `comment-added` - Someone commented or voted
- `reviewer-added` - Reviewer added to change
- `ref-updated` - Direct push to branch

## Troubleshooting

### Can't Generate HTTP Password?
Make sure `gitBasicAuthPolicy = HTTP` (or `HTTP_LDAP`) is in `gerrit.config` and Gerrit was restarted.

### Webhook Not Firing?
1. Check the webhook exists:
   ```bash
   curl -u USERNAME:HTTP_PASSWORD \
     http://gerrit.example.com:8080/a/config/server/webhooks~projects/All-Projects/webhooks/
   ```

2. Check Gerrit logs:
   ```bash
   tail -f $GERRIT_SITE/logs/error_log
   ```

### Authentication Failed?
- Make sure you're using the HTTP password, not your regular login password
- Include `/a/` in the URL path for authenticated endpoints
- If using `HTTP_LDAP`, you can try either your LDAP password or generated HTTP password

## Next Steps

1. **Add Authentication Headers** to your webhook for security:
   ```bash
   curl -X PUT \
     -u USERNAME:HTTP_PASSWORD \
     -H "Content-Type: application/json" \
     -d '{
       "url": "https://your-webhook-endpoint.com/gerrit",
       "events": ["patchset-created", "change-merged"],
       "httpHeaders": {
         "Authorization": "Bearer YOUR-SECRET-TOKEN"
       }
     }' \
     "http://gerrit.example.com:8080/a/config/server/webhooks~projects/All-Projects/webhooks/secure-webhook"
   ```

2. **Create Project-Specific Webhooks** for special handling:
   ```bash
   # Same command, just change the project name in the URL
   "http://gerrit.example.com:8080/a/config/server/webhooks~projects/YOUR-PROJECT/webhooks/project-webhook"
   ```

3. **Set Up Multiple Webhooks** for different services (Slack, Jenkins, etc.)

---

**That's it!** You now have Basic Auth enabled and webhooks configured for all projects in Gerrit.