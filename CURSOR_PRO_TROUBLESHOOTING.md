# Cursor Pro Subscription Issue - Troubleshooting Guide

## Problem
Getting "Upgrade to Pro" prompt despite having purchased Cursor Pro.

## Solutions to Try (in order)

### 1. Verify Account Login
- Open Cursor Settings (Cmd/Ctrl + ,)
- Go to "Account" section
- Verify you're logged in with the correct email address that purchased Pro
- If not, sign out and sign back in with the correct account

### 2. Force Subscription Sync
- Sign out of Cursor completely
- Close Cursor entirely (make sure no background processes are running)
- Reopen Cursor
- Sign back in with your Pro account
- Wait 1-2 minutes for subscription to sync

### 3. Clear Cursor Cache
```bash
# Linux
rm -rf ~/.cursor/Cache
rm -rf ~/.cursor/GPUCache
rm -rf ~/.cursor/User/workspaceStorage

# Then restart Cursor
```

### 4. Check Subscription Status
- Go to Settings → Account
- Look for subscription status
- Verify it shows "Pro" or "Business"
- Check expiration date

### 5. Verify Payment Processed
- Check your email for payment confirmation from Cursor
- Check your payment method for successful charge
- Visit cursor.sh and log in to verify subscription status

### 6. Network/Firewall Issues
- Ensure Cursor can reach authentication servers
- Check if corporate firewall is blocking cursor.sh domains
- Try different network (mobile hotspot) to rule out network issues

### 7. Contact Cursor Support
If none of the above work:
- Email: support@cursor.sh
- Include:
  - Your account email
  - Payment confirmation
  - Screenshot of the upgrade prompt
  - Cursor version (Help → About)

## Quick Command to Check Cursor Settings Location
```bash
# Linux
ls -la ~/.cursor/

# Check if logged in
cat ~/.cursor/User/globalStorage/state.vscdb 2>/dev/null | grep -a "email"
```

## Common Causes
1. **Multiple Accounts**: Logged in with wrong email
2. **Recent Purchase**: Subscription not synced yet (wait 5-10 minutes)
3. **Cache Issue**: Old session data cached
4. **Payment Pending**: Payment still processing
5. **Trial Expired**: Upgrade purchased but not activated

## Immediate Action
**Try this first:**
1. Sign out of Cursor (Settings → Account → Sign Out)
2. Completely quit Cursor (not just close window)
3. Wait 30 seconds
4. Reopen Cursor
5. Sign in again
6. Wait 1-2 minutes

This resolves most subscription sync issues.
